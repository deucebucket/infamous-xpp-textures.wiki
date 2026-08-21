# inFAMOUS 1 XPP / PSARC Research and Dev Log

Last updated: **2026-08-21**

## Current conclusion

The corrected tooling can produce XPP packages and PSARC install archives that the retail game consumes. The current reproducible mod profile—203 enhanced packages at retail dimensions with retail Zeke textures—reaches controllable rooftop gameplay in foreground Steam Gaming Mode.

True-2× promotion is now treated as a per-package residency experiment. The full 2× corpus is structurally valid but too large for the practical PS3-era texture budget, while both tested profiles containing true-2× `male_base_Zeke.xpp` stall at the post-opening loading boundary.

## Gameplay proof — safe 203-package enhanced-1× profile

- Date: 2026-08-21
- Active profile: `safe`
- Composition: 203 enhanced 1× packages plus retail `male_base_Zeke.xpp`
- Active PSARC sizes: `infamous1.psarc_s` 289,023,793 bytes; `infamous2.psarc_s` 682,643,678 bytes
- Result: opening completed; rooftop tutorial reached; controls active
- Sample: 32 flips in 16.245 s, **1.970 flips/s**
- RPCS3 process CPU: **590.3% mean**
- RSS: **1,638.6–1,640.0 MiB**
- GPU busy: **100% in four of five samples**
- GPU temperature: **65–66 °C**

![Safe enhanced-1× profile in controllable gameplay](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260821-safe203-foreground-gameplay.jpg)

Screenshot SHA-256: `dff13a4645fd2947f6f454c26848d53faf693bc83627988620cea768e1ea9d95`

This proves that rebuilt install archives containing the corrected enhanced packages can cross the former loading boundary. The short measurement is a regression check, not a claim of smooth overall emulation performance.

## Retail control

- Result: rooftop tutorial reached in foreground Gaming Mode; controls and active Cubeb/PipeWire stereo stream confirmed
- Sample: 32 flips in 16.252 s, **1.969 flips/s**
- RPCS3 process CPU: **576.2% mean**
- RSS: **1,665.3 MiB**
- GPU busy: approximately **99–100% in four of five samples**
- GPU temperature: **66.0 °C**

![Retail gameplay control](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260821-retail-controller-confirmed.jpg)

Screenshot SHA-256: `46f315852adb2117ec0c9ae18e4401210e04e595f52c40cec73617588a72862d`

The safe profile's 1.970 flips/s versus retail's 1.969 flips/s shows no measurable texture-profile penalty in this short matched scene. Longer gameplay windows remain necessary before making a stability claim.

## Zero-replacement archive control

A PSARC rebuilt with retail content reached the opening comic. This control separates archive construction from texture-content residency: the game accepts the rebuilt table of contents, entry lookup, manifest, and payload layout.

![Zero-replacement PSARC accepted by the game](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260821-zero-repack-opening-comic.jpg)

Screenshot SHA-256: `15c921aec0ec069dfc7ed50d878b5dbea5d013a04f04f6647a65c3564ca60b0e`

## Format findings

### Descriptor pointers are payload-relative

The original failing writer interpreted the texture data pointer at descriptor `+0x40` as an absolute file offset. It is relative to the payload whose file offset is stored at header `+0x28`:

```text
file_offset = be32(header + 0x28) + descriptor_data_pointer
```

In `male_base_Zeke.xpp`, the incorrect interpretation moved selected mip chains `0x618` bytes early while leaving the package superficially parseable. That is why a broken package could boot partway before entering a loading loop.

### Resizing changes more than texel bytes

A valid resized package must keep all related metadata synchronized:

- explicit mip count at descriptor `+0x2c`;
- embedded mip byte at descriptor `+0x45`;
- owning segment size and following segment offsets;
- texel-heap chunk size and following chunk offsets;
- retail descriptor order, 128-byte-aligned chain boundaries, opaque heap gaps, and untouched final-link data.

The corrected writer preserves those invariants instead of normalizing unknown retail bytes.

### The game does not use loose XPP overrides

PNG is the editing interchange format, but the game continues to read XPP packages through its installed PSARC archives. The working mod path rebuilds the owner's retail install PSARCs with selected XPP replacements. It does not require an executable patch or a loose-PNG loader.

The PSARC writer preserves entry order, manifest bytes, uppercase-path MD5 lookup values, and all entries that were not selected for replacement. Output replacement is atomic.

## Tooling proof

