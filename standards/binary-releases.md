---
title: Binary release targets and artifact names
description: Default binary build matrix, artifact names, release verification, shared XDG user-install location, installer distribution, and optional BSD and legacy Windows experiments.
visibility: public
tags: [standards, rust, docker, raspberry-pi, windows, macos, linux, qemu]
updated: 2026-12-13
status: published
authors: [neotales]
---

A download that names the wrong architecture or libc can fail before the program starts. Use the
same labels across release assets and download listings, and list only variants actually built
for that release tag. The matrix below is the default to plan against, not a claim about what
existing products ship.

## Default build matrix

For each OS a product ships on, aim for the architectures shown: Linux `amd64`, `amd32`, `arm32`,
and `arm64`; Windows `amd64`, `amd32`, and `arm64`; macOS `amd64` and `arm64`.
`amd64` means x86-64 (Intel or AMD), `amd32` means 32-bit x86 (i686 here), and `arm64` means AArch64.
The Linux `arm32` baseline is ARMv7 with the hard-float ABI.

Rust target names below are available for the [pinned Rust 1.100.0 toolchain](repo-layout.md).
The image platform column uses [Docker `--platform` syntax](https://docs.docker.com/build/building/multi-platform/)
and covers Linux images only; it does not require products to ship containers.

| OS      | Release label | Rust target (glibc on Linux)    | Rust target (musl on Linux)      | Docker platform |
| ------- | ------------- | ------------------------------- | -------------------------------- | --------------- |
| Linux   | `amd64`       | `x86_64-unknown-linux-gnu`      | `x86_64-unknown-linux-musl`      | `linux/amd64`   |
| Linux   | `amd32`       | `i686-unknown-linux-gnu`        | `i686-unknown-linux-musl`        | `linux/386`     |
| Linux   | `arm32`       | `armv7-unknown-linux-gnueabihf` | `armv7-unknown-linux-musleabihf` | `linux/arm/v7`  |
| Linux   | `arm64`       | `aarch64-unknown-linux-gnu`     | `aarch64-unknown-linux-musl`     | `linux/arm64`   |
| Windows | `amd64`       | `x86_64-pc-windows-msvc`        | —                                | —               |
| Windows | `amd32`       | `i686-pc-windows-msvc`          | —                                | —               |
| Windows | `arm64`       | `aarch64-pc-windows-msvc`       | —                                | —               |
| macOS   | `amd64`       | `x86_64-apple-darwin`           | —                                | —               |
| macOS   | `arm64`       | `aarch64-apple-darwin`          | —                                | —               |

**Linux ARM:** Keep `arm32` in the default for Raspberry Pi 2, 3, and 4 running a compatible
32-bit Linux userspace, and for Docker images targeting `linux/arm/v7`. Do not assume the board
model or kernel bitness identifies the installed userspace. Use `arm64` for a 64-bit ARM
userspace. This ARMv7 baseline does not cover ARMv6 boards such as the original Pi and Pi Zero.

**OCI metadata:** Use `os: linux` and the OCI `architecture` values `amd64`, `386`, `arm`, and
`arm64` respectively; set `variant: v7` for the ARMv7 image. `amd32` and `arm32` are release
labels, not OCI `architecture` values or Rust target names. The
[OCI Image Index spec (v1.1.1)](https://github.com/opencontainers/image-spec/blob/v1.1.1/image-index.md#platform-variants)
separates architecture, variant, and OS; libc is not encoded in these platform strings.

**Windows compatibility:** `amd32` means an x86 executable, not support for old Windows releases.
Document the minimum tested Windows version separately for each shipped architecture when it
differs. Test the packaged binary on a version before claiming support for it: the toolchain,
SDK, and dependencies all affect the OS floor. A successful experimental run on an older
version does not change the supported minimum.

## Install location and XDG directories

Every user-installed Neotales CLI binary installs into one shared user `bin` directory, honours `XDG_*` on Linux, macOS, and Windows, and ships as a checksummed release archive with both a shell and a PowerShell installer (see [Installers and verification](#installers-and-verification)).

### No per-app binary directories

> **WARNING:** Never install a CLI binary into a per-app directory such as `~/.<app>/bin` (no `~/.vaelrun/bin`, no `~/.vael/bin`).

All user-installed Neotales CLI binaries share one user `bin` directory so a user manages a single `PATH` entry, however many Neotales tools they install. A per-app `bin` forces one `PATH` entry per tool, breaks uninstall by deletion, and drifts from every other tool on the machine.

### Respect `XDG_*` on every platform, including Windows

Installers and runtimes honour `XDG_*` variables on Linux, macOS, and Windows alike. Windows is not an exception: a user who sets `XDG_BIN_HOME` on Windows gets it honoured exactly as on Unix.

#### Install directory precedence

The directory that receives a user-installed binary is chosen in this order, first match wins:

| Priority | Source                                                                  | Notes                                                                                                         |
| -------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| 1        | App-specific override (`<APP>_INSTALL_DIR`, e.g. `VAELRUN_INSTALL_DIR`) | Explicit per-install control for the one app; beats every default.                                            |
| 2        | `XDG_BIN_HOME`                                                          | Honoured on Linux, macOS, and Windows.                                                                        |
| 3        | Platform default                                                        | `~/.local/bin` on Linux and macOS; `%LOCALAPPDATA%\Programs\bin` (`~/AppData/Local/Programs/bin`) on Windows. |

#### XDG directory defaults

When an `XDG_*` variable is unset, fill it from the platform default below. **Never overwrite an already-set `XDG_*` variable**, and **never create directories eagerly when only populating env defaults** — setting a default is an environment computation, not a filesystem operation. A name whose inputs are absent (no home directory, no `UID`) is skipped rather than guessed.

| Variable          | Linux                                        | macOS                           | Windows                                           |
| ----------------- | -------------------------------------------- | ------------------------------- | ------------------------------------------------- |
| `XDG_BIN_HOME`    | `~/.local/bin`                               | `~/.local/bin`                  | `%LOCALAPPDATA%\Programs\bin`                     |
| `XDG_CONFIG_HOME` | `~/.config`                                  | `~/Library/Application Support` | `%APPDATA%` (fallback `~/AppData/Roaming`)        |
| `XDG_DATA_HOME`   | `~/.local/share`                             | `~/Library/Application Support` | `%LOCALAPPDATA%` (fallback `~/AppData/Local`)     |
| `XDG_STATE_HOME`  | `~/.local/state`                             | `~/Library/Application Support` | `%LOCALAPPDATA%` (fallback `~/AppData/Local`)     |
| `XDG_CACHE_HOME`  | `~/.cache`                                   | `~/Library/Caches`              | `%LOCALAPPDATA%` (fallback `~/AppData/Local`)     |
| `XDG_CONFIG_DIRS` | `/etc/xdg`                                   | `/Library/Application Support`  | `%PROGRAMDATA%` (fallback `C:\ProgramData`)       |
| `XDG_DATA_DIRS`   | `/usr/local/share:/usr/share`                | `/Library/Application Support`  | `%PROGRAMDATA%` (fallback `C:\ProgramData`)       |
| `XDG_RUNTIME_DIR` | `/run/user/<uid>` (only when `UID` is known) | `$TMPDIR` (fallback `/tmp`)     | `$TEMP`, then `$TMP`, then `~/AppData/Local\Temp` |

`XDG_BIN_HOME` is the one name here that is not part of the base XDG directory specification — it is the shared user `bin` directory this standard exists to define. The rest follow the XDG base directory defaults on Linux and the platform-native equivalents on macOS and Windows.

## Package and verify

1. Build from the [release tag](git.md#releases). Set the matrix explicitly for each shipped
   binary or image. If an expected lane cannot be built or tested, record the omission and reason;
   do not list it or let the lane appear to pass.
2. Use `<binary>-<version>-<os>-<arch>[-<libc>].<extension>` for downloadable artifacts. Use
   `linux`, `windows`, and `macos` as the OS labels. On Linux include `glibc` or `musl` even when
   only one flavor ships; for example, `tool-1.2.0-linux-arm32-glibc.tar.gz`.
3. Choose one or both Linux libc flavors for each architecture according to the dependency stack
   and available test coverage. Do not require a full architecture-by-libc matrix. Test glibc
   builds against the oldest userspace they claim to support; do not infer static linking from
   the `musl` label. For containers, match the binary's ABI and runtime dependencies to the
   selected base image and inspect the published platform descriptors.
4. Smoke-test the packaged artifact on a matching target or representative emulation (for
   example, run `--version` and one basic operation). Build success alone does not prove runtime
   compatibility. Publish only the verified artifacts; generate download listings from that set.

## Installers and verification

Ship both installers with every CLI release:

- `install.sh` — `#!/usr/bin/env bash`, supporting Linux, macOS, and Git Bash on Windows.
- `install.ps1` — `#!/usr/bin/env pwsh` plus `#Requires -Version 5.1`, supporting Windows PowerShell 5.1 and PowerShell 7 on Linux and macOS.

Ship each release archive (`.tar.gz` on Unix and `.zip` on Windows, for each target in the shipped matrix) accompanied by `SHA256SUMS.txt`.

### Security

- Download over **HTTPS only**. No plaintext fallback, no redirect to plaintext.
- Verify the archive's SHA-256 against `SHA256SUMS.txt` **before extraction**. A checksum failure aborts the install; nothing is extracted, installed, or unblocked.
- **Reject archive path traversal**: list archive entries before extracting and refuse any entry that escapes the destination directory (absolute paths, `..` components).
- On Windows, call `Unblock-File` **only after the checksum passes** — never on an unverified download.

### Controls

Both installers expose the same controls, spelled for their shell:

| Control           | `install.sh`                           | `install.ps1`                          | Meaning                                                                                                                                                                                            |
| ----------------- | -------------------------------------- | -------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Latest version    | `latest.txt`                           | `latest.txt`                           | Newest release to install when no version is pinned.                                                                                                                                               |
| Version pin       | `<APP>_VERSION`                        | `<APP>_VERSION`                        | Release to install, with or without the leading `v`. Beats `latest.txt`.                                                                                                                           |
| Install directory | `<APP>_INSTALL_DIR`                    | `<APP>_INSTALL_DIR`                    | Directory that receives the binary. Beats `XDG_BIN_HOME` and the platform default.                                                                                                                 |
| Shared user `bin` | `XDG_BIN_HOME`                         | `XDG_BIN_HOME`                         | Honoured on Linux, macOS, and Windows when `<APP>_INSTALL_DIR` is unset. Beats the platform default.                                                                                               |
| CPU selection     | `ARCH` > `<APP>_ARCH` > host detection | `ARCH` > `<APP>_ARCH` > host detection | `ARCH` wins over the app-specific variable, which wins over machine detection; the value is normalised (e.g. `amd64`/`x64` to `x86_64`, `arm64` to `aarch64`) before the release triple is chosen. |
| Print only        | `--check`                              | `-Check`                               | Print the archive this machine would install and exit. No download, no install.                                                                                                                    |
| Offline checks    | `--self-test`                          | `-SelfTest`                            | Run the local checksum and archive-entry checks. No network.                                                                                                                                       |

## Black-box compatibility experiments

A binary can start successfully and still fail on the first real operation. Test the exact
packaged release or prerelease artifact as a user would, regardless of implementation language.
Use the same artifact on a supported baseline and the candidate OS or userspace; do not rebuild
for the candidate. Start from a clean environment with only the documented prerequisites.

1. Install or unpack the artifact, then launch it through its normal entry point.
2. Check one representative operation with a known input and expected result: run a CLI command
   against a fixture, open and save a sample file in a GUI, or start a service and make a local
   request. Verify the result, not just that the process started.
3. Record both runs in the project's prerelease notes: date, tag, artifact filename and SHA-256,
   OS version/build, architecture and ABI where relevant, and native or emulated setup. Include
   prerequisites, the commands or steps, expected and observed results, exit status where
   available, and exact errors. Mark each check as passed, failed, or not run with a reason.
   A pass applies only to that artifact, environment, and operation.

### Optional legacy Windows guest

For curiosity (Windows XP included, just for fun), manually try the matching Windows artifact
in an isolated KVM/QEMU guest: use KVM acceleration where available or QEMU system emulation.
Use legitimately licensed installation media and a disposable snapshot. Disable guest
networking, shared folders, and clipboard sharing; transfer only the artifact and non-sensitive
fixtures via read-only media. Run the same black-box checks and record the Windows edition,
service pack/build, guest architecture, and QEMU version/acceleration with the results.

This is not a CI lane, release gate, or support commitment. A failure or an unavailable guest
does not block release, and no outcome warrants downgrading the compiler, SDK, or dependencies
for the experiment. Do not add the legacy OS to the supported matrix on the strength of a pass.
No legacy Windows guest was run while writing this standard; no compatibility result is claimed.

## Optional BSD prerelease smoke tests

FreeBSD and NetBSD are not in the normal release matrix. If a product opts in, manually dispatch
a separate prerelease check on a Linux host. Boot a versioned FreeBSD or NetBSD guest with QEMU
system emulation, build the prerelease tag for that guest or copy in a matching BSD build, and run
the packaged binary in the guest. Record the tag, guest release and architecture, and result.
This is not a normal release gate, a promise of BSD artifacts or support, or a claim that a job
already exists.
