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

Apple M1 MacBook Air (8 cores, 8 GB), Go 1.27.2, Redis 8.10.2. The load tool (`hey`), the server and Redis all ran on the same machine. 200 connections, one client id, bucket set so big it never runs out, so every response is a 200.

### HTTP

| Backend     |       Throughput |    p50 |      p99 | Failed |
| ----------- | ---------------: | -----: | -------: | -----: |
| In-memory   | 70K to 79K req/s | 1.9 ms |   ~13 ms |      0 |
| Redis + Lua | 33K to 35K req/s | 5.4 ms | ~10.5 ms |      0 |

Throughput is the range over three runs (two 30 second runs and one 200,000 request run). Latency is from the 200,000 request run.

### Core benchmarks (no HTTP)

Buckets never run empty and refill is off, so this is just the lock and the token count.

| What                                   | ns/op | Allocs |
| -------------------------------------- | ----: | -----: |
| Bucket decision, one goroutine         |   ~14 |      0 |
| Same bucket, 8 goroutines              |   ~86 |      0 |
| Store lookup + decision, one goroutine |   ~57 |      0 |
| Store, 8 goroutines, one client        |  ~175 |      0 |
| Store, 8 goroutines, many clients      |  ~178 |      0 |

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

### What I noticed

- The bucket math is not where the time goes. In an earlier Ryzen run it was about 2.5% of CPU time under load. Most of the rest is Go's HTTP handling: reading and writing sockets, parsing headers, JSON.
- Redis is about half as fast as in-memory (~35K vs ~73K req/s). Every check has to go to Redis and back.
- Many requests for one client get slower per call (14 ns to 86 ns at 8 CPUs). One client's counter has to be updated one request at a time, so that's expected.
- The store also gets slower with more CPUs when the clients are different (58 ns to 178 ns). My guess is the single lock around the client map, but I haven't confirmed it. It doesn't limit the HTTP numbers, since at ~73K checks a second the store is nowhere near its own limit.
- k6 was the bottleneck in my first runs. On the same machine it used up to 600% CPU and got ~18K req/s where `hey` got ~30K. My first numbers were mostly measuring k6.
- The machine matters a lot. The same code on a Ryzen 5 7520U (Linux, RAM nearly full) got ~26K in-memory and ~17K with Redis.

## Limitations

- Everything ran on one laptop. Client, server and Redis share the same CPU, so a real setup will look different.
- HTTP tests used one client and only allowed requests. Many clients and the 429 path aren't measured over HTTP.
- `hey` waits for each reply before sending the next request, so the tail latency here is better than you'd see with real traffic.
- Numbers moved 5 to 12% between runs, so read them as ranges.
- If Redis goes down, requests get allowed. The limiter stops limiting.
- The in-memory store tracks at most 10,000 clients. When it's full, new clients are denied until idle ones expire.
- `Retry-After` is always 1 second, not worked out from the refill rate.
