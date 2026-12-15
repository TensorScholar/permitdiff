# Documentation index

Core documents:

- [Methodology](methodology.md) - the two deterministic evidence channels and their limits
- [Limitations](limitations.md) - what a passing gate does and does not establish
- [Threat model](threat-model.md) - assets, adversaries, and trust boundaries
- [Architecture](architecture.md) - component layout and data flow
- [Gate reference](gate-reference.md) - gate thresholds and outcomes
- [Policy reference](policy-reference.md) - policy document fields
- [Corpus reference](corpus-reference.md) - scenario corpus format
- [Integrations](integrations.md) - GitHub Actions and CI usage
- [Docker reproducibility](docker-reproducibility.md) - dependency pinning and hashes
- [Release readiness](release-readiness.md) - evidence required before publishing
- [Roadmap](../ROADMAP.md) - product direction and non-goals
- [Research-derived roadmap](research-derived-roadmap.md) - audit-driven hardening phases
- [Progress tracker](PROGRESS_TRACKER.md) - dated point-in-time snapshot
- [ADRs](adr/) - architecture decision records

Frozen R3 research contracts (preregistered artifacts; later versions supersede earlier ones where applicable, e.g. the v3 pre-execution lock supersedes v2 while reusing it as an integrity prerequisite). Do not edit; changes invalidate the frozen record pinned by `scripts/lock_r3_exploratory_corpus_v3.py`:

- Protocol: [benchmark protocol](r3-benchmark-protocol.md), [exploratory corpus plan](r3-exploratory-corpus-plan.md), [measurement contract amendment](r3-measurement-contract-amendment.md), [review trigger scoring](r3-review-trigger-scoring.md), [scenario provenance](r3-scenario-provenance.md), [review packets](r3-review-packets.md), [adjudications](r3-adjudications.md)
- Execution boundary: [discovery harness](r3-discovery-harness.md), [screening](r3-screening.md), [public materialization](r3-public-materialization.md), [pre-execution lock](r3-pre-execution-lock.md), [pre-execution lock v3](r3-pre-execution-lock-v3.md), [pre-discovery hardening](r3-pre-discovery-hardening.md), [freeze completion](r3-freeze-completion.md), [strategic review response](r3-strategic-review-response.md)

Schema files (`r3-*.schema.json`) sit beside these documents and are validated by `scripts/generate_schemas.py --check`.
