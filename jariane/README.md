<!-- SPDX-FileCopyrightText: 2026 Progmasoft <support@progmasoft.com> -->
<!-- SPDX-License-Identifier: CC-BY-4.0 -->

# JAriane

Java 21+ and JVM language bindings for [Ariane](https://github.com/Progmasoft/ariane), exposing Ariane's source-code diagnostic renderer through JNI.

## Design Overview

- **Architecture:** Clean, strongly typed Java API backed by JNI calls into Ariane's C ABI, with deterministic resource cleanup (`AutoCloseable`).
- **Features:** Supports multi-file reports, primary and secondary span labels, color/no-color rendering, and custom source loaders.

## Planned Stack

- **Language & runtime:** Java 21+ (Temurin), JNI
- **Native dependency:** `Progmasoft/ariane` C API
- **License:** MIT + Progmasoft Patent Grant
