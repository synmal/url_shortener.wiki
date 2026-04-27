# Slug Generation

## Approach 1: Random Base58

Generates a random string of 4–15 characters from the Base58 alphabet, which excludes four visually ambiguous characters (`0`, `O`, `l`, `I`).

**Alphabet:** `123456789ABCDEFGHJKLMNPQRSTUVWXYZabcdefghijkmnopqrstuvwxyz` (58 characters)

```ruby
Base58Service.generate
# => "7xK9bQ"

Base58Service.generate(length: 8)
# => "3nRv8kJT"
```

Length is randomized per call (`4..15`) and clamped to stay within bounds. `LinkShortenerService` wraps creation in a retry loop (up to 3 attempts) on unique constraint violations.

**Pros:**
- Non-enumerable — slugs cannot be guessed or sequenced
- Variable length adds entropy, making brute-force enumeration impractical
- No external dependencies — uses built-in `SecureRandom`
- Compact keyspace — 4 characters alone yields ~11.3 million unique slugs

**Cons:**
- Not sequential — cannot be used for sorting by creation order
- Variable length — URLs differ in size, making UI layout less predictable
- No custom aliases — users cannot choose their own slug
- Case-sensitive — `abc123` and `ABC123` are different slugs

---

## Approach 2: ID to Base58

Encodes the database auto-increment ID directly into Base58. The first URL gets slug `1`, the second `2`, and so on.

```
Database ID 1       → "2"
Database ID 58      → "21"
Database ID 1000    → "Jt"
Database ID 100000  → "dh2"
```

**Pros:**
- Zero collisions — each ID is unique by definition, no retry logic needed
- Reversible — slug can be decoded back to an ID without a database lookup
- Short slugs — IDs 1–11.3M fit in just 4 Base58 characters
- Simple — no `SecureRandom`, no collision handling

**Cons:**
- **Enumerable** — anyone can visit `/1`, `/2`, `/3` to discover all short URLs. Major privacy concern.
- Predictable — competitors can guess future URLs
- Exposes business metrics — slug length reveals approximate total URLs created
- Distributed systems — auto-increment IDs don't work across multiple database instances without coordination

---

## Approach 3: Hash-based Truncation

Hashes the target URL (or a salted input) with SHA-256, then truncates to the desired length.

```
SHA-256("https://example.com") → a3f2b8c1d4e5...
Truncate to 6 chars             → "a3f2b8"
```

**Pros:**
- Deterministic — same URL can produce the same slug (if unsalted), enabling deduplication
- Content-addressable — same URL always maps to the same hash
- Fast — hashing is computationally cheap

**Cons:**
- Collision-prone when truncated — a 6-character hex slug has only 16.7M combinations. Birthday paradox makes collisions likely after ~4,000 URLs
- Not URL-safe by default — hex output wastes character space; Base64 includes `/` and `+`
- Still needs collision retry — same problem as random, but with worse odds per attempt

---

## Approach 4: Hashids

Encodes auto-increment IDs into short, reversible strings using a secret salt. Output appears random but is deterministic given the salt.

```
ID 1  + salt "my_secret" → "oj9x"
ID 2  + salt "my_secret" → "ka3m"
ID 3  + salt "my_secret" → "zR7p"
```

**Pros:**
- Non-enumerable — sequential IDs produce non-sequential slugs
- Zero collisions — each ID maps to exactly one slug
- Reversible — decode slug back to ID without a database lookup
- Customizable — supports Base58 alphabet and minimum length enforcement

**Cons:**
- Salt dependency — if the salt is leaked or lost, the scheme is compromised. Rotating the salt invalidates all existing slugs
- Still reveals scale — statistical analysis of slug distribution can estimate total records
- Library dependency — requires a third-party gem
- Single-database assumption — encoding assumes one authoritative ID source

---

## Approach 5: Snowflake / Time-based IDs

Generates 64-bit integers from timestamp (41 bits), machine ID (10 bits), and sequence number (12 bits), then encodes to Base58.

```
| 41 bits: timestamp (ms) | 10 bits: machine ID | 12 bits: sequence |
→ encode to Base58 → "3gD5kR7q" (~11 chars)
```

**Pros:**
- Distributed-friendly — multiple servers generate IDs without coordination
- Time-sortable — IDs are chronologically ordered by design
- Zero collisions — machine ID + sequence guarantees uniqueness
- High throughput — thousands of IDs per millisecond per machine

**Cons:**
- Long slugs — 64-bit integers always encode to ~11 Base58 characters
- Clock dependency — relies on system clock; NTP adjustments can cause issues
- Machine ID management — each server needs a unique ID assigned
- Over-engineered for single-server — distributed guarantees are unnecessary at this scale

---

## Why Random Base58 Was Chosen

### Privacy

This is the deciding factor. A URL shortener is a shared service — users create short URLs that may point to private documents, internal dashboards, or personal content. If slugs are enumerable (Approach 2) or reversible (Approach 4), anyone can discover or decode other users' URLs. Random Base58 slugs are non-enumerable and non-reversible by design.

### Compact keyspace

