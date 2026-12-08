# 2027 update: Redis in AI serving

Redis earned a second job. Next to classic caching it now sits in the inference path of most AI services: vector search for retrieval, a semantic cache in front of paid LLM calls, and the online feature store that serving code reads on every request. The HA patterns in this repo (replication, cluster mode, failover in `docs/TOPOLOGIES.md` and `docs/FAILOVER.md`) still apply, but the failure questions change. A cache miss used to mean a slower database query. In AI serving it can mean a paid model call, a stale feature, or a retrieval result that quietly gets worse. This update covers the three AI patterns and the HA trade-offs behind them.

## 1. Vector search with Redis

Redis Stack and Redis 8 provide vector fields in hashes and JSON, with HNSW and FLAT indexes and hybrid queries that combine vector similarity with tag and numeric filters.

- Index design follows `docs/KEY_DESIGN.md`: one key per document chunk (`doc:{id}:chunk:{n}`), vectors in a hash field, and filter attributes (tenant, language, document type) stored as tag fields in the same hash so hybrid queries never need a second lookup.
- Memory is the capacity plan. A 1536 dimension float32 vector is about 6 KB; add HNSW graph overhead and plan roughly 8 to 10 KB per vector in RAM. One million chunks is therefore an 8 to 10 GB data set before replication. Run the math before choosing Redis over a disk-based search tier, and re-run it at every corpus milestone.
- Pin the embedding model in the index name (`idx:docs:emb-v3`). A model change means a new index and a controlled cutover, never an in-place mix of two models in one index.
- HA note: index rebuild after failover takes time proportional to corpus size. A replica that promotes without its index fully built serves empty retrieval, which the application reads as "no relevant documents." Alert on index size per node (see `scripts/redis_health.py` output habits) and gate traffic on index readiness after any failover.

## 2. Semantic cache for LLM calls

A semantic cache stores prior LLM answers and serves a stored answer when a new prompt is close enough to a cached one. It is the highest-leverage cost control in most LLM services, and the easiest one to get wrong.

- Key design: cache on a normalized prompt hash for exact repeats, and on embedding similarity for near repeats, with the model name and version inside the key namespace (`llm:{model}:{version}:...`, extending the `app:entity:id` scheme in `docs/KEY_DESIGN.md`). A cached answer from a previous model version is a wrong answer with good latency.
- Invalidation is the design, not an afterthought. Every entry gets a TTL matched to how fast the underlying facts change (minutes for operational data, days for stable reference answers), plus an explicit purge path per tenant and per topic for the day a wrong answer is found in production. If you cannot purge one topic without flushing everything, the cache is not production-ready.
- Stampede rules from `docs/CACHE_STAMPEDE.md` apply with money attached: when a hot entry expires, singleflight the recompute. One LLM call is a nuisance; ten thousand concurrent recomputes of the same viral prompt is an invoice. Probabilistic early refresh on hot keys keeps the herd from ever forming.
- Cost math, worked once with your own prices: at a 40 percent hit rate on 1 million prompts a month, the cache avoids 400,000 model calls. Multiply by your real per-call cost and compare with the Redis node cost. In most estates the cache pays for its HA replica pair many times over, which is the argument for never running it as a single node.
- Correctness guardrail: log similarity score on every semantic hit and sample hits for human review. A threshold set for savings will eventually serve a near answer to a different question; the review sample is how you find that day before your users do.

## 3. Online feature store patterns

Redis is the standard online store behind feature platforms because serving needs point reads at single-digit millisecond latency.

- One hash per entity (`feature:{entity_type}:{entity_id}`), one field per feature, written by the streaming job that also lands the offline copy. Feature names carry a version suffix when semantics change (`ctr_28d_v2`), so old and new models can read side by side during rollout.
- TTLs are a correctness tool here: set TTL slightly above the feature refresh interval, so a dead pipeline produces missing features (which models and monitors can detect) instead of silently stale features (which they cannot).
- Keep feature payloads small and bounded, per the big-key warnings in `docs/KEY_DESIGN.md`. A feature hash that grows without bound becomes a latency and replication problem at the worst possible time, which is during a traffic spike.
- Point-in-time correctness belongs to the offline store. Redis serves the latest value; training must never read Redis, or training and serving will disagree in ways that offline evaluation cannot reproduce.

## 4. HA trade-offs for cache-backed inference

- Failover behavior from `docs/FAILOVER.md` has a new cost dimension: during replica promotion, semantic cache and feature reads stall or miss. The application must degrade on purpose: bypass the cache and call the model (expensive but correct), serve without optional features (cheaper, slightly worse answers), or queue. Decide per endpoint in advance and encode it in client configuration, not during the incident.
- Cluster mode spreads vectors and features across shards, which also spreads the blast radius. A single shard loss in cluster mode should degrade one tenant slice, not the whole service, if keys are designed with tenant in the hash tag. Test this by killing a shard in staging and reading the retrieval quality metrics, not only the error rate.
- Eviction policy is an AI decision now. `allkeys-lru` can evict feature hashes and vector entries under memory pressure from a cache traffic spike. Give the AI serving data its own instance or cluster, separate from general application cache, with `noeviction` or `volatile-lru` chosen deliberately and memory headroom alerted at 70 percent.
- Budget line to state plainly in design reviews: the HA replica pair for the AI cache costs a fixed monthly amount. The outage it prevents is priced per incident in failed requests plus uncached model spend during the miss storm that follows a cold restart. In every estate measured so far, the replica pair is the cheaper of the two.

## Checklist

- [ ] Vector index named per embedding model, memory math done at current and next corpus size
- [ ] Semantic cache keyed by model and version, TTL per data class, per-topic purge path tested
- [ ] Singleflight recompute on hot cache entries, similarity scores logged and sampled
- [ ] Feature hashes versioned, TTL tied to refresh interval, training never reads the online store
- [ ] Degradation mode per endpoint decided and configured before the first failover
- [ ] AI serving data on its own cluster with deliberate eviction policy and memory alerts
