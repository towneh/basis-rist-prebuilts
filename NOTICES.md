# Third-party notices

This repository's build tooling is MIT-licensed (`LICENSE`). The static libraries
it produces are built from the following upstream projects and redistributed under
their own licenses. Each release bundles the upstream license texts alongside the
binaries (under `licenses/`).

## librist

- Reliable Internet Stream Transport.
- License: **BSD-2-Clause**.
- Source: <https://code.videolan.org/rist/librist>

## Mbed TLS

- AES / TLS primitives used by librist for PSK-AES content encryption.
- License: **Apache-2.0**.
- Source: <https://github.com/Mbed-TLS/mbedtls>

Both are permissive and MIT-compatible; both require attribution, satisfied by
shipping these notices and the bundled upstream license texts with any
redistribution of the built binaries.
