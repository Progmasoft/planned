<!-- SPDX-FileCopyrightText: 2026 Progmasoft <support@progmasoft.com> -->
<!-- SPDX-License-Identifier: CC-BY-4.0 -->

# TalaFoundation

An Apple-API-compatible Objective-C runtime and core framework stack for TalaOS.

## Design Overview

- **Scope:**
  - `libobjc` (Objective-C runtime) and `libdispatch` (Grand Central Dispatch)
  - `CoreFoundation` and `Foundation` (objects, collections, strings, formatting, filesystem, networking, serialization, threading, runloop, bundles, regex, plist, IPC, etc.)
  - `CoreGraphics`, `QuartzCore`, and `AppKit`
- **Build system:** Built with **TalaFoundation Make**, a Bazel-based build system living inside the `talafoundation` repository.
- **Sequencing:** Starts only after the [OpenTala](https://github.com/Progmasoft/opentala) kernel is complete.

## Planned Stack

- **Language & build:** Objective-C, TalaFoundation Make (Bazel-based)
- **Compatibility:** Full Apple API compatibility
- **License:** MIT + Progmasoft Patent Grant
