# release — cross-built core artifacts for GitHub Releases

The core (`libphonenumber_ae`) is pure Aether, so it **cross-compiles for the
whole platform matrix from one Linux host** — no per-OS runner. This directory
builds those artifacts, checksums them, and attaches them to a GitHub Release.

**Scope: the core libs only.** These are the reusable, language-agnostic pieces
a binding links or `dlopen`s. The per-language packages (wheel/gem/jar/crate/…)
are built by each `<lang>/.dist.ae` and are **not** part of this release — they
are toolchain-bound and belong to their own registries (PyPI, RubyGems, npm,
Maven Central, crates.io), which would need per-registry secrets. gh-releases
carries the linkable core; the language registries carry the language packages.

## Build

```sh
release/build.sh                          # core matrix: linux + macos, x86_64 + arm64
RELEASE_TAG=v1.2.3 release/build.sh        # stamp a tag into the artifact names
RELEASE_EXTRA_TARGETS=1 release/build.sh   # + windows (slow) + freebsd (needs AETHER_SYSROOT)
TARGETS="aarch64-macos" release/build.sh   # just one target
```

Needs `ae` + `zig` on PATH (`./bootstrap.sh` installs the pinned pair) and
`sha256sum`. Outputs into `release/dist/` (gitignored):

- `libphonenumber_ae-<tag>-<os>-<arch>.{so,dylib,dll}` — the artifact
- `<artifact>.sha256` — its checksum (sidecar)
- `SHA256SUMS.txt` — every artifact in one manifest

Each is stripped (`--size`). `so`=linux ELF, `dylib`=macOS Mach-O, `dll`=Windows
PE (with a `.dll.lib` import stub beside it for consumers that *link* the DLL;
our bindings `dlopen` at runtime and don't need it, but it ships so Windows is
first-class).

## Publish

```sh
release/publish.sh v1.2.3               # build the matrix + create the release, assets attached
release/publish.sh v1.2.3 --draft       # create as a draft to review first
release/publish.sh v1.2.3 --no-build    # attach whatever is already in release/dist
```

`publish.sh` builds (unless `--no-build`), then `gh release create <tag>` with
every artifact, its `.sha256`, and `SHA256SUMS.txt`. It uses your existing `gh`
auth — **nothing in GitHub Settings, no Actions, no secrets.**

## Cut a GitHub release

The release version has one source of truth, the repo-root `VERSION` file
(`vX.Y.Z`); `release/build.sh` names the assets from it and
`core/.getFromGitHubReleases.ae` fetches by it. The few other files that spell
it (`aether.toml`'s `version = "X.Y.Z"`) are pinned to it by `release/.version.ae`,
an aeb node ported from selenium's `release/.version.ae`:

```sh
aeb release/.version.ae                            # check every pin against VERSION
LPN_RELEASE_TAG=v0.1.5 aeb release/.version.ae     # check every pin against a tag
LPN_RELEASE_SET=v0.1.5 aeb release/.version.ae     # prepare a release: rewrite every pin
```

Set mode is all-or-nothing: every pin is found and counted before any file is
written, and a tag that is not `vX.Y.Z` is rejected. **Never add this node to a
target set in set mode** — it rewrites tracked files. Check mode writes nothing,
which is why `.presubmit.ae` deps it. To release:

```sh
LPN_RELEASE_SET=v0.1.5 aeb release/.version.ae
aeb release/.version.ae
# Stage the pin changes shown by git diff, then:
git commit -m '[release] prepare v0.1.5'
git push origin reboot
release/publish.sh v0.1.5          # gates on LPN_RELEASE_TAG=v0.1.5 aeb release/.version.ae
```

`publish.sh` refuses a tag the pins disagree with and names the `LPN_RELEASE_SET`
command to fix it. Add a row to the node's `PINS[]` table when a new file starts
quoting the current release version (a binding that fetches the core by tag, a
doc that says "requires core vX.Y.Z"); history ("v0.1.2 shipped ...") is never
pinned, so it is never rewritten.

## Why build-here

The build is deterministic and platform-agnostic (zig cross-compiles the exact
bytes every time), so building on Linux and running on the target test *identical
bytes* — no "works on my machine" gap. A Linux host can't *run* an arm64-macOS
binary, so on-target verification is done out of band and (optionally) recorded
as an attestation keyed by the artifact's SHA256.

## Consuming a released core

A binding needs the core `.so`/`.dylib`/`.dll` at runtime (or link time).
Instead of cloning this repo and running `aeb core/.build.ae`, a consumer can
download the platform artifact from a release and point the binding at it —
`LIBPHONENUMBER_AE_LIB=/path/to/libphonenumber_ae-<tag>-<os>-<arch>.so`, the OS
loader path, or bundled beside the app. Verify it against its `.sha256` first.
