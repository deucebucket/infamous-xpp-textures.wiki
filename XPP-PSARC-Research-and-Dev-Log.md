# inFAMOUS 1 XPP / PSARC Research and Dev Log

Last updated: **2026-08-21**

## Current conclusion

The corrected tooling can produce XPP packages and PSARC install archives that the retail game consumes. The safe enhanced-1× profile reaches controllable rooftop gameplay, and the targeted `a21one2x` canary now proves that a true-2× descriptor resize can also reach gameplay.

True-2× promotion is now a record-count residency experiment. One promoted record inside startup-resident `A21.xpp` reaches gameplay, while the 42 lowest-added-memory records and the whole A21 package both stall at the logo. The proven bracket is now **1 pass / 42 fail**, with **21 records** as the next midpoint. The failure is a cumulative size/residency threshold, not a categorical rejection of resized descriptors or an invalid container.

### RR — Really Readable rundown

- **What happened:** the mod works with one A21 texture record enlarged to true 2×, but fails when 42 low-cost A21 records are enlarged.
- **What it means:** true 2× is possible in this game, but only within a limited startup memory budget that has not yet been located precisely.
- **Why:** **residency** means texture data that must stay available in the PS3's limited working memory. A valid file can still stall if too much startup-needed texture data must be resident at once.
- **What the next test proves:** the 21-record midpoint will narrow the highest gameplay-safe A21 selection.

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

### RR — Really Readable rundown

- **What happened:** 203 upscaled packages kept their original retail dimensions, Zeke stayed retail, and the game reached the rooftop tutorial.
- **What it means:** this is the protected working HD profile and the comparison point for every true-2× experiment.
- **Why:** **enhanced 1×** keeps the original width and height while using improved source texels; it seeks visual cleanup without increasing the top mip's memory footprint.
- **What the next test proves:** a new profile must cross the same opening boundary before it can be considered safer or better than this control.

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

### RR — Really Readable rundown

- **What happened:** untouched retail data reached the same rooftop scene and produced nearly the same short flip cadence as safe enhanced 1×.
- **What it means:** the safe texture replacements did not show an extra slowdown in this small matched sample.
- **Why:** **CPU percent** can exceed 100% because a process can use several CPU threads; about 580% means roughly 5.8 logical cores' worth of scheduled work. **GPU busy** says how continuously the graphics hardware is occupied. A **flip** is a completed image presentation, used here as a simple cadence measure.
- **What the next test proves:** a longer matched run would show whether the near-equal cadence holds beyond this short rooftop sample.

## Zero-replacement archive control

A PSARC rebuilt with retail content reached the opening comic. This control separates archive construction from texture-content residency: the game accepts the rebuilt table of contents, entry lookup, manifest, and payload layout.

![Zero-replacement PSARC accepted by the game](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260821-zero-repack-opening-comic.jpg)

Screenshot SHA-256: `15c921aec0ec069dfc7ed50d878b5dbea5d013a04f04f6647a65c3564ca60b0e`

### RR — Really Readable rundown

- **What happened:** the PSARC writer rebuilt an install archive while keeping all game payloads retail, and the game accepted it through the opening comic.
- **What it means:** rebuilding the archive itself is not what causes the later HD loading stalls.
- **Why:** a **PSARC** is a cabinet-like archive of many game files. Its **manifest** is the stored list/lookup information that helps the game find those entries. Preserving entry order, names, hashes, and untouched bytes makes this a clean archive control.
- **What the next test proves:** replacing selected texture content in the same accepted archive structure isolates memory/content effects from container effects.

## Completed Genesis2x test — targeted A21 true-2×

- Date: 2026-08-21
- Composition: 202 enhanced-1× packages, whole `A21.xpp` at true 2×, retail `male_base_Zeke.xpp`
- Foreground path: Steam Gaming Mode; FIOS opened the exact audited profile archives
- Runtime result: remained at the inFAMOUS logo through **6:00**
- Decision: **rejected as a gameplay profile; safe profile restored**

Archive audit before launch:

| Archive | Entries audited | Replaced | Unchanged | Bytes |
|---|---:|---:|---:|---:|
| `install1/infamous1.psarc_s` | **493 / 493** | **30** | **463** | **301,122,672** |
| `install2/infamous2.psarc_s` | **1,805 / 1,805** | **173** | **1,632** | **682,643,678** |

![Genesis2x still at the inFAMOUS logo after six minutes](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260821-genesis2x-foreground-logo-6m.png)

