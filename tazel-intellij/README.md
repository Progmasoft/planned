<!-- SPDX-FileCopyrightText: 2026 Progmasoft <support@progmasoft.com> -->
<!-- SPDX-License-Identifier: CC-BY-4.0 -->

# Tazel on IntelliJ-based IDEs

IDE integration for [Tazel](https://github.com/Progmasoft/tazel) across IntelliJ Platform IDEs (`com.progmasoft.tazel.integration`).

## Design Overview

- **Project & target integration:** Imports Tazel workspaces (`MODULE.csx` and `BUILD.csx`), syncs target graphs and build configurations via Tazel's structured `--message-format` output and daemon protocol, and provides run/test/debug configurations for targets.
- **C# script language support:** Provides completions, diagnostics, and navigation for `MODULE.csx` and `BUILD.csx` through a dedicated C# language server (`progmasoft-csls`, based on `roslyn-language-server`).
- **Sequencing:** Starts after Tazel's daemon and structured message-format surfaces stabilize.

## Planned Stack

- **Plugin ID:** `com.progmasoft.tazel.integration`
- **Languages:** Kotlin (IntelliJ Platform plugin) and C# (`progmasoft-csls`)
- **License:** MIT + Progmasoft Patent Grant
