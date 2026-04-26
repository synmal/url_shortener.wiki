# Limitations & Scalability

## Limitations

| Limitation | Impact | Workaround |
|------------|--------|------------|
| **Not sequential** | Slugs can't be sorted by creation time. | Use database `created_at` timestamps for ordering. Dashboard already sorts chronologically. |
| **Variable length** | URLs range 4–15 chars; UI layouts must accommodate the maximum. | Design UI for the 15-char maximum. Shorter slugs are a visual bonus. |
| **No custom aliases** | Users cannot choose memorable slugs like `/my-link`. | Add an optional `alias` column with the same validation rules. If provided, use it instead of random generation. |
| **Case-sensitive** | `abc123` and `ABC123` are different slugs. May confuse users on case-insensitive systems. | Normalize to lowercase if needed. This halves the keyspace (~2× reduction) but remains astronomically large. |
| **No expiration** | Slugs are permanent. No TTL or auto-cleanup. | Add an `expires_at` column with a scheduled Sidekiq worker to purge expired records. |
| **Single-database** | Random generation assumes one database with a unique index. | For multi-database setups, use Snowflake IDs encoded to Base58 or include a shard prefix in the slug. |
| **Retry ceiling** | 3 retries may not be enough if the keyspace is near exhaustion. | Dynamically increase the minimum slug length as usage grows (e.g., raise floor from 4 → 5 after 5 million URLs). |

---

## Scalability

The current design scales comfortably to **hundreds of millions of short URLs** without architectural changes.

### Read path

A single B-tree index lookup on `slug` — O(log n). PostgreSQL serves millions of indexed lookups per second on modest hardware. The redirect flow (`GET /:slug`) is the highest-traffic path and requires no joins or complex queries.

### Write path

An `INSERT` with a unique constraint check — O(log n) for the index probe. Collisions are handled by retry (up to 3 attempts). At realistic volumes (millions of URLs against an 11.3M+ keyspace), collision probability per attempt remains below 1%.

### Concurrency

The `visits_count` counter uses `ShortUrl.update_counters` — an atomic SQL `UPDATE` — avoiding race conditions under concurrent redirect traffic. No row-level locking or application-level mutexes needed.

### Practical ceiling

The bottleneck is the database's ability to serve concurrent reads/writes on the indexed `slug` column, not the keyspace. With proper connection pooling and read replicas, PostgreSQL handles this well into the hundreds of millions of rows. Beyond that, the workarounds listed above (dynamic length floor, sharding, Snowflake encoding) provide clear upgrade paths without re-architecture.
