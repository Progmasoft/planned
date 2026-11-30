<!-- SPDX-FileCopyrightText: 2026 Progmasoft <support@progmasoft.com> -->
<!-- SPDX-License-Identifier: MIT -->

# Planned Progmasoft Projects

This repository tracks planned Progmasoft projects that do not have a code repository yet. Each project gets its own
dedicated repository only when implementation begins. Open any project's link below for its detailed specification
summary.

## Tazel Ecosystem

| Project | Summary | Planned Stack | License |
| --- | --- | --- | --- |
| [**Tazelish**](tazelish/README.md) | Installation manager, version selector, and executable proxy for [Tazel](https://github.com/Progmasoft/tazel). | C++17, Bazel | MIT + Patent Grant |
| [**Tazel on IntelliJ-based IDEs**](tazel-intellij/README.md) | IntelliJ Platform plugin (`com.progmasoft.tazel.integration`) and C# language server integration for `MODULE.csx` / `BUILD.csx`. | Kotlin / C# | MIT + Patent Grant |
| [**tazel.net**](tazel-net/README.md) | Documentation site and portal web frontend for Tazel. | Nuxt, ASP.NET Core 10 | MIT + Patent Grant |

## Ariane Bindings

Bindings for [Ariane](https://github.com/Progmasoft/ariane) (diagnostic rendering C API):

| Project | Summary | Planned Stack | License |
| --- | --- | --- | --- |
| [**Ariane.NET**](ariane-net/README.md) | Ariane diagnostics for .NET 8+ (`Progmasoft.Ariane.NET` on NuGet). | C# / .NET 8+ | MIT + Patent Grant |
| [**JAriane**](jariane/README.md) | Ariane diagnostics for Java 21+ and JVM languages via JNI. | Java 21+, JNI | MIT + Patent Grant |

## TalaOS Ecosystem

Components planned alongside [OpenTala](https://github.com/Progmasoft/opentala), [OpenCRT](https://github.com/Progmasoft/opencrt), [OpenKBuild](https://github.com/Progmasoft/openkbuild), [TalaPM](https://github.com/Progmasoft/talapm), [Tala CCTools](https://github.com/Progmasoft/tala-cctools), and [Tala Utils](https://github.com/Progmasoft/tala-utils):

| Project | Summary | Planned Stack | License |
| --- | --- | --- | --- |
| [**TalaOS**](talaos/README.md) | Independent operating system releases and live ISO images built from OpenTala and the Tala components. | Release engineering | MIT + Patent Grant |
| [**OpenTalaLoader**](opentalaloader/README.md) | UEFI-only bootloader for OpenTala. | GNU99, BSD Make | MIT + Patent Grant |
| [**TalaFS**](talafs/README.md) | Extent-based, full-journaling file system for SSD/flash storage on TalaOS. | GNU99, BSD Make | MIT + Patent Grant |
| [**OTDE**](otde/README.md) | OpenTala Disk Encryption — block-level disk encryption layer independent of TalaFS. | GNU99, BSD Make | MIT + Patent Grant |
| [**TalaInit**](talainit/README.md) | Modern runit-style init system for TalaOS. | GNU99, BSD Make | MIT + Patent Grant |
| [**InstallTala**](installtala/README.md) | Terminal installer on the TalaOS live ISO. | C++17, FTXUI, Bazel | MIT + Patent Grant |
| [**TalaWS**](tala-ws/README.md) | Tala Window Server (`TalaWSP`, `TalaWSI`, `TalaWKB`, `TalaWSL`). | GNU99, BSD Make | MIT + Patent Grant |
| [**TalaFoundation**](talafoundation/README.md) | Apple-API-compatible Objective-C runtime and core frameworks (`libobjc`, `libdispatch`, `CoreFoundation`, `Foundation`, `CoreGraphics`, `QuartzCore`, `AppKit`); starts after OpenTala is complete. | Objective-C, TalaFoundation Make | MIT + Patent Grant |
| [**TalaDarwin**](taladarwin/README.md) | Optional Darwin compatibility layer translating Metal to Vulkan (OpenGL 4.2 fallback), Darwin-specific instructions/sysroots, Security, XPC, and Launch Services; mostly user-space with kernel-space parts where needed; starts after OpenTala is complete. | Objective-C, TalaFoundation Make | MIT + Patent Grant |
| [**tala.run**](tala-run/README.md) | Website for TalaOS and the Tala family components. | Angular SSR, ASP.NET Core 10 | MIT + Patent Grant |

## License

MIT ([LICENSE.txt](LICENSE.txt)), with the Progmasoft Patent Grant ([PATENTS.md](PATENTS.md)).
