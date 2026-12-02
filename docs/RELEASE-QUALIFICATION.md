# Harvest December: Reharvested! Portable — Vita Release Qualification

## Collaboration boundary

This repository is a collaboration with takoyaki99. The upstream project remains the authoritative collaboration source; this repository's Vita package subtree and metadata do not establish ownership of all original game or runtime assets. Preserve upstream attribution and do not overwrite upstream work.

## Automated acceptance

- Expected Vita title ID RNPYHARVD and exactly one valid PSF identity.
- PSF index/value ranges and duplicate-key handling pass.
- PNG signature, IHDR length, IHDR CRC, dimensions and bit-depth/color-type fields are structurally valid.
- LiveArea background/startup references are plain filenames contained inside the package.
- Package paths resolve to regular non-symlink files.
- Package-integrity tests pass.

## Provenance and hardware acceptance

Confirm the upstream commit, maintainer approval, source-game rights, Ren'Py Vita runtime revision and redistribution status for every included binary/asset. Record the Vita model, firmware, VPK SHA-256 and VitaShell version. Test installation, LiveArea display, boot, gameplay, save/load, suspend/resume and exit on physical Vita hardware.

The README's possible Switch target is not covered by this Vita package validation; it requires a separate build and separate Switch evidence.

## Release blockers

- Unresolved upstream ownership or license/provenance.
- Ambiguous relationship between root and nested runtime copies.
- Any invalid SFO/PNG/LiveArea path.
- Missing physical Vita report or maintainer confirmation.

## Target

Target artifact: Vita package for RNPYHARVD, subject to upstream collaboration approval. No version bump, standalone ownership claim or public release is authorized by this qualification document.
