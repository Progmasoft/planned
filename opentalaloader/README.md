<!-- SPDX-FileCopyrightText: 2026 Progmasoft <support@progmasoft.com> -->
<!-- SPDX-License-Identifier: CC-BY-4.0 -->

# OpenTalaLoader

The UEFI-only bootloader for the [OpenTala](https://github.com/Progmasoft/opentala) kernel.

## Design Overview

- **UEFI-only:** Targets modern UEFI firmware on `amd64` and `arm64`; no legacy BIOS support.
- **Kernel loading:** Loads OpenTala Mach-O kernel images, passes boot arguments, memory maps, framebuffer info, and device tree / ACPI tables cleanly to the kernel.
- **Secure Boot:** Optional Secure Boot verification with Progmasoft-managed keys while allowing user-signed kernel modules.

## Planned Stack

- **Language & build:** GNU99 (Progmasoft Core C guidelines), BSD Make
- **Architectures:** `amd64`, `arm64`
- **License:** MIT + Progmasoft Patent Grant
