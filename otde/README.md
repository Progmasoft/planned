<!-- SPDX-FileCopyrightText: 2026 Progmasoft <support@progmasoft.com> -->
<!-- SPDX-License-Identifier: CC-BY-4.0 -->

# OTDE (OpenTala Disk Encryption)

Block-level disk encryption for TalaOS, implemented as an independent layer below any file system (including [TalaFS](../talafs/README.md)).

## Design Overview

- **Block cipher:** AES-256-XTS over 4096-byte sectors using a random 512-bit XTS volume key.
- **Key slots & KDF:** Up to 8 key slots wrapping the volume key with **XChaCha20-Poly1305** authenticated encryption, derived from user passphrases via **Argon2id** (calibrated >= 2 s, minimum `m=1 GiB, t=4, p=4`, reduced to `256 MiB` on hosts under 4 GiB RAM).
- **Installation default:** Off by default during installation; opt-in via [InstallTala](../installtala/README.md).

## Planned Stack

- **Language & build:** GNU99 (Progmasoft Core C guidelines), BSD Make
- **License:** MIT + Progmasoft Patent Grant