At 6:00 the main process was still active at approximately **257% CPU** with **1,447,692 KiB (1,413.8 MiB) RSS**. RPCS3's internal total-CPU metric averaged **46.32%** over the final minute. Minutes 5–6 produced 90 flips over 59.210 seconds, or **1.503 flips/s**, while visible progress remained stalled at the logo.

- Screenshot SHA-256: `fa6ef5f20895be853d89101c57491ec9e58c048a8b31b5a0d757fad8ccb745ca`
- [Compressed RPCS3 log](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260821-genesis2x-rpcs3-6m.log.gz) SHA-256: `237896300d47456f1b9ae48ccf7bed35141a9387f6ba9438f5559e0589fc71bd`

The HD shortcut was returned to the known-good `safe` profile after the controlled exit:

![Foreground Gaming Mode after restoring the safe profile](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260821-genesis2x-after-safe-restore.png)

Restore screenshot SHA-256: `4aff381bb511917411a47cef22ace435e2dd7b432c7f8224647c1648d79d2353`

### Diagnosis after Genesis2x

True-2× failure is not specific to Zeke. A full true-2× promotion of startup-resident `A21.xpp` also stalls even though both PSARCs pass complete entry audits and FIOS opens the intended byte-exact files. The next useful experiment is texture-record bisection inside `A21.xpp`, starting with a small promoted subset and growing only after the same foreground transition passes.

### RR — Really Readable rundown

- **What happened:** enlarging the complete A21 texture package left the game at its logo for six minutes, even though every archive entry checked out.
- **What it means:** true-2× failure is broader than one character package and can affect another package needed during startup.
- **Why:** FIOS is the game's file-opening layer. Its log proved the game opened the exact intended PSARCs, so a wrong file path or stale archive is not the explanation supported by this test.
- **What the next test proves:** a much smaller A21 selection can show whether the game rejects all A21 resizing or only crosses a cumulative memory limit.

## Positive A21 canary — one descriptor at true 2×

- Date: 2026-08-21
- Active profile: `a21one2x`
- Composition: 202 other safe enhanced-1× packages, retail `male_base_Zeke.xpp`, and enhanced-1× `A21.xpp` with only descriptor index **19** promoted
- Promoted record: **1×1 / mip1 → 2×2 / mip2** true 2×
- A21 XPP size: **11,725,516 → 11,725,532 bytes** (**+16 bytes**)
- install1 PSARC size: **289,023,793 → 289,023,811 bytes** (**+18 compressed bytes**)
- XPP verification: **85 descriptors; 84 / 84 layout pairs valid**
- install1 audit: **493 / 493 entries**, **30 replaced**, **463 unchanged**
- FIOS opened exact archives: install1 **289,023,811 bytes**; install2 **682,643,678 bytes**

Foreground Gamescope passed the inFAMOUS logo, opening comic, in-game cutscene, and reached the controllable rooftop tutorial with the HUD visible.

![A21 descriptor 19 true-2× canary in controllable gameplay](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260821-a21-one2x-foreground-gameplay.png)

Screenshot SHA-256: `8c56c1702647bc22dd4ddc155dc6a4f57da5b26783765b08bc01ad24f040c4f1`

The opening comic was also captured at approximately 70 seconds:

![A21 one-record canary after passing the logo](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260821-a21-one2x-foreground-70s.png)

Opening-comic screenshot SHA-256: `ef135a2a1f265d34e9912ce464b875269e96abf0086723cd467dbef78226da9f`

### Gameplay sample

| Metric | Result |
|---|---:|
| Flips | **28 over 14.485 s** |
| Flip cadence | **1.864/s** |
| Process CPU mean | **579.9%** |
| RSS | **1,686.9–1,687.1 MiB** |
| GPU busy | **100% in all 15 samples** |
| GPU temperature | **66–67 °C** |

RPCS3's stereo 48 kHz PipeWire stream remained active on the Steam Deck speaker. At publication time the game remained running in foreground Gamescope with `a21one2x` selected.

### Diagnosis after the canary

The writer's descriptor resize is accepted by the game. The one-record canary is the demonstrated lower bound for A21 true-2× residency, while whole-package A21 true 2× is the failing upper bound. The next step is to expand the promoted record count by bisection, retaining exact record indexes and the same foreground transition proof for each midpoint. That search is tracked in [issue #3](https://github.com/deucebucket/infamous-xpp-textures/issues/3).

### RR — Really Readable rundown

- **What happened:** A21 texture **descriptor** 19—its metadata record describing dimensions, mip count, format, and data location—grew from 1×1/mip1 to 2×2/mip2 and still reached gameplay.
- **What it means:** the game accepts a correctly rewritten descriptor, relocated texture bytes, and rebuilt PSARC.
- **Why:** a **mip** is a smaller copy of a texture used at distance. Adding the 2×2 top mip grew the XPP by only 16 bytes and the compressed archive by 18 bytes, staying far below the failing whole-package increase.
- **What the next test proves:** increasing the number of promoted descriptors locates when cumulative added texture memory begins to block startup.

