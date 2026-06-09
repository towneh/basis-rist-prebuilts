# basis-rist-prebuilts

Builds **librist** + **Mbed TLS** as static libraries for the platforms the
[Basis Media Player](https://github.com/BasisVR/Basis)'s optional RIST live-ingest
transport links against. This repo exists purely to produce reproducible prebuilt
statics from pinned upstream sources — it ships no application code of its own.

## Why a separate repo

The RIST transport in `com.basis.mediaplayer` links librist + mbedTLS statically
when built with `-DBASIS_WITH_RIST=ON`. Those are the player's first third-party
native dependencies. Building them from pinned sources in a dedicated repo keeps
that build tooling out of the Basis tree, gives the binaries a transparent,
auditable provenance (important for a crypto library), and produces durable,
versioned release artifacts.

## Building

The build is a manual GitHub Actions workflow (**Actions → Build librist + mbedTLS
statics → Run workflow**):

- `librist_ref` / `mbedtls_ref` — the upstream tags to build. Pin `librist_ref` to
  the version the player's `protocol/basis_rist.c` is written against.
- `release_tag` — leave empty for an artifacts-only dry run; set it to publish a
  GitHub Release with per-platform zips attached.

Targets: **Windows x64** (MSVC, `/MT`) and **Android arm64-v8a** (NDK,
`android-29`+). Add a job when another backend gains a real decode path.

> The librist↔mbedTLS Meson wiring and the exact output library names/paths depend
> on the pinned versions and are marked `TODO(verify)` in the workflow — expect to
> iterate them on the first run.

## Consuming from Basis

Download a release (or the workflow artifacts) and unzip the per-platform contents
into the player's `Native~/third_party/`:

```
Native~/third_party/
  include/librist/*.h
  win-x64/        rist.lib     (librist; mbedTLS bundled inside)
  android-arm64/  librist.a    (librist; mbedTLS bundled inside)
```

then build `basis_media_native` with `-DBASIS_WITH_RIST=ON`. See that folder's
`README.md` in the Basis repo for the layout contract.

librist vendors its own mbedTLS and links it into the archive, so a single library
per platform is all that ships — the consumer links only `rist`.

## Licensing

The build tooling in this repo is MIT (see `LICENSE`). The libraries it builds are
redistributed under their own upstream licenses, bundled into each release and
recorded in `NOTICES.md`:

- **librist** — BSD-2-Clause
- **Mbed TLS** — Apache-2.0