Current package version: `1.2.0`; main merge: [`adcdd25`](https://github.com/deucebucket/infamous-xpp-textures/commit/adcdd25)

| Check | Result |
|---|---:|
| Synthetic unit tests | **12 passed** |
| Retail source packages processed | **204** |
| Retained derived outputs checked | **408** (204 1× + 204 2×) |
| Retained derived outputs byte-identical | **408 / 408** |
| Decompressed entries in a real rebuilt install PSARC | **493 / 493 byte-identical** to the retained comparison archive |
| Zero-replacement runtime control | Opening comic reached |
| Safe enhanced-1× runtime control | Controllable rooftop gameplay reached |

[PR #2](https://github.com/deucebucket/infamous-xpp-textures/pull/2) merged the payload-relative writer correction, lossless scale derivation, selective profile controls, PSARC rebuilding, and tests. [Issue #1](https://github.com/deucebucket/infamous-xpp-textures/issues/1) closed the structural tool contract. The format findings were also merged into the separate decomp documentation through [PR #597](https://github.com/deucebucket/infamous-decomp/pull/597), closing [issue #576](https://github.com/deucebucket/infamous-decomp/issues/576).

## Profile and experiment matrix

| Profile | install1 size | install2 size | Result | Decision |
|---|---:|---:|---|---|
| Retail | 290,273,263 | 688,075,775 | Reaches rooftop gameplay | Protected control |
| Zero repack | rebuilt retail content | rebuilt retail content | Reaches opening comic | Archive-writer control passed |
| **Safe 1×** | **289,023,793** | **682,643,678** | **Reaches rooftop gameplay** | **Current reproducible profile** |
| Genesis 2× | 301,122,672 | 682,643,678 | Built; `A21.xpp` promoted | Foreground validation pending |
| Previous hybrid | 305,079,063 | 715,722,022 | Stalls after opening | Rejected as gameplay profile |
| Zeke 2× | 305,465,051 | 687,134,369 | Stalls after opening | Rejected |
| Global 2× corpus | package set retained | package set retained | Exceeds practical resident budget | Research artifact only |

Archive byte size is not a direct measure of resident texture memory because compression differs. Runtime boundary tests determine whether a profile is accepted.

### Revised Zeke conclusion

Earlier mixed-profile testing suggested the corrected Zeke package could reach gameplay. The latest controlled sequence—retail, zero repack, minimal Zeke 2×, previous hybrid, and safe 1×—isolates a consistent post-opening stall whenever the enlarged Zeke package is present. The dev log therefore treats Zeke 2× as unproven/rejected until a new matched foreground test disproves the current result.

## Reproduce the tooling checks

The repository contains no game files. Use packages and archives from your own dump outside the source tree.

```console
git clone https://github.com/deucebucket/infamous-xpp-textures.git
cd infamous-xpp-textures
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
python3 -m pytest -q
```

Inspect and verify one package:

```console
if1-tex list --xpp /path/to/retail/package.xpp
if1-tex verify --xpp /path/to/retail/package.xpp
```

Derive an enhanced retail-dimension package without recompressing retained BCn mip bytes:

```console
if1-tex derive \
  --retail /path/to/retail/package.xpp \
  --source /path/to/upscaled/package.xpp \
  --target-scale 1 \
  --out /path/to/safe-xpp/package.xpp
```

For a targeted 2× experiment, change `--target-scale` to `2` for exactly one package. Use `--include-index`, `--exclude-index`, or `--max-upscaled` when only selected records in that package may grow.

Build each install archive from the protected retail PSARC and the same selected XPP directory:

```console
if1-tex psarc-pack \
  --psarc /path/to/retail/infamous1.psarc_s \
  --xpp-dir /path/to/safe-xpp \
  --out /path/to/profile/infamous1.psarc_s

if1-tex psarc-pack \
  --psarc /path/to/retail/infamous2.psarc_s \
  --xpp-dir /path/to/safe-xpp \
  --out /path/to/profile/infamous2.psarc_s
```

Keep retail and modded archives isolated. Never replace archives while RPCS3 is running. A profile is not promoted until it crosses the opening transition and reaches controllable gameplay.

## Next experiments

1. Preserve `safe` as the known-good enhanced-1× profile and keep the separate retail launcher protected.
2. Validate `genesis2x` (`A21.xpp` true 2×) in foreground Gaming Mode against the same rooftop boundary.
3. If it passes, record a matched screenshot and short cadence/resource sample, then test a longer gameplay window.
4. Promote one visible package at a time; revert immediately on a post-opening stall or memory regression.
5. Revisit Zeke only with smaller record selections and explicit resident-memory evidence.

## Dev-log update standard

Each material profile test should add its date, exact package selection, manifest hashes, PSARC sizes/hashes, foreground screenshot, runtime boundary reached, short matched performance sample, and keep/reject decision. Structural validity and runtime safety are separate claims and must be reported separately.
