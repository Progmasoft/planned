<!-- SPDX-FileCopyrightText: 2026 Progmasoft <support@progmasoft.com> -->
<!-- SPDX-License-Identifier: CC-BY-4.0 -->

# TalaWS (Tala Window Server)

The native display server, protocol, and client libraries for TalaOS.

## Design Overview

- **Components (core packages installed by default on TalaOS):**
  - **TalaWSP (`talawsp`):** Window server protocol over Unix domain sockets, defined in XML with generated bindings, supporting both server-side and client-side rendering, SHM/DRI buffers, a separate compositor, and an external window manager.
  - **TalaWSI (`talawsi`):** Reference window server implementation.
  - **TalaWKB (`talawkb`):** Keyboard layout and input extension.
  - **TalaWSL (`talawsl`):** C client library for applications and toolkits.
- **Future Rust bindings:** Once TalaWS is complete, `talawsl-sys` and `talawsl-rs` crates will follow.

## Planned Stack

- **Language & build:** GNU99 (Progmasoft Core C guidelines), BSD Make
- **License:** MIT + Progmasoft Patent Grant
