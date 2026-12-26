<!-- SPDX-FileCopyrightText: 2026 Sebastien Rousseau -->
<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

<p align="center">
  <img src="https://cloudcdn.pro/agtmls/v1/logos/agtmls.svg" alt="AgtMLS logo" width="128" />
</p>

<h1 align="center">agtmls-action</h1>

<p align="center">
  Static security analysis for agent skills and agent configs, delivered as inline SARIF pull-request annotations and sticky PR comments.
</p>

<p align="center">
  <a href="https://github.com/sebastienrousseau/agtmls-action/actions"><img src="https://img.shields.io/github/actions/workflow/status/sebastienrousseau/agtmls-action/ci.yml?style=for-the-badge&logo=github" alt="Build" height="28" /></a>
  <a href="https://github.com/sebastienrousseau/agtmls-action/releases"><img src="https://img.shields.io/github/v/release/sebastienrousseau/agtmls-action?style=for-the-badge&color=fc8d62&logo=github&label=Release" alt="Release" height="28" /></a>
  <a href="https://sebastienrousseau.com/agtmls/"><img src="https://img.shields.io/badge/docs-reference-blue.svg?style=for-the-badge&labelColor=555555&logo=markdown" alt="Docs" height="28" /></a>
  <a href="https://scorecard.dev/viewer/?uri=github.com/sebastienrousseau/agtmls-action"><img src="https://img.shields.io/ossf-scorecard/github.com/sebastienrousseau/agtmls-action?style=for-the-badge&label=OpenSSF%20Scorecard&logo=openssf" alt="OpenSSF Scorecard" height="28" /></a>
  <a href="LICENSE-APACHE"><img src="https://img.shields.io/badge/license-Apache--2.0%20OR%20MIT-blue.svg?style=for-the-badge" alt="License: Apache-2.0 OR MIT" height="28" /></a>
  <a href="docs/POLICIES.md"><img src="https://img.shields.io/badge/node-20%2B-93450a.svg?style=for-the-badge&logo=node.js" alt="Node 20+" height="28" /></a>
</p>

<p align="center">
  <img src="https://cloudcdn.pro/agtmls/v1/images/ecosystem-architecture-v1.svg" alt="AgtMLS Eight-Repository Lockstep Ecosystem Architecture" width="100%" />
</p>

---

## Contents

**Getting started**

