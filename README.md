<!--
SPDX-FileCopyrightText: 2026 The RIVER Authors
SPDX-License-Identifier: GPL-2.0-only
-->

# linux-runink

Kernel configuration and patches for the `linux-runink` and `zfs-linux-runink` community packages
in the Arch User Repository (AUR).

These are **community packages**. They are not official Arch Linux packages, and Arch Linux does
not endorse them. Only Arch staff maintain Arch's kernels.

## What is here

| File | What it is |
|---|---|
| `config.base` | The x86_64 kernel configuration the package starts from |
| `config.delta` | The changes made on top of `config.base` |
| `config.require` | Options the finished configuration must have; the build fails if one is missing |
| `config.base.aarch64`, `config.require.aarch64` | The same, for aarch64 |
| `tools-types-u128.patch` | A small patch to the kernel tools sources |
| `LICENSE` | GPL-2.0-only, the licence of the kernel and of these files |

The package builds the upstream Linux kernel from kernel.org, applies the zen patch set, and then
these files. Nothing in this repository is a kernel source tree.

## How the AUR package uses it

The AUR `PKGBUILD` downloads `config.base`, `config.delta` and `config.require` from the tag named
after the package version and release, for example `v<pkgver>-<pkgrel>`, and pins each by sha256.
A file served for a tag is the committed file byte for byte, so the pins hold. Do not move or
rewrite a tag after a package has been published from it.

## Building

Use the AUR packages (`linux-runink`, `linux-runink-headers`, `zfs-linux-runink`) with `makepkg`.
The AUR's `PKGBUILD` verifies the kernel tarball and the zen patch against the signing keys listed
in it.

## Licence

GPL-2.0-only. See `LICENSE`.
