# Short URL Path Solution

This wiki documents the design decisions behind the URL shortener's slug generation strategy — what approaches were considered, why Random Base58 was chosen, its limitations, and how it scales.

## Approaches Considered

Six slug generation strategies were evaluated:

| # | Approach | Collision Risk | Enumerable | Privacy | Complexity |
|---|----------|---------------|------------|---------|------------|
| 1 | [Random Base58](/synmal/url_shortener/wiki/Slug-Generation) *(chosen)* | Very low | No | High | Low |
| 2 | ID to Base58 | None | Yes | Low | Very low |
| 3 | Hash-based truncation | Medium | No | High | Low |
| 4 | Hashids | None | No | Medium | Medium |
| 5 | NanoID | Very low | No | High | Low |
| 6 | Snowflake / Time-based | None | Partially | Medium | High |

## Next

- **[Slug Generation](/synmal/url_shortener/wiki/Slug-Generation)** — detailed breakdown of each approach and why Base58 was chosen
- **[Limitations & Scalability](/synmal/url_shortener/wiki/Limitations-&-Scalability)** — known limitations, workarounds, and scaling analysis
