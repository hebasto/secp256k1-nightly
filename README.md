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

The `VERIFY` checks are omitted: the GCC builds use the source tree's `Coverage` build type, and the Clang builds undefine `VERIFY`. The Clang builds also patch the `ASSERT_INT_CONST_AND_DO` macro, whose `switch` has branches that are never taken. CDash shows line coverage; function, branch and [condition](https://gcc.gnu.org/onlinedocs/gcc/Invoking-Gcov.html) coverage are in the [`gcovr`](https://gcovr.com/) 8.9 HTML report attached to each workflow run as the `coverage-<wide multiplication>-<UTC timestamp>` artifact. No single build compiles all of the library code, so each configuration reports separately, and the `coverage-merged-<UTC timestamp>` artifact holds a `gcovr` report merged across all of them. The latest merged report from a nightly or manually started run is published at <https://hebasto.github.io/secp256k1-nightly/>. The same configurations are also built with Clang, whose [source-based coverage](https://clang.llvm.org/docs/SourceBasedCodeCoverage.html) is not reported to CDash. It is merged with [`lcov`](https://github.com/linux-test-project/lcov) 2.6 into the `clang-coverage-merged-<UTC timestamp>` artifact and published at <https://hebasto.github.io/secp256k1-nightly/clang/>. Its "show details" view breaks the figures of each file down by test program. The summary page of each workflow run shows the totals of every GCC configuration, the per-file figures of the merged GCC report and the totals of the merged Clang report.

| Operating System | Toolchain | Status | Notes |
|------------------|-----------|--------|-------|
| [Debian](https://www.debian.org/) stable | GCC (default), Clang (default) | [![Coverage](https://github.com/hebasto/secp256k1-nightly/actions/workflows/coverage.yml/badge.svg?event=workflow_run)](https://github.com/hebasto/secp256k1-nightly/actions/workflows/coverage.yml?query=event%3Aworkflow_run) | Wide multiplication: `int128` with x86_64 assembly, `int128_struct` and `int64` without assembly <br> Library code only: tests and `contrib` snippets are excluded <br> Benchmarks and examples are not built |

To see how an upstream pull request changes the GCC coverage, run the [PR Coverage](https://github.com/hebasto/secp256k1-nightly/actions/workflows/pr-coverage.yml) workflow manually with its number. It compares the head of the pull request with the commit where it branched off `master`. Its summary page lists new code that is not covered and unchanged code that has lost its coverage, and the `pr-coverage-<number>` artifact holds the HTML report. It builds both commits in the three configurations above, with all modules enabled. The tests use random data, so [a few lines](https://github.com/hebasto/secp256k1-nightly/issues/41) may be reported as having lost their coverage by chance. It reports nothing to CDash and does not change the published reports.

## Memory Safety

A port of [bitcoin-core/secp256k1#2014](https://github.com/bitcoin-core/secp256k1/pull/2014).

| Operating System | Toolchain | Status | Notes |
|------------------|-----------|--------|-------|
| [Debian](https://www.debian.org/) stable | [Fil-C](https://fil-c.org/) [0.687](https://github.com/pizlonator/fil-c/releases/tag/v0.687) | [![Fil-C](https://github.com/hebasto/secp256k1-nightly/actions/workflows/filc.yml/badge.svg?event=workflow_run)](https://github.com/hebasto/secp256k1-nightly/actions/workflows/filc.yml?query=event%3Aworkflow_run) | Wide multiplication: `int64` and `int128`, both without assembly <br> Tests run with 2 iterations <br> Constant-time tests - N/A |
