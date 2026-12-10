# Changelog

All notable changes to `@kama/sodium`. The format is [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.7.1] — 2026-12-10

The example and the README on kama 0.9.1111. **The library is unchanged**, and so is the floor,
`>=0.9.1073`: a patch release. Verified on kama 0.9.1073 and 0.9.1111, natively on macOS, and on wasm
with 0.9.1111.

### Fixed

- **`examples/udp_channel` builds on kama 0.9.1098 and later.** Since 0.9.1098, kama refuses a call that is
  handed two windows into one buffer when one of them is written, unless they come from a split
  (`splitAt`), which never overlaps. The example sealed the body of `packet` into itself with its header
  as associated data, two `slice`s of the same buffer, so it now splits `packet` at the header. It builds
  the same way on 0.9.1073, where `splitAt` already exists.
- **The README says how**: a header and a body in one buffer go to `sealInto` as the halves of
  `splitAt`.

## [0.7.0] — 2026-12-06

Onto kama 0.9.1073. **The library is unchanged** — no file under `src/` or `csrc/` moved since 0.4.0 — so
the minor bump is the raised floor alone, per this package's convention, and a consumer on `^0.6.0` stays
on 0.6.0. Verified on kama 0.9.1073: natively on macOS and Linux, and on wasm.

### Changed

- **Minimum compiler is kama 0.9.1073**, the latest release. On Linux, kama 0.9.523 cannot compile this
  package: its generated header uses `sscanf` before glibc's `stdio.h` redirects it, and clang stops in
  libsodium's headers with "cannot apply asm label to function after its first use". 0.9.1073 builds it
  and passes the tests on Linux and macOS.
- **`tests/` and `examples/udp_channel` follow kama 0.9.1073's rules**: no statement after a `panic`,
  which it refuses as unreachable, and `main` returns `uint8`. `tests/` and the example declare the same
  floor, since they path-depend on the root.

## [0.6.0] — 2026-10-03

What the registry shows about this package. **The library is unchanged** — no file under `src/` or `csrc/`
moved since 0.4.0 — so the minor bump is the raised floor alone, per this package's convention, and a
consumer on `^0.5.0` stays on 0.5.1. Verified on kama 0.9.523, native and wasm.

### Added

- `description`, `repository` and `keywords` in the manifest. kama copies them, with `license`, into this
  version's registry index entry and the registry's catalog — what `kama pkg search` and the pages at
  `registry.kama-lang.org` show.

### Changed

- **Minimum compiler is kama 0.9.523**, the first that reads those keys; an older one refuses the manifest
  and says to update. `tests/` and the example declare the same, since they path-depend on it.

## [0.5.1] — 2026-10-02

**The library is unchanged**: no file under `src/` or `csrc/` moved since 0.4.0. The patch bump is for
the license and a README fix. Verified on kama 0.9.486 (the latest release) and 0.9.519.

### Changed

- **Licensed under MIT OR Apache-2.0**, at your option, like kama itself — it was MIT only. Copyright is
  Cosmic Canopy LLC and the kama contributors. 0.5.0 as published stays MIT. libsodium stays ISC.
  (Committed 2026-09-30, published with this version.)

### Fixed

- **The README's sample did not compile**: it named `View` without importing it, which kama refuses.
  It now imports `ConstView` and takes its two read-only inputs as `ConstView<uint8>`, as the README's
  own rule says. Built against the published `0.5.0`.

## [0.5.0] — 2026-09-27

The first version on the official registry, `registry.kama-lang.org`: `kama pkg add kama.json
@kama/sodium --version ^0.5.0` needs no registry configuration. **The library is unchanged** — no file
under `src/` or `csrc/` moved since 0.4.0 — so the minor bump is for the raised floor alone. Needs
**kama ≥ 0.9.457**. Verified on kama 0.9.457, native debug and release, plus the wasm leg.

### Changed

- The floor is **kama ≥ 0.9.457**, raised for the manifest rather than the source: `publish.exclude`
  (new in kama 0.9.453, first released in 0.9.457) keeps the repository's agent files, CI, `tools/` and
  `docs/` out of the published tarball, and an older compiler refuses that key outright. `tests/` and the
  example declare the same.
- `tests/` and `examples/udp_channel` import `println` from `core`, which kama 0.9.427 made mandatory.
- CI installs the public `v0.9.457`; it pinned `v0.9.208`, which was never released.
- `AGENTS.md`, `AGENTS.package.md` and the kama skill regenerated on kama 0.9.457.

### Removed

