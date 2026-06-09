# basis-rist-prebuilts

Builds **librist** as a static library for the platforms the
[Basis Media Player](https://github.com/BasisVR/Basis)'s optional RIST live-ingest
transport links against. That's the whole job — it turns a pinned upstream source into
reproducible prebuilt statics, and ships no code of its own.

## Why it's a separate repo

When you build the player with `-DBASIS_WITH_RIST=ON`, the RIST transport links librist
statically — the player's first third-party native dependency. Building it from a pinned
source in its own repo keeps that tooling out of the Basis tree, gives the binary a clear,
auditable provenance (which matters for anything carrying crypto), and hands you durable,
versioned release artifacts to drop in.

librist vendors its own mbedTLS and links it into the archive, so there's just one library
per platform to ship — the consumer links only `rist`.

## Building it

It's a manual GitHub Actions run (**Actions → Build librist statics → Run workflow**):

- `librist_ref` — the upstream tag to build. Pin it to whatever the player's
  `protocol/basis_rist.c` is written against.
- `release_tag` — leave it empty for an artifacts-only dry run, or set it to cut a GitHub
  Release with the per-platform zips attached.

Targets are **Windows x64** (MSVC, `/MD` to match `basis_media_native`) and **Android
arm64-v8a** (NDK, `android-29`+). Add a job when another backend grows a real decode path.

## Using it from Basis

Grab a release (or the workflow artifacts) and unzip the per-platform contents into the
player's `Native~/third_party/`:

```
Native~/third_party/
  include/librist/*.h
  win-x64/        rist.lib     (librist, mbedTLS bundled in)
  android-arm64/  librist.a    (librist, mbedTLS bundled in)
```

then build `basis_media_native` with `-DBASIS_WITH_RIST=ON`. The `README.md` in that
folder over in the Basis repo has the full layout contract.

## Licensing

The build tooling here is MIT (see `LICENSE`). The library it builds is redistributed
under its own upstream licence, bundled into each release and recorded in `NOTICES.md`:

- **librist** — BSD-2-Clause
- **Mbed TLS** (bundled inside librist) — Apache-2.0
