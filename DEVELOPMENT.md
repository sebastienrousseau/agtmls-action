<!-- SPDX-FileCopyrightText: 2026 Sebastien Rousseau -->
<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# Development Guide

Single entry point for working on `agtmls-action`: toolchain setup, local CI gate
reproduction, repository layout, and lockstep release flow.

## Toolchain

| Tool | Version | Purpose |
| :--- | :--- | :--- |
| Node.js | 20+ | Runs the composite action, `node --test`, and `check-vendor-fresh.mjs` |
| oxlint | ^1.0.0 | Lints `src`, `scripts`, and `test` |

## Everyday Commands

```console
AGTMLS_SPEC=../agtmls-spec node scripts/check-vendor-fresh.mjs
npm test
npm run lint
```

## Layout

- `action.yml`: GitHub Action interface.
- `src/`: Runner, SARIF generator and sticky PR comment renderer.
- `vendor/wasm/`: Vendored `agtmls-wasm` module built with `--remap-path-prefix`.
- `scripts/check-vendor-fresh.mjs`: Verifies embedded rules match `agtmls-spec`.

## Lockstep Release Model

`agtmls-action` releases in lockstep with all eight AgtMLS family repositories on the
`0.0.x` patch line (`v0.0.1` -> `v0.0.999` -> `v0.1.0`). Commits and release
tags are signed with keys in `KEYS.asc`. See
[`agtmls/docs/IMPLEMENTATION-PLAN.md`](https://github.com/sebastienrousseau/agtmls/blob/main/docs/IMPLEMENTATION-PLAN.md)
for the shared family roadmap and audit scorecard.