- [Install](#install): pin `sebastienrousseau/agtmls-action@v0.0.36` in GitHub Actions
- [Requirements](#requirements): toolchain floor, platforms
- [Quick Start](#quick-start): upload SARIF to code scanning and enable sticky PR comments

**The agtmls-action ecosystem**

- [The agtmls-action ecosystem](#the-agtmls-action-ecosystem): all eight lockstep AgtMLS repositories

**Library reference**

- [Capabilities at a glance](#capabilities-at-a-glance): the current surface by theme
- [Ecosystem comparison](#ecosystem-comparison): short matrix; full table at [`docs/COMPARISON.md`](docs/COMPARISON.md)
- [Benchmarks](#benchmarks): performance budgets and measurement policy
- [Features](#features): core design, contracts and guarantees
- [Configuration](#configuration): options, inputs and environment variables
- [Examples](#examples): runnable examples and fixtures

**Operational**

- [When not to use agtmls-action](#when-not-to-use-agtmls-action): explicit boundaries and non-goals
- [Development](#development): local commands, tests and CI gates
- [Security](#security): vulnerability reporting, boundaries and supply-chain controls
- [Documentation](#documentation): reference docs and shared implementation plan
- [Stability guarantees](#stability-guarantees): SemVer axis, output stability and toolchain floor
- [License](#license)

---

## Install

Reference the pinned release tag in `.github/workflows/`:

```yaml
- uses: sebastienrousseau/agtmls-action@v0.0.36
```

---

## Requirements

- **GitHub Actions runner** (Ubuntu, macOS or Windows) with Node.js 20+.
- **Zero runtime downloads:** the analyzer is vendored under `vendor/wasm/`.

---

## Quick Start

```yaml
permissions:
  contents: read
  security-events: write

steps:
  - uses: actions/checkout@v5
  - uses: sebastienrousseau/agtmls-action@v0.0.36
    id: audit
    with:
      path: .claude/skills
      fail-on: high
  - uses: github/codeql-action/upload-sarif@v4
    if: always()
    with:
      sarif_file: ${{ steps.audit.outputs.sarif-file }}
```

With sticky pull-request summary comments (`comment: true`):

```yaml
on: pull_request

concurrency:
  group: agtmls-${{ github.event.pull_request.number }}
  cancel-in-progress: true

permissions:
  contents: read
  pull-requests: write

steps:
  - uses: actions/checkout@v5
    with:
      fetch-depth: 0
  - uses: sebastienrousseau/agtmls-action@v0.0.36
    with:
      comment: true
```

---

## The agtmls-action ecosystem

`agtmls-action` vendors `agtmls-wasm` (compiled from `agtmls-core` and `agtmls-spec`) so pull requests run the exact same 57 rules offline with no Rust toolchain or registry fetches at audit time.

| Component | Purpose | Use case |
| :--- | :--- | :--- |
| [`agtmls`](https://github.com/sebastienrousseau/agtmls) | The registry, CLI and reference implementation (Python) | Install, verify and audit skills |
| [`agtmls-spec`](https://github.com/sebastienrousseau/agtmls-spec) | Normative documents, rules as data, schemas, conformance corpus | Implement a conforming tool |
| [`agtmls-core`](https://github.com/sebastienrousseau/agtmls-core) | Rust engine: digest, rules, analyzers, lockfile | Embed verification in a Rust tool |
| [`agtmls-wasm`](https://github.com/sebastienrousseau/agtmls-wasm) | `@sebastienrousseau/agtmls-wasm`, the engine compiled to WebAssembly | Run the analyzer in Node or a browser |
| [`agtmls-action`](https://github.com/sebastienrousseau/agtmls-action) | GitHub Action emitting SARIF to code scanning | Audit skills in pull requests |
| [`agtmls-mcp`](https://github.com/sebastienrousseau/agtmls-mcp) | Model Context Protocol server over stdio | Give an agent registry tools and resources |
| [`agtmls-lsp`](https://github.com/sebastienrousseau/agtmls-lsp) | Language server: diagnostics, frontmatter completion, code actions | Author skills in an editor |
| [`agtmls-scorecard`](https://github.com/sebastienrousseau/agtmls-scorecard) | Automated rubric scorer against `agtmls/docs/SCORECARD.md` | Gate repository quality in CI |

---

## Capabilities at a glance

| Area | Capability | Status |
| :--- | :--- | :--- |
| SARIF output | Uploads inline code-scanning annotations with stable rule IDs and help links | Shipped |
| Sticky PR comments | Single updated summary comment listing findings and changed agent configs | Shipped |
| Vendored offline engine | Zero runtime downloads; verified fresh against `agtmls-spec` in CI | Shipped |
| Secret-safe reporting | Emits rule messages only, never echoes matched secrets or payloads | Shipped |

---

## Ecosystem comparison

`agtmls-action` audits skills and agent configs offline inside your runner without uploading source prose to any external scanning service.

| Capability | `agtmls-action` | Hosted PR Scanners |
| :--- | :---: | :---: |
| Runs offline in runner | Yes (vendored WASM) | No |
| SARIF code scanning | Yes | Partial |
| Watches agent config diffs | Yes (`.claude/`, `.mcp.json`, `AGENTS.md`, etc.) | No |

See [`docs/COMPARISON.md`](docs/COMPARISON.md) for the complete family matrix.

---

## Benchmarks

Executes the full 57-rule WASM analyzer under Node.js 20+ in ~250 ms per skill directory with zero install latency.

---

## Features

### What it detects

| Rule class | Detects |
| :--- | :--- |
| `AGT-STEG` | Invisible code points (zero-width, bidi overrides, variation selectors, soft hyphens, Unicode tags) |
| `AGT-INJ` | Instruction overrides and jailbreak phrasing |
| `AGT-EXEC` | Pipe-to-shell execution, credential access, reverse shells |
| `AGT-EXFIL` | Markdown image pingbacks leaking context |
| `AGT-CAP` & `AGT-POLICY` | Frontmatter capability escalation and policy contradictions |
| `AGT-HOOK`, `AGT-MCP`, `AGT-SUPPLY`, `AGT-PERM`, `AGT-CI` | Unsafe hooks, unpinned MCP servers/runners, dangerous CI triggers |
| `AGT-PERSIST`, `AGT-INST`, `AGT-RENDER`, `AGT-SUPPRESS`, `AGT-ATTR` | Persistence, destructive installers, hidden channels and scanner suppression |

---

## Configuration

| Input | Default | Meaning |
| :--- | :--- | :--- |
| `path` | `.` | Directory to audit |
| `fail-on` | `high` | `critical` / `high` / `medium` / `low` / `never` |
| `sarif-file` | `agtmls.sarif` | Output SARIF path |
| `rules` | *(embedded)* | Optional `agtmls-spec` rules directory |
| `comment` | `false` | Maintain one updated PR summary comment |
| `github-token` | `${{ github.token }}` | Token for posting comments (`pull-requests: write`) |

---

## Examples

- See [Quick Start](#quick-start) for SARIF upload and sticky PR comment workflows.
- [`test/`](test/): 18 automated tests covering SARIF output, PR comments, and vendor freshness.

---

## When not to use agtmls-action

- **Automatic code fixes.** This action reports findings; use `agtmls-lsp` for safe editor quick-fixes.
- **Runtime sandboxing.** Static analysis is first-stage CI triage.

---

## Development

```bash
AGTMLS_SPEC=../agtmls-spec node scripts/check-vendor-fresh.mjs
npm test
```

---

## Security

Analysis happens entirely inside the runner with zero external uploads and zero runtime package downloads (see [ADR 0001](docs/adr/0001-vendor-the-analyzer.md)). Comments and SARIF never repeat matched payload text. CI enforces `harden-runner` `egress-policy: block` and OpenSSF Scorecard.

Report vulnerabilities according to [`SECURITY.md`](SECURITY.md).

---

## Documentation

| Document | Purpose |
| :--- | :--- |
| [`action.yml`](action.yml) | Composite action inputs and outputs |
| [`docs/adr/0001-vendor-the-analyzer.md`](docs/adr/0001-vendor-the-analyzer.md) | Why the WASM analyzer is vendored |
| [`vendor/wasm/README.md`](vendor/wasm/README.md) | Reproducible WASM rebuild instructions |
| [`DEVELOPMENT.md`](DEVELOPMENT.md) | Toolchain setup and local CI reproduction |
| [`docs/POLICIES.md`](docs/POLICIES.md) | Toolchain floor, dependency and support policies |
| [`docs/COMPARISON.md`](docs/COMPARISON.md) | Ecosystem comparison context |
| [`AGENTS.md`](AGENTS.md) | Invariants for AI-assisted contributors |
| [`SECURITY.md`](SECURITY.md) | Private disclosure policy and trust boundaries |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Pull request and commit signing guidelines |
| [`CHANGELOG.md`](CHANGELOG.md) | Per-release history |
| [`agtmls/docs/IMPLEMENTATION-PLAN.md`](https://github.com/sebastienrousseau/agtmls/blob/main/docs/IMPLEMENTATION-PLAN.md) | Shared family roadmap and scored audit |

---

## Stability guarantees

- **SemVer axis:** strict `0.0.x` lockstep releases (`@v0.0.36`) plus rolling `v0` major tag moved on release.
- **Vendor freshness:** CI fails if `vendor/wasm` drifts from `agtmls-spec`.

---

## License

Dual-licensed under the **Apache License, Version 2.0** and the **MIT License**,
at your option:

- [Apache License, Version 2.0](LICENSE-APACHE)
- [MIT License](LICENSE-MIT)

<p align="right"><a href="#contents">Back to Top</a></p>
