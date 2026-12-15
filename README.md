# permitdiff

PermitDiff is a pre-merge CI gate for AI-agent permission policies. It pairs JSONL scenario replay with static authority diffing to catch privilege escalations, broader rule precedence, and approval bypasses, with support for local Git-ref baselines, expiring digest-bound waivers, a bounded Claude Code preapproval subset, and Console/JSON/Markdown/SARIF reports.

Case study: https://muhammad-atashi.pages.dev/work/permitdiff | Release: `v0.1.0rc3` (Apache-2.0, schema `permitdiff.dev/v1alpha1`, Python 3.11+)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/authority-gate-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/authority-gate-light.svg">
  <img alt="PermitDiff authority gate: JSONL scenario replay paired with static authority diffing, expiring waivers, and SARIF/JSON/Markdown reports" src="assets/authority-gate-light.svg" width="880">
</picture>

## Verify

```bash
python -m pip install -e '.[dev]'
make check
# Starter CLI check (exits 2 on unwaived expansion): permitdiff init && cd permitdiff-starter && permitdiff compare policies/baseline.yaml policies/candidate.yaml corpus.jsonl --gate permitdiff-gate.yaml
```

## Validation & Limits

- **Check gate (`make check`):** `ruff`, `mypy --strict` across 20 source files, JSON schema checks, package build, and `pytest` pass (`387 passed`, `91.79%` total branch coverage against a `>= 90%` gate).
- **Separate channels:** Scenario replay (`corpus.jsonl`) and static analysis stay separate. With `--strict`, any changed rule that cannot be shown non-expanding (`unknown`) fails closed with exit `2`.
- **Reference example:** Raising `refund.create` from `$100` to `$500` (`10,000 → 50,000` minor units) flags `1` observed expansion (`$150` `deny → allow`) and `1` static `rule_scope_broadened` finding; the starter gate exits `2` on `refund-50` approval bypass.

Limits: the schema is alpha (`permitdiff.dev/v1alpha1`) and no external customer corpus or independent validation is claimed. Digest-bound waivers record reviewed exceptions rather than proving a change safe. Static analysis over-approximates declared authority, first-match hits do not prove corpus completeness, the Claude Code projection covers a documented `dontAsk` / `permissions.allow` subset only, and PermitDiff is not a runtime authorizer, IAM system, sandbox, or formal security proof.

## Layout

```text
src/permitdiff/authority.py  # Bounded static authority diffing, precedence and scope-broadening checks
src/permitdiff/engine.py     # Policy evaluation, JSONL scenario replay, gate and waiver checks (gate.py)
src/permitdiff/adapters/     # Bounded Claude Code preapproval projection adapter (claude_code.py)
src/permitdiff/cli.py        # CLI (init, compare, claude compare, policy/corpus validate) & reporting.py
tests/ · benchmarks/         # 387 pytest tests (91.79% coverage), schema checks, 20k-scenario benchmark
```

License: [Apache-2.0](LICENSE) | Docs: [methodology](docs/methodology.md) · [limitations](docs/limitations.md) · [validation](validation/README.md)
