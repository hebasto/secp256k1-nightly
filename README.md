# Nightly libsecp256k1 Tests

This repository performs nightly tests of [libsecp256k1](https://github.com/bitcoin-core/secp256k1) across various operating systems and compilers.

The results are reported to [CDash](https://cdash.fish.foo/index.php?project=secp256k1).

## Modern BSD Derivatives

| Operating System | Releases | Status | Notes |
|------------------|:--------:|--------|-------|
| [OpenBSD](https://www.openbsd.org/) | 7.9, 8.0 | [![OpenBSD](https://github.com/hebasto/secp256k1-nightly/actions/workflows/openbsd.yml/badge.svg?event=workflow_run)](https://github.com/hebasto/secp256k1-nightly/actions/workflows/openbsd.yml?query=event%3Aworkflow_run) | Static and shared libraries <br> Constant-time tests - N/A |

## 32-bit ARM, cross-build

Built with a [CMake nightly build](https://cmake.org/files/dev/) and the [`arm-linux-gnueabihf.toolchain.cmake`](https://github.com/bitcoin-core/secp256k1/blob/master/cmake/arm-linux-gnueabihf.toolchain.cmake) toolchain file from the source tree.

| Host OS | Toolchain | Status | Notes |
|---------|-----------|--------|-------|
| Ubuntu 26.04, x86_64 | GCC, [`gcc-arm-linux-gnueabihf`](https://packages.ubuntu.com/gcc-arm-linux-gnueabihf) | [![ARM32](https://github.com/hebasto/secp256k1-nightly/actions/workflows/arm32.yml/badge.svg?event=workflow_run)](https://github.com/hebasto/secp256k1-nightly/actions/workflows/arm32.yml?query=event%3Aworkflow_run) | With and without ARM assembly <br> Tests run under [QEMU](https://www.qemu.org/) user-mode emulation |

## [musl](https://musl.libc.org/)-Based Systems

| Operating System | Status | Notes |
|------------------|--------|-------|
| [Alpine Linux](https://alpinelinux.org) | [![Alpine](https://github.com/hebasto/secp256k1-nightly/actions/workflows/alpine.yml/badge.svg?event=workflow_run)](https://github.com/hebasto/secp256k1-nightly/actions/workflows/alpine.yml?query=event%3Aworkflow_run) | Constant-time tests under [Valgrind](https://valgrind.org/) |

## Minimum Recommended Toolchain

A port of [bitcoin-core/secp256k1#1874](https://github.com/bitcoin-core/secp256k1/pull/1874).

| Operating System | Toolchain | Status | Notes |
|------------------|-----------|--------|-------|
| [Debian](https://www.debian.org/) oldoldstable | GCC (default), [CMake 3.22.6](https://github.com/Kitware/CMake/releases/tag/v3.22.6) | [![Debian oldoldstable](https://github.com/hebasto/secp256k1-nightly/actions/workflows/debian-oldoldstable.yml/badge.svg?event=workflow_run)](https://github.com/hebasto/secp256k1-nightly/actions/workflows/debian-oldoldstable.yml?query=event%3Aworkflow_run) | Minimum required CMake version |

## Test Coverage

Built with the source tree's `Coverage` build type, which omits the `VERIFY` checks. The `-fkeep-inline-functions` compiler flag keeps unused `inline` functions in the report, as uncovered, instead of leaving them out. CDash shows line coverage; function and branch coverage are in the [`gcovr`](https://gcovr.com/) HTML report attached to each workflow run as the `coverage-<wide multiplication>-<UTC timestamp>` artifact. No single build compiles all of the library code, so each configuration reports separately, and the `coverage-merged-<UTC timestamp>` artifact holds a `gcovr` report merged across all of them. The latest merged report from a nightly or manually started run is published at <https://hebasto.github.io/secp256k1-nightly/>. The summary page of each workflow run shows the totals of every configuration and the per-file figures of the merged report.

| Operating System | Toolchain | Status | Notes |
|------------------|-----------|--------|-------|
| [Debian](https://www.debian.org/) stable | GCC (default) | [![Coverage](https://github.com/hebasto/secp256k1-nightly/actions/workflows/coverage.yml/badge.svg?event=workflow_run)](https://github.com/hebasto/secp256k1-nightly/actions/workflows/coverage.yml?query=event%3Aworkflow_run) | Wide multiplication: `int128` with x86_64 assembly, `int128_struct` and `int64` without assembly <br> Library code only: tests, benchmarks, examples and `contrib` snippets are excluded |

## Memory Safety

A port of [bitcoin-core/secp256k1#2014](https://github.com/bitcoin-core/secp256k1/pull/2014).

| Operating System | Toolchain | Status | Notes |
|------------------|-----------|--------|-------|
| [Debian](https://www.debian.org/) stable | [Fil-C](https://fil-c.org/) [0.687](https://github.com/pizlonator/fil-c/releases/tag/v0.687) | [![Fil-C](https://github.com/hebasto/secp256k1-nightly/actions/workflows/filc.yml/badge.svg?event=workflow_run)](https://github.com/hebasto/secp256k1-nightly/actions/workflows/filc.yml?query=event%3Aworkflow_run) | Wide multiplication: `int64` and `int128`, both without assembly <br> Tests run with 2 iterations <br> Constant-time tests - N/A |
