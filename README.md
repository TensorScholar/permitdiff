# permitdiff

Deterministic pre-merge CI gate for AI-agent permission policies pairing JSONL scenario replay with
bounded static authority diffing to catch permission escalations, widened rule precedence, and
approval bypasses. Supports local Git-ref baselines, digest-bound expiring waivers, a bounded Claude
Code preapproval projection, and Console, JSON, Markdown, and SARIF reports.

Case study: https://muhammad-atashi.pages.dev/work/permitdiff · Release: `v0.1.0rc3` (Apache-2.0 · schema `permitdiff.dev/v1alpha1` · Python 3.11+)

## Verify

```bash
python -m pip install -e '.[dev]'
make check
# Starter CLI check (exits 2 on unwaived expansion): permitdiff init && cd permitdiff-starter && permitdiff compare policies/baseline.yaml policies/candidate.yaml corpus.jsonl --gate permitdiff-gate.yaml
```

## Measured & Boundaries

- **Validation suite (`make check`):** `ruff`, `mypy --strict` across 20 source files, JSON schema
  verification, package build, and `pytest` pass `387 passed` with `91.79%` total branch coverage
  (enforced gate `>= 90%`).
- **Dual-channel detection:** Scenario replay (`corpus.jsonl`) and static authority analysis remain
  separate diagnostic channels; `--strict` fails closed (exit `2`) whenever a changed rule cannot be
  shown non-expanding (`unknown`).
- **Reference transition:** Raising `refund.create` ceiling from `$100` to `$500` (`10,000 → 50,000`
  minor units) flags `1` observed privilege expansion (`$150` `deny → allow`) and `1` static
  `rule_scope_broadened` finding; starter gate blocks exit `2` on `refund-50` approval bypass.
- **Not claimed:** No external customer corpus result or independent validation is claimed;
  digest-bound waivers record reviewed exceptions rather than proving a change safe.
- **Scope limit:** Alpha schema (`permitdiff.dev/v1alpha1`); static analysis over-approximates
  declared authority, first-match hits do not prove corpus completeness, Claude Code projection
  covers a documented `dontAsk` / `permissions.allow` subset only, and PermitDiff is not a runtime
  authorizer, IAM system, sandbox, or formal security proof.

## Layout

```text
src/permitdiff/authority.py  # Bounded static authority diffing, precedence and scope-broadening checks
src/permitdiff/engine.py     # Policy evaluation, JSONL scenario replay, gate and waiver checks (gate.py)
src/permitdiff/adapters/     # Bounded Claude Code preapproval projection adapter (claude_code.py)
src/permitdiff/cli.py        # CLI (init, compare, claude compare, policy/corpus validate) & reporting.py
tests/ · benchmarks/         # 387 pytest tests (91.79% coverage), schema checks, 20k-scenario benchmark
```

License: [Apache-2.0](LICENSE) · Docs: [methodology](docs/methodology.md) · [limitations](docs/limitations.md) · [validation](validation/README.md)