## A21 42-record midpoint — failure

- Date: 2026-08-21
- Selection: **42 A21 records with the lowest added true-2× memory cost**
- Added uncompressed mip-chain bytes: **2,705,440**
- A21 XPP size: **14,430,940 bytes**
- XPP verification: **85 descriptors; 84 / 84 layout pairs valid**
- install1 PSARC: **290,838,405 bytes**
- install1 audit: **493 / 493 entries**, **30 replaced**, **463 unchanged**
- install2: unchanged audited safe archive, **682,643,678 bytes**
- Runtime result: remained at the inFAMOUS logo through approximately **6:00**
- Decision: failing midpoint; immediately restored gameplay-proven `a21one2x`

![A21 42-record midpoint still at the logo after six minutes](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260821-a21-42x2-foreground-logo-6m.png)

At the six-minute gate, the main process was still active at approximately **255% CPU** with **1,512,124 KiB (1,476.7 MiB) RSS**. RPCS3's internal total-CPU samples during the final minute were `51.2, 45.1, 44.6, 44.7, 44.6, 44.2`, averaging **45.73%**. The same minute produced **86 flips over 59.726 seconds**, or **1.423 flips/s**, without visible progress past the logo.

- Screenshot SHA-256: `340954252daa9448cd8c332936068e805d9f00c55758099a1cfac549697c2703`
- [Compressed RPCS3 log](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260821-a21-42x2-rpcs3-6m.log.gz) SHA-256: `7aec4b027c93a27bfa323b8ff791e28ff327ff676416bfbaed1014ebe89f57c0`

### Updated bracket

| Bound | Promoted A21 records | Result |
|---|---:|---|
| Passing lower bound | **1** | Reaches controllable rooftop gameplay |
| Failing upper bound | **42** | Logo stall through six minutes |
| Next midpoint | **21** | Pending foreground test |

