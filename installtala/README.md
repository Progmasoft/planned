<!-- SPDX-FileCopyrightText: 2026 Progmasoft <support@progmasoft.com> -->
<!-- SPDX-License-Identifier: CC-BY-4.0 -->

# InstallTala

The interactive terminal installer shipped on the TalaOS live ISO.

## Design Overview

- **TUI workflow:** Guides disk partitioning (enforcing TalaFS's SSD/NVMe/flash-only requirement), optional [OTDE](../otde/README.md) encryption setup, hostname/user/locale configuration, [OpenTalaLoader](../opentalaloader/README.md) installation, and base package installation via [TalaPM](https://github.com/Progmasoft/talapm).
- **Non-interactive / scripted installs:** Designed to share a clean, exception-free core between the TUI and automated installations.

## Planned Stack

- **Language & UI:** C++17, FTXUI
- **Build & tests:** Bazel, Progmasoft Catch3
- **License:** MIT + Progmasoft Patent Grant
