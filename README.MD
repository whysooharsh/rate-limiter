# Rate Limiter

A small Go service that decides whether a request should be allowed, using a token bucket per client. Your API calls `/check` before doing the real work and answers 429 if the limiter says no. Counters live in memory or in Redis, so several instances can share the same limits.

## How it works

Each client gets a bucket that holds up to `max_tokens` tokens. Every `/check` takes one token. Tokens come back at `refill_rate` per second, up to the max. Empty bucket means 429. A client that has been quiet can burst up to the full bucket, then gets held to the refill rate.

```
request -> api/handler.go -> store (memory or Redis) -> token bucket
```

- `limiter/` the bucket logic
- `store/` the in-memory store and the Redis store
- `api/` the HTTP handlers

In-memory: a map of client to bucket. Idle clients are dropped after 10 minutes and at most 10,000 clients are tracked.

Redis: one Lua script does the refill and the take in a single call, so two instances can't both spend the same token. Keys expire after an hour idle.

## Quick start

```bash
git clone https://github.com/whysooharsh/rate-limiter
cd rate-limiter
go run main.go
```

Listens on port 8080. Two clients are seeded for trying things out: `client1` (10 tokens) and `client2` (5 tokens).

### Environment

| Variable          | Default | What it does                                                           |
| ----------------- | ------- | ---------------------------------------------------------------------- |
| `PORT`            | `8080`  | HTTP port                                                              |
| `REDIS_URL`       | unset   | If set, use Redis instead of memory                                    |
| `ADMIN_API_KEY`   | unset   | Turns on `/config`. If unset, `/config` returns 404                    |
| `TRUST_CLIENT_ID` | `false` | Use the `client_id` from the request body instead of the source IP     |
| `TRUST_PROXY`     | `false` | Read the client IP from `X-Forwarded-For` (only behind your own proxy) |

## API

### POST /check

Is this request allowed?

```bash
curl -X POST http://localhost:8080/check \
  -H "Content-Type: application/json" \
  -d '{"client_id": "client1"}'
```

Returns 200 `{"allowed":true,...}` or 429 `{"allowed":false,...}`. Both carry `X-RateLimit-Limit` and `X-RateLimit-Remaining`. A 429 also carries `Retry-After`.

By default the client is identified by source IP and the body is ignored. If callers can pick their own id, they can dodge the limit by changing it. Set `TRUST_CLIENT_ID=true` only when a gateway you trust sets the id.

### GET /status/:clientID

Current token count for a client. 404 if the client is unknown.

```bash
curl http://localhost:8080/status/client1
# {"CurrToken":10,"MaxToken":10}
```

### POST /config

Create or update a client's limits. Needs the `X-Admin-Key` header. 404 if `ADMIN_API_KEY` isn't set, 401 if the key is wrong.

```bash
curl -X POST http://localhost:8080/config \
  -H "Content-Type: application/json" \
  -H "X-Admin-Key: $ADMIN_API_KEY" \
  -d '{"client_id": "client1", "max_tokens": 20, "refill_rate": 2}'
```

`max_tokens` is 1 to 1,000,000,000. `refill_rate` is whole tokens per second, 0 to 1,000,000,000 (0 means no refill).

## Benchmarks

Run on an Apple Silicon MacBook. The load tool (`hey`), the server and Redis all ran on the same machine. 200 connections, one client id, bucket set so big it never runs out, so every response is a 200.

### HTTP

| Backend     |         Throughput |    p50 |    p99 | Failed |
| ----------- | -----------------: | -----: | -----: | -----: |
| In-memory   | 135K to 151K req/s | 1.0 ms | 5.4 ms |      0 |
| Redis + Lua |   53K to 65K req/s | 3.0 ms | 5.0 ms |      0 |

Throughput is the range over several runs.

### Core benchmarks (no HTTP)

Buckets never run empty and refill is off, so this is just the lock and the token count.

| What                                   | ns/op | Allocs |
| -------------------------------------- | ----: | -----: |
| Bucket decision, one goroutine         |  ~4.9 |      0 |
| Same bucket, 8 goroutines              |   ~80 |      0 |
| Store lookup + decision, one goroutine |   ~36 |      0 |
| Store, 8 goroutines, one client        |  ~147 |      0 |
| Store, 8 goroutines, many clients      |  ~168 |      0 |