This failure keeps the cumulative-residency diagnosis intact and cuts the search interval roughly in half. The next profile must use the 21 lowest-added-memory records while keeping the other 202 safe enhanced-1× packages, retail Zeke, and audited safe install2 unchanged. Work remains tracked in [issue #3](https://github.com/deucebucket/infamous-xpp-textures/issues/3).

### RR — Really Readable rundown

- **What happened:** even the 42 A21 records with the smallest added-memory cost stalled at the logo for six minutes.
- **What it means:** the safe threshold is below 42 records for this size-ranked ordering.
- **Why:** the XPP layout check and 493-entry PSARC audit passed, while CPU activity and display flips continued. That combination supports a live loading stall rather than a corrupt file or crashed process.
- **What the next test proves:** 21 records will tell whether the threshold lies from 2–21 or from 22–41 records.

## Format findings

### RR — Really Readable rundown

- **What happened:** the working writer learned the exact relationship among XPP headers, texture descriptors, mip chains, chunks, segments, and the surrounding PSARC.
- **What it means:** edited PNG images can be returned to the format the unmodified game already reads.
- **Why:** an **XPP descriptor** is a texture's instruction card; its offsets are relative to the XPP payload, not the start of the file. A **PSARC manifest** and entry table tell the game which packaged file to open. Every linked size, offset, mip count, and lookup value must still agree after a resize.
- **What the next test proves:** runtime bisection now tests memory limits while the established layout checks continue ruling out malformed packages.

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

## Merged xpp-tool 1.3.0 profile pipeline

[Issue #4](https://github.com/deucebucket/infamous-xpp-textures/issues/4) is closed through merged [PR #5](https://github.com/deucebucket/infamous-xpp-textures/pull/5), merge commit [`1b8c7f570f3624a61b00f62734e9314aafea35d7`](https://github.com/deucebucket/infamous-xpp-textures/commit/1b8c7f570f3624a61b00f62734e9314aafea35d7).

### RR — Really Readable rundown

- **What happened:** version 1.3.0 joins the complete profile workflow: extract both retail archives, edit only chosen XPP packages, place finished replacements in one directory, then build and audit both output archives together.
- **What it means:** a mod author no longer has to remember which replacement belongs in install1 or install2 or manually prove that untouched files survived. `xpp-tool` routes and checks them. Existing scripts using `if1-tex` keep working because it remains a compatible alias for the same command set.
- **Why:** a **manifest** is the archive's ordered path list, and the uppercase-path **MD5** is the name fingerprint used for PSARC entry lookup. The pipeline checks those, every changed payload, and every unchanged payload. It builds in a hidden staging area and performs an **atomic publication**—both verified outputs appear together, or neither is published.
- **What the next test proves:** using the workflow with the next 21-record replacement set will prove that the candidate archives were built from the protected sources, contain only the intended byte changes, and are ready for the separate foreground gameplay gate.

### Full chain

1. **Profile extract:** open both protected retail PSARCs and write every `.xpp`/`.xpps` package into a workspace while recording source and entry hashes in `workspace.json`.

   ```console
   xpp-tool profile-extract \
     --install1 ./retail/install1/infamous1.psarc_s \
     --install2 ./retail/install2/infamous2.psarc_s \
     --outdir ./workspace
   ```

2. **Edit replacement set:** use `extract`, `pack`, `derive`, and `verify` on selected packages, then place only finished replacements in one directory. `xpp-tool` and `if1-tex` expose the same compatible commands.

   ```console
   xpp-tool extract --xpp ./workspace/xpp/install1/textures/A21.xpp --outdir ./png
   xpp-tool pack --xpp ./workspace/xpp/install1/textures/A21.xpp \
     --from-dir ./png --out ./replacements/A21.xpp
   xpp-tool verify --xpp ./replacements/A21.xpp
   ```

3. **Profile build:** route each replacement to its owning source archive, build both PSARCs in staging, reopen them, run the full byte audit, write `profile.json`, and publish the pair only after every check passes.

   ```console
   xpp-tool profile-build \
     --install1 ./retail/install1/infamous1.psarc_s \
     --install2 ./retail/install2/infamous2.psarc_s \
     --xpp-dir ./replacements \
     --outdir ./profile
   ```

The workflow fails closed on duplicate or unknown package names, malformed replacement XPPs, incomplete source pairs, an existing output directory, or any audit mismatch.

### Real two-archive proof

- `profile-extract` wrote **2,296 XPP/XPPS files** from **2,298 total PSARC entries**, the difference being the two archive manifests.
- `profile-build` consumed **203 replacement packages**.
- Both outputs byte-match the known-good `a21one2x` archives.

| Archive | Source bytes | Output bytes | Entries | Manifest paths | Replaced | Unchanged |
|---|---:|---:|---:|---:|---:|---:|
| install1 | 290,273,263 | 289,023,811 | 493 | 492 | 30 | 462 |
| install2 | 688,075,775 | 682,643,678 | 1,805 | 1,804 | 173 | 1,631 |

| Archive | Retail SHA-256 | Output SHA-256 |
|---|---|---|
| install1 | `0dcf47869f6755a5cd596e67481d6f4574e81a2c2494c87b1e801a1b39c0abbb` | `10d0b1f492ff64b5dbfa2c15e3a1d8a43bc88004cc6aa75a9e8881996aee551d` |
| install2 | `6aa4fc3c1cd6d7c0f6e7c9bddf54bdf9039693bb52fc5dc0fa888c7be60a4c4e` | `0f1e193a425e56d5b2448b03c49399d44b726b5b2667e6705511b2ec372cb8d3` |

The audit preserves exact manifest bytes and order, entry-name MD5s, all 203 supplied replacement payloads, and all 2,093 unchanged payloads across the pair. **18 tests pass.** No retail archives, transformed textures, generated PSARCs, or workspace manifests are committed to the repository.

## Tooling proof

Current package version: `1.3.0`; pipeline merge: [`1b8c7f570f3624a61b00f62734e9314aafea35d7`](https://github.com/deucebucket/infamous-xpp-textures/commit/1b8c7f570f3624a61b00f62734e9314aafea35d7)

| Check | Result |
|---|---:|
| Automated tests | **18 passed** |
| Retail source packages processed | **204** |
| Retained derived outputs checked | **408** (204 1× + 204 2×) |
| Retained derived outputs byte-identical | **408 / 408** |
| Decompressed entries in a real rebuilt install PSARC | **493 / 493 byte-identical** to the retained comparison archive |
| Zero-replacement runtime control | Opening comic reached |
| Safe enhanced-1× runtime control | Controllable rooftop gameplay reached |

[PR #2](https://github.com/deucebucket/infamous-xpp-textures/pull/2) merged the payload-relative writer correction, lossless scale derivation, selective profile controls, PSARC rebuilding, and tests. [Issue #1](https://github.com/deucebucket/infamous-xpp-textures/issues/1) closed the structural tool contract. [PR #5](https://github.com/deucebucket/infamous-xpp-textures/pull/5) then merged the audited two-archive profile workflow and closed [issue #4](https://github.com/deucebucket/infamous-xpp-textures/issues/4). The format findings were also merged into the separate decomp documentation through [PR #597](https://github.com/deucebucket/infamous-decomp/pull/597), closing [issue #576](https://github.com/deucebucket/infamous-decomp/issues/576).

### RR — Really Readable rundown

- **What happened:** automated tests, hundreds of byte comparisons, complete archive audits, and foreground game runs all checked different layers of the workflow.
- **What it means:** “the tool made a file” is not treated as enough proof; structure, unchanged content, and game acceptance are checked separately.
- **Why:** a SHA-256 hash is a fingerprint for one exact file, while a 493/493 audit opens and compares every expected archive entry. These proofs catch different mistakes.
- **What the next test proves:** each bisection profile can reuse the same checks so only the chosen texture set changes between pass and fail.

## Profile and experiment matrix

| Profile | install1 size | install2 size | Result | Decision |
|---|---:|---:|---|---|
| Retail | 290,273,263 | 688,075,775 | Reaches rooftop gameplay | Protected control |
| Zero repack | rebuilt retail content | rebuilt retail content | Reaches opening comic | Archive-writer control passed |
| **Safe 1×** | **289,023,793** | **682,643,678** | **Reaches rooftop gameplay** | **Current reproducible profile** |
| **A21 one-record 2×** | **289,023,811** | **682,643,678** | Descriptor 19 true 2×; reaches rooftop gameplay | **Accepted canary/lower bound** |
| A21 42-record 2× | 290,838,405 | 682,643,678 | 42 lowest-added-memory records; logo stall through 6:00 | Failing upper bound |
| Genesis 2× | 301,122,672 | 682,643,678 | Whole `A21.xpp` true 2×; logo stall through 6:00 | Rejected; bisect A21 records |
| Previous hybrid | 305,079,063 | 715,722,022 | Stalls after opening | Rejected as gameplay profile |
| Zeke 2× | 305,465,051 | 687,134,369 | Stalls after opening | Rejected |
| Global 2× corpus | package set retained | package set retained | Exceeds practical resident budget | Research artifact only |

Archive byte size is not a direct measure of resident texture memory because compression differs. Runtime boundary tests determine whether a profile is accepted.

### RR — Really Readable rundown

- **What happened:** the matrix keeps retail, working profiles, and failed experiments visible together.
- **What it means:** the safe 1× profile is the control, one A21 record is the current true-2× pass, and 42 A21 records are the current fail.
- **Why:** compressed PSARC size is storage size, while **resident memory** is what expanded texture data occupies when loaded. A small archive-byte increase can represent a different in-memory cost.
- **What the next test proves:** adding the 21-record result will move either the passing lower bound or failing upper bound without changing the other controls.

### Revised true-2× conclusion

Earlier mixed-profile testing suggested the corrected Zeke package could reach gameplay. The controlled sequence—retail, zero repack, minimal Zeke 2×, previous hybrid, safe 1×, Genesis2x, `a21one2x`, and A21x42—now separates format acceptance from cumulative residency. A single resized A21 descriptor passes while 42 low-cost records and the whole enlarged package stall. Smaller true-2× subsets remain viable, but the passing threshold lies below 42 records for this ordering.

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

### RR — Really Readable rundown

- **What happened:** the search interval has been reduced from one-versus-whole-package to one-versus-42 records.
- **What it means:** the remaining work is a bounded threshold search rather than an open-ended repacking problem.
- **Why:** testing the midpoint repeatedly is faster and gives a documented pass/fail bracket at every step.
- **What the next test proves:** the 21-record result determines which half of the current interval contains the largest gameplay-safe selection.

1. Preserve `safe` as the known-good enhanced-1× profile and keep the separate retail launcher protected.
2. Test the **21 lowest-added-memory A21 records** as the next midpoint between the one-record pass and 42-record failure in [issue #3](https://github.com/deucebucket/infamous-xpp-textures/issues/3).
3. Record the exact included record indexes, XPP/PSARC size deltas, archive audit, foreground boundary, screenshot, and resource sample for every midpoint.
4. Retain the largest subset that reaches controllable gameplay; revert immediately on a post-opening stall or memory regression.
5. Revisit Zeke only with similarly small record selections and explicit resident-memory evidence.

## Dev-log update standard

Each material profile test should add its date, exact package selection, manifest hashes, PSARC sizes/hashes, foreground screenshot, runtime boundary reached, short matched performance sample, and keep/reject decision. Structural validity and runtime safety are separate claims and must be reported separately.

Every new major result must also include an `RR — Really Readable rundown` answering what happened, what it means, why, and what the next test proves before the exact technical evidence.
