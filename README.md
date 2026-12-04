<h1 align="center">permitdiff</h1>

<p align="center">
  <strong>Release-time semantic diffs and CI gates for agent permission changes.</strong>
</p>

<p align="center">
  <a href="https://pypi.org/project/permitdiff/"><img alt="PyPI" src="https://img.shields.io/pypi/v/permitdiff.svg"></a>
  <a href="https://github.com/TensorScholar/permitdiff/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/TensorScholar/permitdiff/ci.yml.svg?branch=main&amp;label=CI"></a>
  <a href="LICENSE"><img alt="License: Apache-2.0" src="https://img.shields.io/badge/license-Apache--2.0-64748b"></a>
</p>

A YAML diff shows edited lines, not their authority consequences. In the shipped example, a new earlier `allow-low-value-refunds` rule takes precedence over the existing review rule, so `refund-50` changes from `require_approval` to `allow`. PermitDiff catches that observed bypass and independently analyzes the policy for authority expansion beyond the supplied scenarios.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TensorScholar/permitdiff/main/docs/assets/architecture-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/TensorScholar/permitdiff/main/docs/assets/architecture-light.svg">
    <img alt="PermitDiff pipeline: load policies, replay scenarios, check static authority, then emit a report and gate verdict" src="https://raw.githubusercontent.com/TensorScholar/permitdiff/main/docs/assets/architecture-light.svg" width="820">
  </picture>
</p>

## Run the intentional approval bypass

Install from PyPI, then use the policies and corpus in a source checkout:

```bash
git clone https://github.com/TensorScholar/permitdiff.git
cd permitdiff
python -m pip install permitdiff

NO_COLOR=1 TERM=dumb permitdiff compare \
  examples/baseline.yaml examples/candidate.yaml examples/corpus.jsonl \
  --gate examples/gate.yaml |
  grep -E '^(PermitDiff:| Observed privilege expansions| New allows| Approval bypasses| Static authority expansions)'
```

```text
PermitDiff: 1.0.0 → 1.1.0 [FAIL]
 Observed privilege expansions  1
 New allows                     1
 Approval bypasses              1
 Static authority expansions    1
```

The unfiltered command exits `2`: the comparison is valid, but the gate blocks `privilege_expansions`, `new_allows`, `approval_bypasses`, and `static_authority_expansions`. The full report also identifies the `refund-50` transition and the earlier rule that caused it.

## Two evidence channels

| Channel | What it reports |
| --- | --- |
| Observed differential evidence | Baseline/candidate transitions, new allows, approval bypasses, restrictions, and first-match rule-hit coverage for the supplied scenarios |
| Bounded static authority analysis | Scope widening, constraint weakening, deny narrowing, non-neutral rule changes, default relaxation, and precedence uncertainty over the declared policy change |

The channels stay separate. A scenario corpus cannot establish coverage outside its cases, while static findings are bounded declared-authority over-approximations rather than exhaustive effective-authority proofs. Unresolved static `unknown` findings fail closed under the strict gate.

## Gate and report controls

| Capability | Implemented behavior |
| --- | --- |
| Threshold gate | Fails on configured observed and static findings; a valid blocked comparison exits `2`. |
| Strict mode | Requires observed differential evidence linked to each unwaived static expansion and enables differential-evidence enforcement. |
| Waivers | Binds exact transition/finding fingerprints and baseline/candidate digests, with expiry and drift checks. |
| Git baselines | Resolves an exact policy blob from an already-fetched local Git ref; no implicit fetch or checkout. |
| Report formats | Console, JSON, Markdown, and SARIF. |
| Claude Code projection | Projects a documented `dontAsk` / `permissions.allow` subset, with explicit acknowledgement and evidence for supported projection gaps. |
| Starter workspace | `permitdiff init` writes example policies, a corpus, gate configuration, and a GitHub workflow. |

`--gate` and `--strict` are mutually exclusive. Exit `0` means comparison completed and any gate passed; exit `2` means a valid comparison was blocked or the CLI was used incorrectly; exit `1` means input loading or execution failed.

## CLI

| Command | Purpose |
| --- | --- |
| `permitdiff compare` | Compare two policies with a JSONL corpus and produce the semantic permission diff. |
| `permitdiff claude compare` | Compare the bounded Claude Code preapproval projection. |
| `permitdiff policy validate` | Validate a policy and print its canonical digest. |
| `permitdiff policy show` | Inspect ordered rules and effects. |
| `permitdiff corpus validate` | Validate scenarios and summarize their risk distribution. |
| `permitdiff init` | Create a starter workspace. |
| `permitdiff --version` | Print the installed version. |

Use `permitdiff COMMAND --help` for comparison, gate, Git, evidence, and report options. The current release is `v0.1.0rc3`; the schema remains `permitdiff.dev/v1alpha1`, so breaking changes are still possible before v1.

## Scope and evidence

PermitDiff is an alpha release-time semantic permission regression gate. It is not a runtime authorizer, credential broker, sandbox, identity provider, or proof of authorization safety. Rule-hit coverage is observed first-match coverage, not proof that the scenario corpus is adequate. A waiver records a bounded review exception; it does not make the underlying change safe.

The Claude adapter is a preapproval projection, not a complete effective-authority importer. Plugin capabilities, managed/user overrides, hooks, arbitrary rules, and WebFetch sandbox/network effects remain outside its modeled authority claim.

The public historical pilot reports two modeled preapproval expansions, not the effect of every changed setting. External-repository checks demonstrate packaging and bounded semantic compatibility, not third-party adoption. R3 has no committed confirmatory cases, and the repository does not claim independent precision/recall validation or CodeQL analysis.

Read the [methodology](docs/methodology.md), [threat model](docs/threat-model.md), and [limitations](docs/limitations.md) before using a clean report as a merge signal.

## Documentation

[Integrations](docs/integrations.md) · [Validation evidence](validation/README.md) · [Roadmap](ROADMAP.md) · [Security](SECURITY.md) · [Contributing](CONTRIBUTING.md)

Part of the [TensorScholar](https://github.com/TensorScholar) deterministic governance stack. Licensed under [Apache-2.0](LICENSE).
