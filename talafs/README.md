<!-- SPDX-FileCopyrightText: 2026 Progmasoft <support@progmasoft.com> -->
<!-- SPDX-License-Identifier: CC-BY-4.0 -->

# TalaFS

The native full-journaling file system of TalaOS, designed specifically for modern solid-state storage.

## Design Overview

- **Storage target:** SSD, NVMe, eMMC, and flash media only; rotating HDDs are explicitly unsupported (no seek-aware layout; `newfs` and `installtala` reject rotational devices, with TRIM/discard for freed extents).
- **Layout & allocation:** Extent-based allocation with allocation groups, in-place updates backed by a full journal (avoiding log-on-log write amplification on SSD FTLs), and online grow/shrink support.
- **Integrity:**
  - **BLAKE3-256** checksums for data blocks, metadata, and block pointers forming a tree up to the superblock.
  - **BLAKE3-256 Merkle trees** for files >= 1 MiB over 4 KiB blocks (serving as content-based file identity).
  - **CRC32C** for fast corruption detection on superblock copies and journal records prior to BLAKE3 verification.
- **Encryption:** Integrates cleanly with [OTDE](../otde/README.md) beneath the file system layer.

## Planned Stack

- **Language & build:** GNU99 (Progmasoft Core C guidelines), BSD Make
- **License:** MIT + Progmasoft Patent Grant
