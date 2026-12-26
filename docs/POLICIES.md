<!-- SPDX-FileCopyrightText: 2026 Sebastien Rousseau -->
<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# Policies

## Toolchain Floor

Requires Node.js 20+ (verified on Ubuntu, macOS and Windows in CI).

## Dependency Discipline

Zero runtime npm dependencies; vendored WebAssembly module executes offline inside the runner.

## Versioning and Support

- Releases follow the strict `0.0.x` patch line in lockstep across all eight
  AgtMLS family repositories (`agtmls`, `agtmls-spec`, `agtmls-core`,
  `agtmls-wasm`, `agtmls-action`, `agtmls-lsp`, `agtmls-mcp`,
  `agtmls-scorecard`).
- Security issues are handled privately per [`SECURITY.md`](../SECURITY.md).
- Dual-licensed under Apache-2.0 OR MIT with SPDX headers and `REUSE.toml`.
