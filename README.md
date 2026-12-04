<h1 align="center">permitdiff</h1>

<p align="center">
  <strong>Catch silent permission escalations in agent policy PRs before merge.</strong>
</p>

<p align="center">
  <a href="https://pypi.org/project/permitdiff/"><img alt="PyPI" src="https://img.shields.io/pypi/v/permitdiff.svg"></a>
  <a href="https://github.com/TensorScholar/permitdiff/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/TensorScholar/permitdiff/ci.yml.svg?branch=main&amp;label=CI"></a>
  <a href="LICENSE"><img alt="License: Apache-2.0" src="https://img.shields.io/badge/license-Apache--2.0-64748b"></a>
</p>

A three-line YAML rule looks harmless in a pull request—until rule ordering places it ahead of your human-review guard and quietly flips `refund-50` from `require_approval` to `allow`.

### Why not `git diff` or OPA unit tests?

Line diffs show edited text, not authority consequences, and unit tests only catch scenarios someone remembered to write. **PermitDiff** pairs scenario replay with bounded static authority analysis so both observed approval bypasses and unexercised scope widening block CI.

## Quickstart

Install from PyPI, scaffold the starter workspace, and run the gate—no repo clone required:

```bash
python -m pip install permitdiff
permitdiff init
cd permitdiff-starter
permitdiff compare policies/baseline.yaml policies/candidate.yaml corpus.jsonl --gate permitdiff-gate.yaml
```

```text
PermitDiff: 1.0.0 → 1.1.0 [FAIL]
Analysis boundary: Observed transitions are effective only for the supplied review corpus; ...
 Scenarios                      5 
 Observed privilege expansions  1 
 New allows                     1 
 Approval bypasses              1 
 Restrictions                   0 
 Static authority expansions    1 
 Static authority unknowns      0 
 Uncovered candidate rules      0 
...
│ refund-50 │ high │ require_approval │ allow │ expanded │ review-destructive-actions → allow-low-value-refunds │
...
│ potential_expansion │ rule_added │ - → allow-low-value-refunds │ Candidate adds allow rule 'allow-low-value-refunds' ... │
...
│ privilege_expansions        │ 1 │ 0 │ unwaived privilege expansions exceed the configured gate │
│ new_allows                  │ 1 │ 0 │ unwaived transitions to allow exceed the configured gate │
│ approval_bypasses           │ 1 │ 0 │ unwaived approval-to-allow transitions exceed the configured gate │
│ static_authority_expansions │ 1 │ 0 │ unwaived static authority expansions exceed the configured gate │
```

The command exits `2` (valid comparison, gate blocked) and points directly to `refund-50` flipping from `require_approval` to `allow` because the new `allow-low-value-refunds` rule matched first.

## How it inspects a policy change

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TensorScholar/permitdiff/main/docs/assets/architecture-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/TensorScholar/permitdiff/main/docs/assets/architecture-light.svg">
    <img alt="PermitDiff pipeline: load policies, replay scenarios, check static authority, then emit a report and gate verdict" src="https://raw.githubusercontent.com/TensorScholar/permitdiff/main/docs/assets/architecture-light.svg" width="820">
  </picture>
</p>

PermitDiff keeps two evidence channels strictly separate:

- **Scenario replay:** Evaluates your JSONL corpus against baseline and candidate policies to report exact transitions, new allows, approval bypasses, restrictions, and first-match rule coverage.
- **Static authority scan:** Inspects the declared policy diff directly for scope widening, weakened constraints, narrowed denies, relaxed defaults, and precedence uncertainty. Under `--strict`, unresolved `unknown` findings fail closed.

## CI workflow controls

- **Gates & exit codes:** `--gate` checks configured thresholds; `--strict` (mutually exclusive) requires observed evidence linked to every unwaived static expansion. Exit `0` passes, `2` blocks (or flags invalid CLI usage), and `1` signals a load/runtime failure.
- **Digest-bound waivers:** Record temporary exceptions tied to exact finding fingerprints and policy digests, with expiry and drift checks.
- **Local Git baselines & reports:** Diff against any fetched local Git ref (no implicit fetch or checkout) and emit Console, JSON, Markdown, or SARIF.
- **Claude Code preapproval diffs:** `permitdiff claude compare` diffs a documented `dontAsk` / `permissions.allow` subset and flags unmodeled projection gaps.

## CLI

| Command | Purpose |
| --- | --- |
| `permitdiff init` | Scaffold starter policies, corpus, gate config, and GitHub workflow. |
| `permitdiff compare` | Diff two policies against a JSONL corpus and run optional gates. |
| `permitdiff claude compare` | Diff the bounded Claude Code preapproval projection. |
| `permitdiff policy validate` / `show` | Validate a policy with canonical digest, or inspect ordered rules. |
| `permitdiff corpus validate` | Validate scenarios and summarize risk distribution. |
| `permitdiff --version` | Print the installed version. |

Run `permitdiff COMMAND --help` for full options.

## Documentation

[Integrations](docs/integrations.md) · [Methodology](docs/methodology.md) · [Threat model](docs/threat-model.md) · [Limitations](docs/limitations.md) · [Validation evidence](validation/README.md) · [Roadmap](ROADMAP.md) · [Security](SECURITY.md)

## Current Scope

`v0.1.0rc3` is an alpha release-time gate on schema `permitdiff.dev/v1alpha1` (breaking schema changes remain possible before v1). It is not a runtime authorizer, credential broker, sandbox, or formal proof of authorization safety, and waivers record reviewed exceptions rather than making a change safe.

Static analysis over-approximates declared authority, first-match rule hits do not prove corpus completeness, and the Claude Code adapter models a documented preapproval subset only (plugins, managed/user overrides, hooks, and WebFetch network/sandbox effects remain outside its scope). See [limitations](docs/limitations.md) and [validation evidence](validation/README.md) for current empirical boundaries.

Part of the [TensorScholar](https://github.com/TensorScholar) stack. Licensed under [Apache-2.0](LICENSE).
