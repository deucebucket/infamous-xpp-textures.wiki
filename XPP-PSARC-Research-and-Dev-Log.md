# inFAMOUS 1 XPP / PSARC Research and Dev Log

Last updated: **2026-08-21**

## Current conclusion

The corrected tooling can produce XPP packages and PSARC install archives that the retail game consumes. The safe enhanced-1× profile, `a21one2x`, and A21x21 all reach the controllable rooftop tutorial through the observed startup route.

Focused runtime tracing now sharpens that result: the rooftop run matched **43 unique A21 hashes**, but promoted A21 descriptor 19 matched **zero**. The one-record and 21-record passes are therefore startup-path compatibility only. The 42-record stall still proves a startup allocation/load failure for that profile, but it is not evidence that a sampled promoted texture failed while rendering. Count-only A21 bisection is paused until a retail hash proven in the scene is selected.

### RR — Really Readable rundown

- **What happened:** 21 promoted A21 records crossed the startup route and 42 stalled, but the focused trace found no exact upload for promoted descriptor 19.
- **What it means:** package startup success does not prove a promoted texture was requested or displayed. The 42-record result remains a load/allocation failure, not a sampled-render failure.
- **Why:** **scene coverage** asks whether exact texture bytes reached the GPU-upload boundary in the scene being claimed. A package can contain valid enlarged records that the current scene never calls.
- **What the next test proves:** selecting a retail Zeke hash already observed on the rooftop, then requiring the changed candidate hash to appear, proves actual use rather than package presence.

## Focused rooftop scene coverage — A21 canary not observed

- Date: 2026-08-21
- Foreground path: Steam Game Mode, controllable rooftop tutorial
- Focused allowlist: **1,958 unique SHA-256 hashes**
- Exact unique observer hits: **73**
- A21 matches: **43**
- Retail-Zeke matches: **30**
- Cross-package overlap: **0**
- Promoted A21 descriptor 19 matches: **0**

![Focused rooftop scene with Cole, Zeke, and the tutorial HUD](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260821-runtime-observer-foreground-gameplay.jpg)

Screenshot: **138,288 bytes**, SHA-256 `36d31ef1c9be113feb18c62631ea79b37fc63c6b3496508737abec182a3a23b7`

[Focused observer log](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260821-runtime-observer-focused.log.gz): **352,317 bytes**, SHA-256 `d2854b4f9f0f982f550ad00f7ecc4c392f52683ea98461857b8ef197c3b91e98`

The screenshot proves scene reachability and that Cole, Zeke, and the tutorial were present. It is **not a before/after or visual-HD proof**, because the promoted A21 descriptor produced no exact observer hit.

