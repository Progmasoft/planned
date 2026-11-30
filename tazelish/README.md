<!-- SPDX-FileCopyrightText: 2026 Progmasoft <support@progmasoft.com> -->
<!-- SPDX-License-Identifier: CC-BY-4.0 -->

# Tazelish

Tazelish manages [Tazel](https://github.com/Progmasoft/tazel) installations and version selection, acts as the `tazel` executable proxy, and manages its own installation lifecycle.

## Design Overview

- **Multicall executable:** Published under two entry points (`tazelish` and `tazel`, with `.exe` on Windows) via hard link (falling back to symbolic link; never a copy). Invoked as `tazelish`, it accepts only management commands; invoked as `tazel`, it resolves the active version and forwards the exact argument vector, working directory, environment, streams, and exit status without making network requests.
- **Scopes:** User-level by default (`$HOME/.tazelish/`, `$HOME/.local/bin/`; `%USERPROFILE%\.tazelish\`, `%APPDATA%\Progmasoft\Tazelish\` on Windows) and optional machine-level (`/opt/Progmasoft/tazelish/`, `/usr/local/bin/`; `%ProgramData%\Progmasoft\Tazelish\`, `%ProgramFiles%\Progmasoft\Tazelish\`).
- **Version selection:** Resolves nearest `tazelish.txt` (current directory upward) then user `config.txt`. Supports exact SemVer 2.0.0 versions (`MAJOR.MINOR.PATCH`, `-alpha.N`, `-beta.N`, `-rc.N`) and selectors (`stable`, `rolling`, `lts`, `elts`, `alpha`, `beta`, `rc`).
- **Security & integrity:** Downloads from `https://storage.tazel.net/` are verified with Ed25519 signatures and SHA-256 digests before atomic installation; cached in a content-addressed `downloads/` store.
- **CLI contract:**
  - Lifecycle: `install`, `update`, `remove`, `list` (and `machine ...` for machine scope)
  - Remote & selection: `remote list`, `remote get <version>`, `use`, `default`, `validate`, `show`
  - Self-management: `self update`, `self remove`, `self purge`
  - Utility: `help [command] [--short|--long]`, `license [--output|-o text|md|markdown|rst]`, `explain EXXXX [--short|--long]`, `shell-completion bash|zsh|fish|powershell` (PowerShell 5.1+)
- **Output:** `--message-format rich-stdio|script-friendly-stdio|jsonl`, `--color`, `--progress`, `-q`/`--quiet`, `-V`/`--verbose`, and persistent `E0000`–`E9999` diagnostic codes.

## Planned Stack

- **Language & build:** C++17 (exception-free with `tl::expected`), Bazel
- **Host platforms (8):** Linux x64/ARM64 (glibc and musl), macOS x64/ARM64, Windows x64/ARM64
- **Key dependencies:** GnuTLS, libwebsockets, yyjson, libarchive, liblzma, fmt, indicators, tabulate, Neargye/semver, Progmasoft Catch3 (tests), ankerl::nanobench (benchmarks)
- **License:** MIT + Progmasoft Patent Grant
