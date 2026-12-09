<!--
Copyright (c) 2026 Robert August Vincent II <pillarsdotnet@gmail.com>
Co-author: Claude Code.
-->

# `node-amaro` — republished for `resolute` and `stonking`

Ubuntu's **`node-amaro` 1.1.11+ds-2** binary, republished unchanged to the
`Forgejo` Debian registry, because `nodejs`
`24.22.3+dfsg+~cs24.19.2-2ubuntu1` depends on it and neither target series
carries it. This repository holds no copy of the package and builds nothing:
it holds the pinned URL, the pinned sum, and the script that checks, scans and
uploads.

## This one republishes rather than rebuilds

Every other backport here rebuilds an upstream source package for each target
series. This one cannot, and the reason is worth recording because it looks at
first like an ordinary missing build dependency.

`node-amaro` build-depends on `librust-swc-ts-fast-strip-58+wasm-bindgen-dev`.
No archive ships a package by that name — it is a virtual `Provides` of
`librust-swc-core-dev`, and **only version 77.1.2 provides it**. Measured
2026-12-09:

| series             | `librust-swc-core-dev` | provides `swc-ts-fast-strip-58`? |
| ------------------ | ---------------------- | -------------------------------- |
| `resolute` (26.04) | 56.0.0+ds-1            | no                               |
| `stonking` (26.10) | 76.0.2+ds-3            | no                               |
| `sid`              | 77.1.2+ds-5            | yes                              |

Backporting `swc-core` 77 is itself blocked, differently on each target. It
build-depends on `debhelper-compat (= 14)`, and `resolute`'s `debhelper`
13.31 provides compatibility levels up to 13 only, so that target is out before the
Rust crates are even considered. On `stonking`, 81 of its 82 build
dependencies resolve and one does not: `librust-compact-str-0.10-dev`.

## Why republishing is sound here

The package is `Architecture: all` and declares **no dependencies at all**.
It ships JavaScript and a WebAssembly blob under `/usr/share/nodejs/amaro`,
with nothing in it that varies by series or by architecture, so a rebuild
would produce the same files. The publish script refuses to run if the
package ever stops being `Architecture: all`, because that reasoning would
stop holding.

The version stays Ubuntu's own, with no `~ubuntu<release>~ppaN` revision of
the kind the rebuilding backports add. The file is byte-identical to what the
archive published, and a revision of our own would assert a rebuild that never
happened.

## What the gate checks

The pinned sum is the only check on what was downloaded. A `.deb` carries no
`.dsc` whose checksums `dpkg-source` would test, so nothing downstream
re-verifies it.

`trivy` then scans the unpacked package rather than this repository, which
holds no code. `node-amaro` carries two `package.json` files that `trivy`
reads, so a clean result here means it looked and found nothing — unlike the
Rust binary repacks in this estate, where a prebuilt binary carries no module
metadata and a clean scan means it found nothing to read.

## Keeping it current

`Tenacious` is the development series and drops superseded versions from the
pool, so the pinned URL goes stale when Ubuntu updates the package. Updating
it is two lines in `.forgejo/upstream.conf`, the URL and the sum, and a stale
URL fails loudly rather than quietly.

Retire this repository once both target series carry `node-amaro` themselves.
