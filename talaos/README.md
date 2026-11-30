<!-- SPDX-FileCopyrightText: 2026 Progmasoft <support@progmasoft.com> -->
<!-- SPDX-License-Identifier: CC-BY-4.0 -->

# TalaOS

TalaOS is an independent operating system built around the [OpenTala](https://github.com/Progmasoft/opentala) hybrid kernel, [OpenCRT](https://github.com/Progmasoft/opencrt), [TalaPM](https://github.com/Progmasoft/talapm), [Tala CCTools](https://github.com/Progmasoft/tala-cctools), and [Tala Utils](https://github.com/Progmasoft/tala-utils).

## Design Overview

- **Standards & ABI:** POSIX.1-2024 (Issue 8) compliance, Mach-O binaries, Darwin system call ABI and binary compatibility, and Darwin-style lettered shared library versioning (`libExample.A.dylib`).
- **Release model:**
  - Numbered, codenamed releases every 6 months (`1 Maidstone` through `50 Wrexham`), with stages `Alpha` → `Beta` → stable.
  - Every 4th release is **LTS** (3 years of support); non-LTS releases receive 1 year of support.
  - **TalaOS Rawhide:** Rolling monthly ISO images without stability guarantees.
  - Every TalaOS component keeps its own independent SemVer version; TalaOS releases pin the set of component versions they ship.
- **Distribution:** Signed ISO images (`x86_64`, `arm64`) with `.sha256sums` and CycloneDX `.cdx.json` SBOMs, plus TalaPM package repositories.
- **Integrations:** Integrates optional ecosystem components such as [TalaDarwin](../taladarwin/README.md) and [TalaWS](../tala-ws/README.md).

## Planned Scope

- Release manifests, live ISO build pipelines, image signing, and CycloneDX SBOM generation.
- **License:** MIT + Progmasoft Patent Grant
