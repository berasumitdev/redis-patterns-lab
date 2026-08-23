# Pattern 01 - Cache-Aside

**Problem it solves:** reduce load on a relational DB for read-heavy, mostly-static data by caching on demand instead of caching everything up front.

Stack-agnostic - applies identically to the Spring Boot + Postgres and NestJS + Postgres implementations in this repo. Both wrap the same `ProductsService`.

---

## Architecture

Three participants: **App (Service layer)**, **Redis**, **Postgres**. The app is the only thing that talks to Redis - Redis never talks to Postgres directly, and the app never assumes the cache is authoritative.

### Read path

```mermaid
sequenceDiagram
    participant C as Client
    participant A as App (Service)
    participant R as Redis
    participant D as Postgres

    C->>A: GET /products/:id
    A->>R: GET product:id
    alt Cache hit
        R-->>A: cached JSON
        A-->>C: 200 (served from cache)
    else Cache miss
        R-->>A: nil
        A->>D: SELECT * FROM products WHERE id = ?
        alt Row found
            D-->>A: row
            A->>R: SET product:id (TTL 300s)
            A-->>C: 200 (served from DB)
        else Not found
            D-->>A: no rows
            A->>R: SET product:id = NULL_SENTINEL (TTL 30s)
            A-->>C: 404
        end
    end
```

### Write path

```mermaid
sequenceDiagram
    participant C as Client
    participant A as App (Service)
    participant D as Postgres
    participant R as Redis

    C->>A: PUT /products/:id
    A->>D: UPDATE products SET ... WHERE id = ?
    D-->>A: ack
    A->>R: DEL product:id
    R-->>A: ack
    A-->>C: 200 (updated product)
```

Note the write path **deletes**, never updates, the cache key. That's deliberate - see below.

---

## Core design decisions

**Delete on write, don't overwrite.** Deleting is idempotent and fails toward a cache *miss*, never toward incorrect cached data. Writing the new value directly on update introduces a race (see below) that can leave permanently stale data in the cache - the delete-based approach can't produce that outcome; worst case is one extra DB read.

**Negative caching.** Cache "not found" too, with a *shorter* TTL than real hits. Without this, repeated lookups of a non-existent or deleted ID (accidental or an enumeration attack) hit Postgres on every single request.

**Fail open on Redis errors.** If Redis is unreachable, catch it, log it, and fall through to Postgres. Redis is an optimization, not a dependency the request path should die on. In production you'd typically add a circuit breaker so a dead Redis doesn't add connection-timeout latency to every request.

**TTL choice is a tradeoff, not a constant.** Short TTL → fresher data, lower hit rate, more DB load. Long TTL → higher hit rate, longer staleness window. Base it on how often the row actually changes and how expensive a stale read is for that specific resource.

---

## The classic race condition (this is the real interview question)

Cache-aside has a well-known consistency gap between a concurrent **read** and **write** on the same key:

1. Request A (read) misses the cache, starts fetching from Postgres - gets the **old** value.
2. Request B (write) updates Postgres, then deletes the cache key.
3. Request A finishes and writes the **old** value it fetched *before* B's update into the cache - landing *after* B's delete.
4. The cache now holds stale data until the TTL naturally expires. No further write will trigger a delete, because as far as the system knows, nothing changed.

**Mitigations:**
- **Delayed double-delete** - delete the key again ~500ms–1s after the write, to clear out any stale value a slow concurrent read snuck in during the window.
- **Short TTL as a safety net** - bounds how long the staleness can last even in the worst case.
- **Write-through instead**, for data where read-after-write consistency actually matters (see Pattern 03).

This race is low-probability but real under load - naming it unprompted is a strong signal in an interview.

---

## Cache-aside vs write-through vs write-behind

| Pattern | Cache updated | Read consistency | Write latency | Best for |
|---|---|---|---|---|
| Cache-aside | Lazily, on read miss | Eventually consistent | Fast (delete-only on write) | Read-heavy, tolerant of brief staleness |
| Write-through | Synchronously, every write | Strong | Slower (write to cache + DB) | Read-after-write consistency required |
| Write-behind | Cache first, DB flushed async | Cache fresh, DB lags | Fastest | High write throughput, DB durability less time-critical |

Full treatment of the other two is Pattern 03.

---

## Interview Helper

**Q: Why cache-aside over write-through?**
Cache-aside only caches what's actually read, which fits read-heavy workloads with a large, mostly-cold dataset. Write-through keeps every write fresh in cache but pays that cost on every write, even for rows that may never be read again.

**Q: Why delete the cache key on update instead of writing the new value in directly?**
Delete is idempotent and self-healing - worst case is one extra cache miss. Overwriting directly is exposed to a read/write race that can leave stale data cached indefinitely.

**Q: Walk me through the race condition in cache-aside.**
(Explain the four-step sequence above - concurrent stale read lands after the write's delete.)

**Q: How do you stop a cache stampede when a hot key's TTL expires?**
Mutex/lock so only one request repopulates the key while others wait or serve stale-but-present data; request coalescing; jittered TTLs so keys don't expire in sync; background refresh before expiry. (Full implementation: Pattern 08.)

**Q: What happens if Redis is down?**
Fail open - catch the error, log it, serve from Postgres. Never let a Redis outage 500 the request.

**Q: How do you choose a TTL?**
Based on how often the underlying row changes and how costly a stale read is for that resource - not a fixed default across the whole app.

**Q: Does this scale across multiple app instances?**
Yes - Redis is shared state, not per-process memory. One instance's invalidation is immediately visible to every other instance's reads, unlike an in-process cache.

