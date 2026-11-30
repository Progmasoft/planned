<!-- SPDX-FileCopyrightText: 2026 Progmasoft <support@progmasoft.com> -->
<!-- SPDX-License-Identifier: CC-BY-4.0 -->

# Ariane.NET

.NET 8+ bindings for [Ariane](https://github.com/Progmasoft/ariane), bringing rich source-code diagnostic rendering to C# and .NET applications.

## Design Overview

- **Package:** Published on NuGet as `Progmasoft.Ariane.NET`.
- **Architecture:** Safe, idiomatic managed wrapper over Ariane's C ABI using P/Invoke, with proper lifetime management (`SafeHandle`) and span-friendly APIs.
- **Features:** Full support for Ariane's multi-span labels, notes, help messages, custom source caches, and ANSI/plain terminal rendering.

## Planned Stack

- **Language & runtime:** C# / .NET 8+
- **Native dependency:** `Progmasoft/ariane` C API
- **License:** MIT + Progmasoft Patent Grant