The authoritative correction is recorded in [issue #3 comment `5368928300`](https://github.com/deucebucket/infamous-xpp-textures/issues/3#issuecomment-5368928300). A runtime miss alone cannot distinguish “not requested” from “transformed before upload,” but it does mean these exact promoted bytes were not proven at this upload boundary.

### RR — Really Readable rundown

- **What happened:** the observer reduced a broad trace to 73 exact package matches and found no match for the promoted A21 canary.
- **What it means:** A21 one-record and 21-record gameplay passes show that those packages survive startup, not that their promoted images were displayed.
- **Why:** SHA-256 is a full byte fingerprint. An exact match connects validated on-disk encoded texels to the observed upload; no match means the claimed connection is absent in this trace.
- **What the next test proves:** a candidate built from a retail Zeke descriptor already seen in this scene can require candidate hashes—not merely a successful boot—before promotion.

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

True-2× failure is not specific to Zeke. A full true-2× promotion of startup-resident `A21.xpp` also stalls even though both PSARCs pass complete entry audits and FIOS opens the intended byte-exact files. At this point, smaller texture-record subsets became the useful next experiment. Later A21x21/A21x42 evidence refined that plan: isolate requested texture identity and scene use instead of treating record count as a universal threshold.

### RR — Really Readable rundown

- **What happened:** enlarging the complete A21 texture package left the game at its logo for six minutes, even though every archive entry checked out.
- **What it means:** true-2× failure is broader than one character package and can affect another package needed during startup.
- **Why:** FIOS is the game's file-opening layer. Its log proved the game opened the exact intended PSARCs, so a wrong file path or stale archive is not the explanation supported by this test.
- **What the next test proves:** a much smaller A21 selection shows whether any valid A21 resize can cross startup; follow-up content-controlled tests distinguish specific requested textures from aggregate growth.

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

The writer's descriptor resize is accepted by the game. Later A21x21 and A21x42 results show that the canary does not establish a universal record-count or memory threshold: the selected textures and whether startup requests them must be controlled. That investigation is tracked in [issue #3](https://github.com/deucebucket/infamous-xpp-textures/issues/3).

### RR — Really Readable rundown

- **What happened:** A21 texture **descriptor** 19—its metadata record describing dimensions, mip count, format, and data location—grew from 1×1/mip1 to 2×2/mip2 and still reached gameplay.
- **What it means:** the game accepts a correctly rewritten descriptor, relocated texture bytes, and rebuilt PSARC.
- **Why:** a **mip** is a smaller copy of a texture used at distance. Adding the 2×2 top mip grew the XPP by only 16 bytes and the compressed archive by 18 bytes, staying far below the failing whole-package increase.
- **What the next test proves:** controlled selections can distinguish a specific requested-texture problem from aggregate package growth.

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

### RR — Really Readable rundown

- **What happened:** even the 42 A21 records with the smallest added-memory cost stalled at the logo for six minutes.
- **What it means:** this exact 42-record selection is a startup failure, but count and raw bytes alone do not identify which requested texture caused it.
- **Why:** the XPP layout check and 493-entry PSARC audit passed, while CPU activity and display flips continued. That combination supports a live loading stall rather than a corrupt file or crashed process.
- **What the next test proves:** comparing the passing 21 records with the extra failing 21 records reveals which content classes should be isolated next.

## A21 21-record profile — startup-path observed pass

- Date: 2026-08-21
- Profile replacements: **203**, strict profile audit passed
- install1 audit: **493 / 493 entries**
- install2 audit: **1,805 / 1,805 entries**
- Promoted A21 descriptor indices: `[8, 10, 11, 19, 22, 40, 42, 46, 48, 49, 54, 56, 57, 58, 66, 69, 70, 75, 78, 81, 82]`
- Added raw mip-chain bytes: **608,288**
- A21 XPP size: **12,333,788 bytes**
- install1 PSARC size: **289,428,595 bytes**
- Runtime result: foreground Steam Game Mode crossed the logo/opening route and reached the controllable rooftop tutorial
- Scope: **startup-path observed pass only; scene coverage pending**

![A21x21 foreground gameplay proof](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260821-a21-21x2-foreground-gameplay.png)

Foreground screenshot: **1,924,701 bytes**, SHA-256 `e21e5baa786abbbe4dff21934f856ed76576518ed5c3aeb6a507c711b9c80ca4`

![RPCS3 A21x21 rooftop screenshot](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260821-a21-21x2-rpcs3-gameplay.png)

RPCS3 screenshot: **1,235,533 bytes**, SHA-256 `15fc4a7adde108232aca569c85022e4fdf955d2ebde3116db9771da825dcfe37`

### Six-sample rooftop metrics

| Metric | Observed range |
|---|---:|
| Process CPU | **469–478%** |
| RSS | **1,722,232–1,724,456 KiB** |
| GPU busy | **100% in all six samples** |
| RPCS3 title FPS | **29.79–32.59** |

- [Compressed RPCS3 log](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260821-a21-21x2-rpcs3.log.gz): **361,770 bytes**, SHA-256 `7ae7f2c74c480c9e9995c6a4e3d3df3f45956dcd8abb81a03c99b89ceb0036bd`
- [Metrics CSV](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260821-a21-21x2-metrics.csv): **345 bytes**, SHA-256 `a0a2411395edd3221195deff9a8ec614e1847ecd0df04357a23bba76c891c2f1`

### RR — Really Readable rundown

- **What happened:** the audited 21-record profile reached the rooftop and produced a short six-sample resource record.
- **What it means:** this package works along the route that was tested. It does **not** prove all 21 textures were requested, rendered, or safe everywhere in the game.
- **Why:** CPU percent can exceed 100% because RPCS3 uses multiple threads; RSS is the process's resident memory; GPU busy shows the graphics processor was occupied; title FPS is RPCS3's sampled guest-frame counter. These measurements describe this observed scene, not universal profile safety.
- **What the next test proves:** selecting a retail identity already observed in the scene, then requiring the changed candidate identity to appear, proves real use; the 42-record stall remains separate startup allocation/load evidence.

### What the two contact sheets show

The passing A21x21 set is visually dominated by signage/lettering, storefront and prop atlases, framed/window textures, and interior sheets:

![Contact sheet for the 21-record observed pass](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260821-a21-21x2-pass-contact-sheet.png)

Pass contact sheet: **578,187 bytes**, SHA-256 `b0bb4dacd92870920743081b832cab7a768997f0a2fd043c9e25c2f16fb4b48c`

The extra 21 records present in failing A21x42 include several purple normal maps plus broad wall, floor, door, and other environment surfaces:

![Contact sheet for the failing 42-minus-21 delta](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260821-a21-42-minus-21-contact-sheet.png)

42-minus-21 contact sheet: **632,044 bytes**, SHA-256 `70c63cf722dda3dd77eb9c5b7955576f8cf6c8223d52cd112d76ba185f7becaa`

That visible difference makes the delta records plausible startup dependencies, not proven culprits. It originally motivated another count split; the later focused observer result supersedes that plan. Do not split by count alone. Select only a record whose retail runtime identity is proven in the target scene, then require the candidate identity to appear.

### Corrected startup-path bounds

| Observation | Promoted A21 records | Recorded growth | Result |
|---|---:|---:|---|
| Observed pass | **1** | **+16 XPP bytes** | Rooftop reached |
| Observed pass | **21** | **+608,288 raw chain bytes** | Rooftop reached; textures may not all have been requested |
| Observed fail | **42** | **+2,705,440 raw chain bytes** | Logo stall through six minutes |

These are evidence from one startup path, not universal pass/fail budgets. They can guide preflight warnings, but only runtime identities already proven in a target scene should seed the next candidate. The corrected interpretation remains tracked in [issue #3](https://github.com/deucebucket/infamous-xpp-textures/issues/3#issuecomment-5368928300).

## Format findings

### RR — Really Readable rundown

- **What happened:** the working writer learned the exact relationship among XPP headers, texture descriptors, mip chains, chunks, segments, and the surrounding PSARC.
- **What it means:** edited PNG images can be returned to the format the unmodified game already reads.
- **Why:** an **XPP descriptor** is a texture's instruction card; its offsets are relative to the XPP payload, not the start of the file. A **PSARC manifest** and entry table tell the game which packaged file to open. Every linked size, offset, mip count, and lookup value must still agree after a resize.
- **What the next test proves:** targeted runtime subsets now test requested-texture identity and use while the established layout checks continue ruling out malformed packages.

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
- **What the next test proves:** using the workflow with any new replacement set proves that its candidate archives came from the protected sources, contain only the intended byte changes, and are ready for the separate validation and foreground gameplay gates.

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

## Merged xpp-tool 1.4.0 strict validator

[Issue #6](https://github.com/deucebucket/infamous-xpp-textures/issues/6) is closed through merged [PR #7](https://github.com/deucebucket/infamous-xpp-textures/pull/7), merge commit [`b9ea2eda2aae8b851949cf8caecc63b9389732ce`](https://github.com/deucebucket/infamous-xpp-textures/commit/b9ea2eda2aae8b851949cf8caecc63b9389732ce).

### RR — Really Readable rundown

- **What happened:** version 1.4.0 adds a strict XPP validator and a whole-profile preflight before either PSARC is built.
- **What it means:** every texture descriptor must be understood and internally consistent; malformed, skipped, overlapping, out-of-bounds, truncated, or retail-incompatible records now stop the build instead of becoming a warning that could be missed.
- **Why:** structural correctness and runtime safety are different. The validator proves that metadata, mip chains, heap layout, and retail comparison are sound, while startup-path bounds report only what was observed when the game actually ran.
- **What the next test proves:** preflighting a scene-proven retail/candidate pair proves structural validity and exact growth; the focused runtime trace then proves whether the changed candidate bytes actually reach the scene.

### What is checked

- every descriptor is parsed instead of silently skipped;
- the explicit and embedded mip counts agree;
- texel-heap ownership, chain boundaries, gaps, overlaps, and file bounds are valid;
- candidate descriptor count, texture format, face count, and other retail-comparison requirements remain compatible;
- promoted record indexes, dimensions, mip counts, raw chain growth, 128-byte-padded growth, and package growth are reported;
- `profile-validate` routes and checks the complete replacement set and can emit machine-readable JSON;
- optional known pass/fail observations remain labeled **startup-path only**;
- `--fail-on-budget` exits nonzero at a configured observed failure bound, and `profile-build` uses the same strict preflight before creating either PSARC.

Example single-package validation:

```console
xpp-tool validate \
  --retail ./workspace/xpp/install1/textures/A21.xpp \
  --candidate ./replacements/A21.xpp \
  --known-startup-pass-extra 608288 \
  --known-startup-fail-extra 2705440
```

Example full-profile JSON preflight:

```console
xpp-tool profile-validate \
  --install1 ./retail/install1/infamous1.psarc_s \
  --install2 ./retail/install2/infamous2.psarc_s \
  --xpp-dir ./replacements \
  --json
```

The full real **203-replacement A21x21 profile** passes strict preflight. The validator reports its **21 promoted records** and **+608,288 raw chain bytes**. The A21x42 candidate reports **42 promoted records** and **+2,705,440 raw chain bytes**; `--fail-on-budget` exits `2` at the configured observed startup-fail bound. **24 tests pass.** `if1-tex` remains a compatible alias, and no game data is included in the source repository.

## Merged xpp-tool 1.5.0 runtime identity index

[Issue #8](https://github.com/deucebucket/infamous-xpp-textures/issues/8) is closed through merged [PR #10](https://github.com/deucebucket/infamous-xpp-textures/pull/10), merge commit [`17c9477d6ceb0207930434e6842e8cd5dcbe6d35`](https://github.com/deucebucket/infamous-xpp-textures/commit/17c9477d6ceb0207930434e6842e8cd5dcbe6d35). The source commit is [`9fbfb28b3ad236a1799eea9de960041ef487d072`](https://github.com/deucebucket/infamous-xpp-textures/commit/9fbfb28b3ad236a1799eea9de960041ef487d072).

### RR — Really Readable rundown

- **What happened:** `runtime-index` now turns a strictly validated XPP into deterministic JSON plus a plain SHA-256 allowlist covering full descriptors, individual faces, individual mips, and every leading mip prefix.
- **What it means:** a small focused runtime log can answer whether exact encoded bytes reached the observed GPU-upload boundary, without distributing the texture payload itself.
- **Why:** RPCS3's BCn upload path can omit the smallest sub-4×4 tail mips. A 512×512 DXT1 record stores **10 mips / 174,776 bytes** in XPP, while the runtime upload can contain **8 mips / 174,760 bytes**. The missing 16 bytes are the final 2×2 and 1×1 DXT1 blocks, so the leading-prefix hash is the identity that actually appears.
- **What the next test proves:** indexing a scene-proven retail record and its candidate makes candidate-hash appearance a required runtime gate instead of inferring use from a successful boot.

Example:

```console
xpp-tool runtime-index \
  --xpp ./replacements/male_base_Zeke.xpp \
  --label Zeke-candidate \
  --json-out ./trace/Zeke.json \
  --allowlist-out ./trace/Zeke.sha256
```

The JSON includes descriptor index, dimensions, format, face, mip, byte count, full SHA-256, source SHA-256, and the limit of what a miss proves. Output order and allowlist order are deterministic. **27 game-data-free tests pass.** No retail archive, texture payload, generated runtime index, or observer allowlist is committed or distributed as a mod payload.

## Zeke commonality and next runtime-proven canary

- Retail `male_base_Zeke.xpp`: **31 descriptors**
- Focused rooftop trace: **30 unique exact retail-Zeke matches**
- Enhanced 1×: structurally valid; changes encoded payloads for the same **22 / 31 descriptors**
- True 2×: structurally valid; changes the same **22 / 31 descriptors** and adds **7,806,976 texture-chain bytes**
- Old 4× file: rejected; descriptor 1 has **11 explicit mips versus 9 embedded mips**
- Tracking: [issue #11 — Build a runtime-proven Zeke texture canary](https://github.com/deucebucket/infamous-xpp-textures/issues/11)

The invalid old 4× file at `/home/deck/infamous-hd/xpp-hd/male_base_Zeke.xpp` demonstrates the validator's benefit: a stale embedded mip count is caught before the package reaches a PSARC or runtime test.

### RR — Really Readable rundown

- **What happened:** Zeke provides 30 exact rooftop identities, and both valid enhancement families change the same 22 descriptor payloads. The old 4× artifact fails metadata consistency before launch.
- **What it means:** Zeke is a stronger controlled canary than the unobserved A21 descriptor because the target scene already proves most retail Zeke texture identities reach the upload boundary.
- **Why:** a **descriptor** is the texture's instruction record. Its two mip-count fields, dimensions, format, heap range, and encoded bytes must agree. Runtime matching then answers the separate question of whether the scene actually reached those bytes.
- **What the next test proves:** choose one changed Zeke descriptor with a known retail rooftop hash, build the smallest valid candidate, and require its candidate prefix hash plus a matched screenshot before expanding the set.

## Rigged-character research scope — implementation pending

[Issue #9](https://github.com/deucebucket/infamous-xpp-textures/issues/9) defines a read-only-first path for character hierarchy, skeleton, skin weights, vertex/index streams, bone palettes, material slots, texture references, and bounds. It also covers compatibility reporting for owned external exports, including Fallout 76 assets. No importer has been implemented.

### RR — Really Readable rundown

- **What happened:** the repository now has a strict research contract for rigged character conversion, separate from the working texture path.
- **What it means:** a model is not “just textures.” It is geometry tied to a skeleton through skin weights and bone palettes, with materials pointing at textures.
- **Why:** a template-based importer can only be safe after the retail hierarchy and streams are understood and a retail export/import round trip preserves their meaning. Pointers, stream widths, index ranges, bone references, palettes, and bounds all need fail-closed validation.
- **What the next test proves:** a deterministic read-only retail inventory and semantic round trip prove the target template before any owned external mesh is mapped into it.

## Tooling proof

Current package version: `1.5.0`; runtime-index merge: [`17c9477d6ceb0207930434e6842e8cd5dcbe6d35`](https://github.com/deucebucket/infamous-xpp-textures/commit/17c9477d6ceb0207930434e6842e8cd5dcbe6d35)

| Check | Result |
|---|---:|
| Automated tests | **27 passed** |
| Retail source packages processed | **204** |
| Retained derived outputs checked | **408** (204 1× + 204 2×) |
| Retained derived outputs byte-identical | **408 / 408** |
| Decompressed entries in a real rebuilt install PSARC | **493 / 493 byte-identical** to the retained comparison archive |
| Zero-replacement runtime control | Opening comic reached |
| Safe enhanced-1× runtime control | Controllable rooftop gameplay reached |

[PR #2](https://github.com/deucebucket/infamous-xpp-textures/pull/2) merged the payload-relative writer correction, lossless scale derivation, selective profile controls, PSARC rebuilding, and tests. [Issue #1](https://github.com/deucebucket/infamous-xpp-textures/issues/1) closed the structural tool contract. [PR #5](https://github.com/deucebucket/infamous-xpp-textures/pull/5) then merged the audited two-archive profile workflow and closed [issue #4](https://github.com/deucebucket/infamous-xpp-textures/issues/4). [PR #7](https://github.com/deucebucket/infamous-xpp-textures/pull/7) merged strict preflight, JSON reporting, and observed startup-bound policy, closing [issue #6](https://github.com/deucebucket/infamous-xpp-textures/issues/6). [PR #10](https://github.com/deucebucket/infamous-xpp-textures/pull/10) merged deterministic runtime identities and BCn mip-prefix allowlists, closing [issue #8](https://github.com/deucebucket/infamous-xpp-textures/issues/8). The format findings were also merged into the separate decomp documentation through [PR #597](https://github.com/deucebucket/infamous-decomp/pull/597), closing [issue #576](https://github.com/deucebucket/infamous-decomp/issues/576).

### RR — Really Readable rundown

- **What happened:** automated tests, hundreds of byte comparisons, complete archive audits, runtime hash identities, and foreground game runs check different layers of the workflow.
- **What it means:** “the tool made a file” is not enough proof; structure, unchanged content, startup acceptance, and exact scene use are checked separately.
- **Why:** a file SHA-256 proves one exact artifact, a 493/493 audit proves every archive entry, and a runtime mip-prefix match connects encoded texture bytes to an observed upload. These proofs catch different mistakes.
- **What the next test proves:** the Zeke canary can reuse all structural and archive gates, then add the missing requirement that candidate hashes appear in the claimed scene.

## Profile and experiment matrix

| Profile | install1 size | install2 size | Result | Decision |
|---|---:|---:|---|---|
| Retail | 290,273,263 | 688,075,775 | Reaches rooftop gameplay | Protected control |
| Zero repack | rebuilt retail content | rebuilt retail content | Reaches opening comic | Archive-writer control passed |
| **Safe 1×** | **289,023,793** | **682,643,678** | **Reaches rooftop gameplay** | **Current reproducible profile** |
| **A21 one-record 2×** | **289,023,811** | **682,643,678** | Reaches rooftop; promoted descriptor 19 had zero exact focused-trace hits | **Startup compatibility only** |
| **A21 21-record 2×** | **289,428,595** | **682,643,678** | Reaches rooftop; promoted-record scene coverage not established | **Startup compatibility only** |
| A21 42-record 2× | 290,838,405 | 682,643,678 | 42 lowest-added-memory records; logo stall through 6:00 | Startup allocation/load failure |
| Genesis 2× | 301,122,672 | 682,643,678 | Whole `A21.xpp` true 2×; logo stall through 6:00 | Rejected; allocation/load failure |
| Previous hybrid | 305,079,063 | 715,722,022 | Stalls after opening | Rejected as gameplay profile |
| Zeke 2× | 305,465,051 | 687,134,369 | Stalls after opening | Rejected |
| Global 2× corpus | package set retained | package set retained | Exceeds practical resident budget | Research artifact only |

Archive byte size is not a direct measure of resident texture memory because compression differs. Runtime boundary tests determine whether a profile is accepted.

### RR — Really Readable rundown

- **What happened:** the matrix now separates profiles that boot, profiles that fail during startup, and textures actually observed in the claimed scene.
- **What it means:** safe 1× remains the general control; A21x21 passed startup, A21x42 failed startup, and neither result proves an individual promoted A21 texture rendered.
- **Why:** compressed PSARC size is storage size, **resident memory** applies after loading, and a runtime hash match is exact scene evidence. These are related but different measurements.
- **What the next test proves:** a runtime-proven Zeke candidate can connect one changed descriptor to both a successful load and an exact GPU-visible identity.

### Revised true-2× conclusion

Earlier mixed-profile testing suggested the corrected Zeke package could reach gameplay. The controlled sequence—retail, zero repack, minimal Zeke 2×, previous hybrid, safe 1×, Genesis2x, `a21one2x`, A21x42, A21x21, and the focused observer run—separates format acceptance, startup allocation/load behavior, and actual scene use. The current evidence supports a startup-path pass/fail distinction, not a universal record-count or byte threshold. Promoted A21 descriptor 19 was not observed in the focused rooftop trace.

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

- **What happened:** the observer proved that promoted A21 descriptor 19 did not produce an exact upload hit in the focused rooftop run, while 30/31 retail Zeke descriptors supplied unique exact matches.
- **What it means:** stop count-only A21 bisection. The next candidate must begin with a retail texture identity already proven in the scene.
- **Why:** a successful boot cannot prove an unrequested texture is safe or visually improved. Exact candidate-hash appearance ties the changed bytes to the claimed scene.
- **What the next test proves:** the smallest runtime-proven Zeke candidate can show whether one changed, actually used texture survives load, appears at upload, and renders correctly.

1. Preserve `safe` as the known-good enhanced-1× profile and keep the separate retail launcher protected.
2. Pause count-only A21 bisection as recorded in [issue #3](https://github.com/deucebucket/infamous-xpp-textures/issues/3#issuecomment-5368928300).
3. In [issue #11](https://github.com/deucebucket/infamous-xpp-textures/issues/11), choose one changed Zeke descriptor whose retail mip-prefix hash is already observed on the rooftop.
4. Generate retail and candidate identities with `xpp-tool runtime-index`; do not commit or distribute the game-derived JSON or allowlist.
5. Require strict validation, complete PSARC audit, foreground gameplay, the candidate rather than retail runtime hash, a matched screenshot, focused log, and metrics.
6. Stop at the first load failure, visual defect, missing candidate identity, or memory regression; expand only after the one-record proof passes.
7. Keep rigged-model work in [issue #9](https://github.com/deucebucket/infamous-xpp-textures/issues/9) read-only until retail semantic and round-trip gates pass.

## Dev-log update standard

Each material profile test should add its date, exact package selection, manifest hashes, PSARC sizes/hashes, foreground screenshot, runtime boundary reached, short matched performance sample, exact scene-identity result, and keep/reject decision. Structural validity, startup compatibility, and proven scene use are separate claims and must be reported separately. Game-derived JSON indexes and allowlists remain local evidence, not distributed payloads.

Every new major result must also include an `RR — Really Readable rundown` answering what happened, what it means, why, and what the next test proves before the exact technical evidence.
