<!-- SPDX-FileCopyrightText: 2026 Progmasoft <support@progmasoft.com> -->
<!-- SPDX-License-Identifier: CC-BY-4.0 -->

# TalaInit

The init and service supervision system of TalaOS, modeled after a modernized `runit`.

## Design Overview

- **Minimal PID 1:** Simple, predictable boot stages, clean process reaping, and deterministic shutdown/reboot handling.
- **Service supervision:** Declarative service directories, automatic restart policies, readiness signaling, and clean log piping without monolithic daemon sprawl.
- **POSIX integration:** Built around TalaOS's POSIX.1-2024 userspace and TalaFS directory conventions.

## Planned Stack

- **Language & build:** GNU99 (Progmasoft Core C guidelines), BSD Make
- **License:** MIT + Progmasoft Patent Grant