### Reproduce

```bash
go test -race ./...

go test ./limiter ./store \
  -run='^$' -bench=. -benchmem -cpu=1,2,4,8 -count=3
```

For the HTTP numbers you need `TRUST_CLIENT_ID=true`, otherwise the body is ignored and everything lands on your own IP's bucket:

```bash
ADMIN_API_KEY=bench TRUST_CLIENT_ID=true go run main.go
# for Redis, add: REDIS_URL=redis://127.0.0.1:6379/7

curl -X POST http://localhost:8080/config \
  -H "Content-Type: application/json" -H "X-Admin-Key: bench" \
  -d '{"client_id":"hotclient","max_tokens":1000000000,"refill_rate":1000000000}'

hey -n 200000 -c 200 -m POST -H 'Content-Type: application/json' \
  -d '{"client_id":"hotclient"}' http://localhost:8080/check

hey -z 30s -c 200 -m POST -H 'Content-Type: application/json' \
  -d '{"client_id":"hotclient"}' http://localhost:8080/check
```

### Bottlenecks I found

- **The bucket math is not where the time goes.** Under HTTP load about 84% of server CPU is socket read/write syscalls in Go's `net/http` stack. Many requests for one client do get slower per call (4.9 ns to ~80 ns at 8 CPUs) because one bucket is serialized by its mutex, but that is still millions of checks a second, far above the HTTP rate.
- **In-memory store: one global mutex.** A mutex profile attributes 97.5% of lock delay to `MemoryStore.Allow` (only 0.64% to `TokenBucket.Allow`). Every request takes the store-wide lock to look up the client and write `lastSeen`. Shard the client map (for example 64 to 256 shards keyed by client hash) or use `sync.Map`, store `lastSeen` as an `atomic.Int64`, and take a lock only on insert, config change, or eviction.
- **Redis: one round trip per check, plus client overhead.** The Go profile shows ~33% of CPU in go-redis `Eval`, ~33% in socket syscalls, ~14.6% in RESP3 push-notification checks, and ~4.1% in pool health checks. Setting `opts.Protocol = 2` disables the RESP3 push path, using `redis.NewScript(...).Run` sends `EVALSHA` instead of resending the whole script on every `Eval`, and raising `PoolSize` to match concurrency removes pool waits. In a prototype this moved Redis from 65K to 73K req/s (200,000 run) and 59K to 65K req/s (30 second run). For much higher throughput, pipeline concurrent checks or lease tokens in local buckets and sync with Redis periodically.
- **HTTP handler allocations.** The handler decodes and validates the JSON body even when `TRUST_CLIENT_ID=false` and the body is ignored. It also uses `fmt.Sprintf` and a new `json.Encoder` per response. Only parse the body when `TRUST_CLIENT_ID=true`, use `strconv.Itoa` or `AppendInt` for headers, and write static JSON bytes directly. In a prototype this raised in-memory throughput from 151K to 156K req/s (200,000 run) and 147K to 153K req/s (30 second run).
- **k6 was the bottleneck in early runs.** On the same machine it used up to 600% CPU and got ~18K req/s where `hey` got ~30K.
- **The machine matters a lot.** The same code got ~26K req/s in-memory and ~17K with Redis on a Ryzen 5 7520U (Linux), and ~73K and ~35K on an M1 MacBook Air.

## Limitations

- Everything ran on one laptop. Client, server and Redis share the same CPU, so a real setup will look different.
- HTTP tests used one client and only allowed requests. Many clients and the 429 path aren't measured over HTTP.
- `hey` waits for each reply before sending the next request, so the tail latency here is better than you'd see with real traffic.
- Numbers moved 5 to 12% between runs, so read them as ranges.
- If Redis goes down, requests get allowed. The limiter stops limiting.
- The in-memory store tracks at most 10,000 clients. When it's full, new clients are denied until idle ones expire.
- `Retry-After` is always 1 second, not worked out from the refill rate.
