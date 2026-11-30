<!-- SPDX-FileCopyrightText: 2026 Progmasoft <support@progmasoft.com> -->
<!-- SPDX-License-Identifier: CC-BY-4.0 -->

# TalaDarwin

The optional Darwin compatibility layer that bridges Darwin-specific frameworks, services, and GPU APIs onto TalaOS and other distributions.

## Design Overview

- **Metal translation:** Implements Metal (`frameworks/Metal/` and `tools/metal-shader-translator/`), translating Metal calls to **Vulkan 1.3** by default and falling back to **OpenGL 4.2** when the GPU does not support Vulkan.
- **Darwin services & compatibility:** Implements `Security`, `XPC`, and `Launch Services`, and translates Darwin-specific instructions and sysroots appropriately.
- **Architecture & integration boundary:**
  - **Not embedded in OpenTala:** Distributions may integrate TalaDarwin optionally; **TalaOS integrates it**.
  - Runs **mostly in user-space**, using **kernel-space** components only where required.
- **Sequencing:** Starts only after the [OpenTala](https://github.com/Progmasoft/opentala) kernel is complete.

## Planned Stack

- **Language & build:** Objective-C, TalaFoundation Make (Bazel-based)
- **Compatibility:** Full Apple API compatibility
- **License:** MIT + Progmasoft Patent Grant