- The warning in `AGENTS.sodium.md` against three stale bullets in the generated `AGENTS.md` — kama
  0.9.237 fixed them (`KAMA_GAPS.md` #4, now under FIXED; nothing this package filed is open).

## [0.4.0] — 2026-09-07

Housekeeping on a much newer compiler. **No API change** — the only reason this is a minor bump rather
than a patch is the raised floor. Needs **kama ≥ 0.9.227**.

### Changed

- **`Nonce.raw()` is private.** It was the one public raw accessor left, and only because a `friend`
  grant into a module absent from the program used to be a hard error. kama 0.9.227 makes such a grant
  inert, so `Nonce` now grants to all six operations that need it and the package has **no** public
  pointer into key material.
- **Minimum compiler is kama 0.9.227** (`friend` fixes). Verified building on 0.9.233.

### Removed

- `kx.kama` no longer imports `aead::Key` and `secretbox::Key`. They existed only to be named in
  `friend` grants, `as`-renamed because they collide; a qualified path resolves for a type now.

### Added

- `AGENTS.package.md` — the package half of the agent guidance, generated by `kama agents install`
  since 0.9.231. This repo's own notes moved to `AGENTS.sodium.md`, and `CLAUDE.md` loads all three.

## [0.3.0] — 2026-09-07

The read-only-window release, and the one where the package stopped exposing its own internals.
Needs **kama ≥ 0.9.214**.

### Changed — BREAKING

- **Every parameter that only reads bytes is now `ConstView<uint8>`**, where it was `View<uint8>`:
  `seal`/`open`/`sealInto`/`openInto`'s `message`, `ciphertext` and `ad`, `sign`/`verify`'s `message`,
  every `fromBytes`/`fromSeed`, and `equalsConstantTime`'s operands. Callers passing `x.view()` need no
  change — that is what `view()` now mints.
- **Writable parameters stay `View<uint8>` and callers must say `viewMut()`**: every `into`, plus
  `exportTo`, `exportSecretKeyTo`, `memzero` and `random::fill`. A `view()` at one of those is a
  compile error naming `viewMut()`.
- **`raw()`, `rawMut()`, `zeroed()`, `rawPublicKey()`, `rawSecretKey()`, `rawRxMut()`, `rawTxMut()`,
  `copyInto()` and `copyRawInto()` are no longer public.** They are private, `friend`-granted to the
  specific operations that need them. Nothing in `tests/` or `examples/` used any of them, so no
  consumer should notice; a consumer that reached for a raw pointer into a key now cannot.
  `Nonce.raw()` remains public for one reason, recorded in `KAMA_GAPS.md` #2.
- **Minimum compiler is kama 0.9.214** (`ConstView<T>` and the `view()`/`viewMut()` split).

### Fixed

- The empty-plaintext decrypt path handed libsodium the **ciphertext buffer as its output pointer**,
  because a zero-length `into` has no address to give. It was never written through, but it was a lie
  in the types and is now a type error. A one-byte stack cell stands in.

### Added

- `tools/test-wasm.sh` — the wasm/node leg as a script.
- `KAMA_GAPS.md` — three compiler gaps this package hit, each with a runnable reproducer, plus three
  things checked and found NOT to be gaps.

## [0.2.0] — 2026-09-06

The const-pointer release. kama 0.9.204 and 0.9.205 gave the language a read-only raw pointer
(`UnsafeConstPtr<T>`) and split `dataPtr()` from `dataPtrMut()`. This package was written before both and
had shaped its whole API around their absence, so this release is that API arriving rather than a port.

### Changed — BREAKING

- **Every parameter that only reads a key, nonce, public key or key pair is now `const ref`**, where it
  was `ref`: `seal`, `open`, `sealInto`, `openInto`, `sealAnonymous`, `openAnonymous`, `sign`, `verify`,
  `clientSessionKeys`, `serverSessionKeys` and `Key.fromSession`. Callers passing a mutable local need no
  change; callers holding a `const` no longer have to drop it.
- **`raw()` on every key, nonce and signature type is a `const fn` answering `UnsafeConstPtr<uint8>`**,
  where it answered `UnsafePtr<uint8>`. Code that wrote through it wants the new non-const `rawMut()`,
  which exists on the eight types whose bytes are filled from outside the type. `kx::SessionKey` is
  write-only: it has `rawMut()` and no `raw()`.
- **`KeyPair.publicKey()` answers a `PublicKey` by value**, not `ref PublicKey`. Callers that bound the
  result to a local can now inline it.
- **`exportTo`, `exportSecretKeyTo`, `SessionKeys.copyInto` and `SessionKey.copyRawInto` are `const fn`s.**
- **Minimum compiler is kama 0.9.208**, declared as `"kama": ">=0.9.208"` in the manifest. An older
  compiler is refused by name at `kama pkg install` and `kama build`.

### Fixed

- Every `extern fn` now spells the read-only half of the libsodium seam as libsodium's own prototypes do.
  41 declarations, read from `csrc/kama_sodium.h` and the vendored `sodium/*.h` rather than inferred.
- `csrc/kama_sodium.c` no longer casts away `const` from `sodium_version_string()`;
  `kama_sodium_version()` returns `const uint8_t *`.
- A comment in `kx` named `aead::Key.fromSessionKey`, a constructor that does not exist. It is
  `fromSession`.

### Removed

- The `"native"` entry in the manifest's `modules` map, which named a directory that never existed.

## [0.1.0] — 2026-09-05

First release, and the first external kama package.

- Six modules: `secretbox` (XSalsa20-Poly1305), `aead` (XChaCha20-Poly1305-IETF), `box` (X25519 +
  XSalsa20-Poly1305, with sealed boxes), `sign` (Ed25519), `kx` (X25519 into directional session keys),
  `random` (libsodium's CSPRNG), plus `Nonce`, `SodiumError`, `memzero`, `equalsConstantTime` and
  `version` at the root.
- libsodium 1.0.20-stable vendored under `third_party/`, pinned by sha256 and compiled through kama's
  `csources`/`cincludes`, so a consumer needs nothing installed on any target.
- Every primitive proven against a known-answer vector from libsodium's own `test/default`.
- Native, wasm-under-node, and a `file://` publish→install round trip all proven.