A 4-character Base58 slug already provides ~11.3 million unique values. The total keyspace across all lengths (4–15) is approximately **4.7 × 10²⁶** — effectively unlimited for any realistic deployment.

| Slug Length | Combinations |
|-------------|-------------|
| 4 chars | 11.3 million |
| 5 chars | 656 million |
| 6 chars | 38 billion |
| 7 chars | 2.2 trillion |
| 8+ chars | Exponential growth |

### No dependencies

Ruby's `SecureRandom.base58` is built into the standard library. No gems, no salt management, no machine ID coordination. Less moving parts means fewer failure modes.

### Collision resilience

At 1 million URLs, the probability of a collision on a single 4-character slug attempt is roughly 1 in 11 — low enough that the 3-retry mechanism handles it trivially. As the service grows, the random length distribution naturally favors longer slugs with exponentially larger sub-keyspaces.

### Defense in depth

Slugs are validated at three independent layers — route constraint, model validation, and database unique index — so no single point of failure can introduce duplicate or malformed slugs.

```ruby
# Route — invalid formats never reach the controller
get "/:slug", to: "short_urls#show",
    constraints: { slug: /[1-9A-HJ-NP-Za-km-z]{4,15}/ }

# Model — format + case-sensitive uniqueness
BASE58_SLUG = /\A[1-9A-HJ-NP-Za-km-z]{4,15}\z/
validates :slug, presence: true, uniqueness: { case_sensitive: true },
                 format: { with: BASE58_SLUG }

# Database — unique index as final guarantee
add_index :short_urls, :slug, unique: true
```

---

## Performance Comparison

_Benchmarked with 100,000 slug generations per approach on Ruby 4.0.2 (aarch64-linux), Rails 8.1, Docker on AWS Lightsail. Script: `benchmarks/slug_generation_benchmark.rb`._

### Generation Throughput

| Approach | Time (s) | Ops/sec | Avg Slug Length |
|----------|----------|---------|-----------------|
| ID to Base58 | 0.036 | ~2.78M | 2.66 (min 1, max 3) |
| Hash Truncation | 0.097 | ~1.03M | 6.00 (fixed) |
| Snowflake | 0.115 | ~870K | 10.00 (fixed) |
| Random Base58 | 0.364 | ~275K | 9.56 (min 4, max 15) |
| Hashids | 1.102 | ~91K | 4.00 (fixed) |

### Collision Rate

| Approach | Variant | Collisions | Rate |
|----------|---------|------------|------|
| ID to Base58 | Sequential IDs | 0 | 0% |
| Snowflake | Time-based IDs | 0 | 0% |
| Random Base58 | 4-15 char (variable) | 4 | 0.004% |
| Hash Truncation | 8-char hex | 4 | 0.004% |
| Random Base58 | 4-char only | 421 | 0.421% |
| Hash Truncation | 6-char hex | 291 | 0.291% |
| Hash Truncation | 6-char hex (salted) | 317 | 0.317% |

### Analysis

All approaches share the same read path — a single B-tree index lookup on `slug` (O(log n)). Differences are in generation cost and collision handling.

**Approach 1: Random Base58** — `SecureRandom.base58` is sub-microsecond. Variable length adds negligible overhead. The 3-retry loop is the only write penalty: at 1M URLs against the 4-char keyspace (11.3M), collision probability per attempt is ~8.7%. With 3 retries, failure probability drops to ~0.07%. Rarely triggered at realistic volumes.

**Approach 2: ID to Base58** — Trivial base conversion, no randomness, no retries. Zero collision risk by definition. Theoretically the fastest write path. Slugs decode back to IDs without a database query.

**Approach 3: Hash-based Truncation** — SHA-256 is fast but wasted when truncated. The critical weakness is collision rate: a 6-char hex slug has ~16.7M combinations, and the birthday paradox makes collisions likely (~50%) after ~4,500 URLs. Deterministic hashing means same input always produces the same collision — salting is required as a workaround, adding complexity.

**Approach 4: Hashids** — Salted alphabet permutation encoding, sub-microsecond. Zero collisions (each ID maps to one slug). Single INSERT, no retries. Slugs are reversible like Approach 2.

**Approach 5: Snowflake / Time-based** — Most complex generation: bit manipulation across 3 fields, clock sync awareness, sequence overflow handling. Still microseconds, but highest overhead. Zero collisions via machine ID + sequence. Time-sortable slugs could enable index optimizations for range queries.

### Summary Ranking

| Rank | Approach | Gen Cost | Collision Risk | Retry Cost | Read Cost | Complexity |
|------|----------|----------|----------------|------------|-----------|------------|
| 1 | ID to Base58 | Lowest | None | None | Lowest | Lowest |
| 2 | Hashids | Low | None | None | Low | Medium |
| 2 | Snowflake | Medium | None | None | Low | High |
| 4 | Random Base58 | Low | Very Low | Rare | Low | Low |
| 5 | Hash Truncation | Low | **High** | **Frequent** | Low | Low |

Random Base58 ranks 4th on pure performance but makes the right tradeoff — negligible performance penalty for meaningfully better privacy. Approaches 1 and 4 are the only ones that are both non-enumerable and performant; Random Base58 wins on simplicity (no salt management, no library dependency).
