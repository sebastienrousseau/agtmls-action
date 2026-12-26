<!-- SPDX-FileCopyrightText: 2026 Sebastien Rousseau -->
<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# AGENTS.md

`agtmls-action` is the offline GitHub Action that audits agent skills and agent configs in pull requests, emitting SARIF and sticky summary comments. Read this file in full before changing anything.

## Master Standards and Authoritative Sources of Truth

All contributions to `agtmls-action` MUST comply with the maintainer's portfolio
standards published in
[`sebastienrousseau/standards`](https://github.com/sebastienrousseau/standards):

- [`AGENTS.md`](https://github.com/sebastienrousseau/standards/blob/main/AGENTS.md): Code Repositories Standard
- [`README-TEMPLATE.md`](https://github.com/sebastienrousseau/standards/blob/main/README-TEMPLATE.md): Canonical README Standard
- [`REPO-STANDARD.md`](https://github.com/sebastienrousseau/standards/blob/main/REPO-STANDARD.md): Repository Gold Standard
- [`PR-TEMPLATE.md`](https://github.com/sebastienrousseau/standards/blob/main/PR-TEMPLATE.md): Pull Request Specification
- [`IMPLEMENTATION-PLAN-TEMPLATE.md`](https://github.com/sebastienrousseau/standards/blob/main/IMPLEMENTATION-PLAN-TEMPLATE.md): Implementation Plan Standard

## Core Invariants

1. **Strict SemVer lockstep sequencing**: Public releases stay on the `0.0.x`
   line, advance by exactly `0.0.1`, and ship in lockstep across all eight
   AgtMLS family repositories (`Decision D18`). `v0.1.0` is forbidden until
   `v0.0.999` exists.
2. **Dependency discipline**: Add no third-party dependency of any kind
   (runtime, build, test, CI action, tool) without explicit human approval
   (`AGENTS.md` section 11).
3. **Preserve dual licensing**: The repository is dual-licensed under
   `Apache-2.0 OR MIT`. Every file declares an SPDX license header or is
   covered by `REUSE.toml`.
4. **Four engineering principles**: Data first, simplicity first, surgical
   changes, show me the code (`AGENTS.md` section 12).
5. **Signed commits and tags**: All maintainer commits and release tags are
   signed with keys listed in `KEYS.asc`.

6. **Zero runtime downloads**: The WASM analyzer is vendored under `vendor/wasm/` (ADR 0001) and gated for freshness.
7. **Never echo matched payloads**: SARIF, annotations, and PR comments emit rule messages only.

## Before You Claim To Be Done

Run the repository verification gate locally and report exact observed output:

```console
AGTMLS_SPEC=../agtmls-spec node scripts/check-vendor-fresh.mjs && npm test
```

Before starting any task, check open Dependabot PRs, security alerts, open
issues, and CI status on `main` (`AGENTS.md` section 0), and fix hygiene
issues first.

## Handover Commands

Handover commands left to the human go into `/tmp/agtmls-action/<script-name>.sh` and
are invoked with `zsh /tmp/agtmls-action/<script-name>.sh`.
