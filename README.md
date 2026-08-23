# Redis design patterns

Hands-on Redis patterns for backend system - each folder is a standalone drill pairing a Redis technique with the system design problem it solves.

## Patterns

| # | Pattern | Problem it solves |
|---|---------|--------------------|
| 01 | [Cache-Aside](./01-cache-aside) | Reduce DB load on hot reads by caching on-demand, with safe invalidation on writes. |
| 02 | [Invalidation & TTL Strategy](./02-invalidation-ttl) | Balance data freshness vs cache hit rate; avoid serving stale data indefinitely. |
| 03 | [Write-Through vs Write-Behind](./03-write-through-behind) | Keep cache and DB consistent on writes without sacrificing read/write latency. |
| 04 | [Rate Limiter](./04-rate-limiter) | Protect an API from abuse using fixed window, sliding window, and token bucket algorithms. |
| 05 | [Distributed Session Store](./05-session-store) | Share session state across multiple server instances without sticky sessions. |
| 06 | [Leaderboard (Sorted Sets)](./06-leaderboard-zset) | Maintain and query real-time rankings at scale using ZSETs. |
| 07 | [Distributed Lock](./07-distributed-lock) | Prevent race conditions across multiple processes/instances acting on the same resource. |
| 08 | [Cache Stampede Prevention](./08-cache-stampede) | Stop a thundering herd of requests from hammering the DB when a hot key expires. |

## Running locally

Each drill folder has its own `README.md` with the exact problem statement, requirements, and starter code. Redis and MongoDB run via Docker:

\`\`\`bash
docker run -d -p 6379:6379 redis
docker run -d -p 27017:27017 mongo
\`\`\`

Copy `.env.example` to `.env` in each drill folder and fill in connection strings.
