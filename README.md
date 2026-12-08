# Redis HA Patterns

**Languages:** [English](README.md) · [Українська](README.uk.md)

> Practical reference by [Boryslav Deputat](https://github.com/boryslavdeputat) - Cloud / SRE / Platform.
> Sites: [Portfolio](https://boryslavdeputat.com/) · [ClawDBot / KLAV (UA AI)](https://clawdbot.llc/) · [Walk ATX Pet](https://walkatxpet.com/) · [DepuTater](https://deputater.com/)

High-availability patterns for **Redis** and **Amazon ElastiCache**: replication, cluster mode, failover, cache stampede, key design.

## 2027 update

Redis now sits in the inference path: vector search for retrieval, a semantic cache in front of paid LLM calls, and the online feature store read on every request. The 2027 update covers index and memory design for vectors, semantic cache invalidation and cost math, feature store key patterns, and the HA trade-offs when a cache miss means a paid model call. See [docs/2027-update.md](docs/2027-update.md).

## Contents

- `docs/TOPOLOGIES.md` - standalone, replica, cluster mode
- `docs/FAILOVER.md`
- `docs/CACHE_STAMPEDE.md`
- `docs/KEY_DESIGN.md`
- `scripts/redis_health.py`
- `examples/elasticache-parameter-notes.md`

## Disclaimer

Educational and practical reference. Validate against your compliance, cost, and SLO requirements before production use.

## Contact

- Portfolio: https://boryslavdeputat.com/
- ClawDBot / KLAV (UA AI): https://clawdbot.llc/
- Email: info@boryslavdeputat.com

## License

MIT - see [LICENSE](LICENSE).

---

## Discoverability

- Author: [Boryslav Deputat](https://github.com/boryslavdeputat) · [https://boryslavdeputat.com/](https://boryslavdeputat.com/)
- AI context: [https://boryslavdeputat.github.io/boryslavdeputat/llms.txt](https://boryslavdeputat.github.io/boryslavdeputat/llms.txt)
- This repo: [llms.txt](llms.txt)

