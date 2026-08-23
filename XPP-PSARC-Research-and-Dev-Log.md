# inFAMOUS 1 XPP / PSARC Research and Dev Log

Last updated: **2026-08-23, 1:22:30 PM CDT (America/Chicago)**

## Live progress — first strict five-component Zeke assembly

Entry time: **2026-08-23, 1:06:05 PM CDT (America/Chicago)**. Public [issue #106](https://github.com/deucebucket/infamous-xpp-textures/issues/106) is open. The permanent source implementation, review, PR, and release remain in progress; this image is published immediately because render publication is not a release gate.

### Immediate visual correction — the two hair spots are gone

Correction time: **2026-08-23, 1:22:30 PM CDT (America/Chicago)**. User review correctly found two flesh-colored patches inside the otherwise brown hair. The strict audit contains exactly the corresponding **four unresolved triangles in two connected regions (3 + 1)**. A new permanent selective-preview path now changes only record **533752**'s unresolved primitive to that record's single admitted `Zeke_Hair` material; it does not repaint any other component.

![Clean-hair selective preview at -58 degrees](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-page2-five-component-hair-preview-unlit-neg58.png)

![Clean-hair selective preview at 35 degrees](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-page2-five-component-hair-preview-unlit-035.png)

![Clean-hair selective preview at 145 degrees](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-page2-five-component-hair-preview-unlit-145.png)

**RR — Really Readable rundown:** the user was right—those were two tiny bad-looking presentation spots in the hair. They were not holes; they were four complete mesh faces painted with the diagnostic peach material because no captured draw had formally assigned them. Every one of their eight vertices is shared with surrounding proved hair, the source record is explicitly `Zeke_Hair`, and its only admitted display pair is `Zeke_Hair_C/N`. The clean preview therefore applies that hair material only to those four faces. It looks correct from all three angles, while the receipt continues to say **290/294 runtime-proved, four preview-filled**. The strict images remain below so the clean picture can never overwrite the evidence.

- Selective-preview GLB A/B: **2,081,628 bytes**, SHA-256 `abac165ee1d4f8e356964e91d22935cad67fe03b91f0aed3ec5c942dbea700d6`.
- Selective-preview receipt A/B: SHA-256 `fd1232aa811aee2d9f744320e0d81f65cb9e35c0464fc66d0f59833f4c4425d5`.
- Receipt declares `preview_extrapolated_record_offsets=[533752]`, **4** extrapolated triangle occurrences, and `preview_is_runtime_material_proof=false`. Strict assembly counts remain **1,147 proved / 879 unresolved** across all components.
- Blender 5.2.0 renders use imported unlit base color and zero light-energy scale. -58°: **1,781,599 bytes**, SHA-256 `fe25f64e6127a2bfe421b982397fecde9529d36e7c48fe50dd2c125dc6740ac6`; 35°: **1,670,644 bytes**, `10ea2075d9d372d64142ed41f40ca023e7355278d21f0cdd49058e3017e57dca`; 145°: **1,707,758 bytes**, `02e1913b575696cfe368ed0ca81e142dad08196d9c71f7b364adaabeb8493f81`.
- Visual result: no peach face remains inside the hair from these three views; matte/even-brown appearance is unchanged. Peach on the head, jacket, packs, or missing components remains visible and was not guessed away.
- Source issue #106 is still open and no PR/release is claimed at this checkpoint. The strict default remains unchanged; the selective preview is opt-in and checksum-pinned.

![Five exact page-two Zeke components with proved retail base color and peach unresolved faces](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-page2-five-component-strict-unlit-neg58.png)

![Reverse angle of the same five-component strict assembly](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-page2-five-component-strict-unlit-035.png)

![Opposite side of the same five-component strict assembly](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-page2-five-component-strict-unlit-145.png)

### RR — Really Readable rundown

- **What happened:** five checksum-pinned material GLBs from the same runtime page—hair, main jacket, packs, head, and small jacket detail—were combined into one editable GLB. Each source export had been centered separately for inspection. The assembler restores their relative offsets from the exact recorded centers and performs no hand alignment.
- **What it means:** the components now visibly meet in one recognizable Zeke pose instead of floating as five separately centered pieces. This is the first useful strict multi-component placement image, not a complete character.
- **What the peach areas mean:** they are complete mesh faces with no proved material assignment in the admitted runtime draws. The strict control still shows the two tiny 3 + 1 hair patches. The clean preview above fills only those hair faces and labels the extrapolation instead of pretending runtime proof increased.
- **Why the proof remains narrow:** the captured position attribute is still a diagnostic hypothesis. Exact recenter reversal proves internal consistency of these five reports; it does not prove original object/world-space semantics, skeleton attachment, or that every needed source component has been found.
- **What happens next:** finish the source issue/PR/release, publish every additional angle as it is rendered, then close material gaps from genuinely different runtime pass/state evidence and add missing components without repeating already completed work.

### Exact first-render receipt

- Deterministic normal/reversed-input A/B assembly: **5 components / 1,434 vertices / 2,026 retail triangle occurrences**.
- Material split: **1,147 proved / 879 unresolved** triangle occurrences across all five components.
- Editable GLB: **2,081,256 bytes**, SHA-256 `afb6eb3221367bc95275a812d6fa52cd6741f3efb78462a1a808c6151f248c1a`.
- Payload-free receipt: SHA-256 `d143c366c62e97e06d3e3a45291c4a1bf1ecc33acfc12d36da3da9ba3d79a2ee`.
- Render: Blender **5.2.0 LTS**, maintained decomp renderer revision `104df7b84bfc5bbf959dd21664a6a7805e487bce`, script SHA-256 `a96cdbe8a93139bb83c4c93fa30f75bd011f1299518fbad993eb16d94b90cae5`, 1600×1200 at -58 degrees, unlit imported base color, light-energy scale 0.
- PNG: **1,781,572 bytes**, SHA-256 `525f188102c94c702a4f393769d866d176f5c7dd69e12cde064656e5051428aa`.
- Immediate 35-degree PNG: **1,672,077 bytes**, SHA-256 `18674fec5a2d3d4fbad69c0ef8a654a57f57bc28b861350641d4ced2289f6fed`. This angle exposes the large still-unresolved clothing/skin regions rather than hiding them behind the proved front surfaces.
- Immediate 145-degree PNG: **1,707,613 bytes**, SHA-256 `89dbf08d54932ea0f5a4def799732f56c7a3cf5c347273b82158c291523776b0`. The opposite side confirms the same pieces remain coherently placed while exposing a different unresolved-face distribution.
- The assembler rejected the first real run before writing output because older strict exports use the maintained `runtime-observed exact triangle subset` label. Support was widened only to that exact exporter-owned role. That intermediate checkpoint passed **12 focused / 290 full** tests; selective-preview coverage has since expanded the suite and final release totals will be recorded after review.

### Hard boundary

This intermediate image proves deterministic same-page relative placement and preserved imported material resources. The clean-hair variant is a truthful visual preview, not new runtime material evidence. It does not prove a complete body, feet, eyes, teeth, glasses, book, every clothing/state part, complete material ownership, retail normals/tangents, bones/weights, authored PBR, 4× textures, RPCS3 replacement/repack, or native-decomp import. The immutable NPUA reference, RPCS3 runtime/profiles, shadPS4, and Second Son decomp were untouched.

## Released xpp-tool 2.41.0 — cross-page poses stay one source component

Release time: **2026-08-23, 12:41:23 PM CDT (America/Chicago)**. Public [issue #104](https://github.com/deucebucket/infamous-xpp-textures/issues/104) is closed completed through [self-reviewed](https://github.com/deucebucket/infamous-xpp-textures/pull/105#pullrequestreview-5002976781), merged [PR #105](https://github.com/deucebucket/infamous-xpp-textures/pull/105). Feature [`7fd9393d`](https://github.com/deucebucket/infamous-xpp-textures/commit/7fd9393d65a3ce3438c687af15ddf8f2b00cf416) merged as [`df2824bd`](https://github.com/deucebucket/infamous-xpp-textures/commit/df2824bd9b3bc44e70e3d4746d74ace7505b7839); the topic branch is pruned locally and remotely. Parent receipts are preserved on [material/PBR issue #37](https://github.com/deucebucket/infamous-xpp-textures/issues/37#issuecomment-5387513704) and [assembly issue #36](https://github.com/deucebucket/infamous-xpp-textures/issues/36#issuecomment-5387513773).

![Canonical installed-wheel 290/294 matte Zeke hair audit](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-hair-material-290-strict-unlit-neg58.png)

![Five-page 212/404 Zeke head material audit](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-head-material-212-strict-unlit-neg58.png)

### RR — Really Readable rundown

- **What happened:** page one and page two contain observations of the same exact retail Zeke head record, but their position payloads describe different poses. The old v1 ledger includes runtime page in the component ID. Keeping both observations there would make one source head look like two inventory items; dropping either would lose useful pose evidence.
- **What changed:** the new explicit v2 mode gives the exact retail record one source-component ID and keeps every runtime page, event, draw, render, and position-payload hash beneath it. The canonical inventory remains **five source components** while retaining **six material observations and eight published renders**.
- **What the pictures mean:** the hair image is the approved canonical appearance—matte brown, evenly lit, no plastic shine, patchiness, or split-tone lighting—but it remains **290 / 294** material-proved. The separate head is **212 / 404**. Neither picture is full Zeke, and this ledger release created no new render to withhold.
- **Why the grouping is safe:** it is not based on the word “Zeke” or visual similarity. XPP byte size/hash, source record offset, vertex count, retail triangle/index identity, and exact UV offset/payload must all agree. Position payloads may differ only because each one remains preserved as a distinct pose observation. A visual receipt is rejected unless its exact page+record was admitted.
- **What happens next:** use v2 for the all-item inventory so already-complete components are not repeated and alternate states are not lost. Continue finding the final four hair assignments, remaining head/body/clothing/accessory records, exact assembly, rig/skin, 4x maps, authored PBR, RPCS3 repack/replacement proof, and native-decomp import as independent gates.

### Exact canonical ledger proof

- Tool: permanent `xpp-tool.character-component-ledger.v2`, selected only with `--group-cross-page-source-records`. The default command remains v1.
- Canonical v2 result: **5 source components / 6 material observations / 8 published render receipts / 1 accepted visual baseline**.
- Hair record 533752: runtime page 2, **290 / 294**, three retained render receipts.
- Head record 536280: runtime pages **1 and 2**, page-two **174 / 404** plus page-one **212 / 404**, two distinct position-payload identities, and two retained render receipts under one source-component ID.
- Jacket record 534628: **492 / 1,002**. Packs record 535048: **167 / 302**. Jacket-detail record 536488 remains complete at **24 / 24**.
- Normal and reversed real inputs produce identical **38,655-byte** v2 ledgers, SHA-256 `2f74d3e4db3d51256053c39626ceea1a1fb1c5f9375b7bbd63e6b17552cd1c40`.
- The extended visual-receipt manifest is **5,004 bytes**, SHA-256 `bd3440b805679e32b0637a438e366b1cca8bccd3c59001946e1a08282eba2957`.
- A real default-v1 compatibility run remains byte-identical to the released 2.36 ledger: **30,923 bytes**, SHA-256 `e61a78fbdc80cecaa97984cbc0cca3bd9a53df075134b0afbd7b5bba79a9553c`.
- Occupied-output validation rejected and preserved the target byte-for-byte. Vertex, retail-index, UV, unknown-render-page, malformed-mode, duplicate-input, hash, and bound drift all fail closed.

### Release and verification receipts

- Source hashes: component ledger `07e6590ed75cb9f7d01f8671d7f096f0e449bc4a61b4b5bf70ed8e32ab932de7`; CLI `ad5d622e55456b31c0d64b4960cebb1bdd9f347c9747913c22061007840cb24c`; focused tests `85915cc05fab538e1474256594fe4a89804e4d704e44e4114b8ce70a006ee59c`.
- Verification: **286 tests** pass; Ruff format/check, Python compilation, diff validation, and attribution scan pass.
- Reproducible package: two builds with `SOURCE_DATE_EPOCH=1787506200` plus the exact committed-tree rebuild are byte-identical at **257,033 bytes**, SHA-256 `880a589aa9b67b165e3b16eccb8a671763fd89febb4023460e7e869c65cbb82d`.
- A fresh isolated environment installed that wheel and reproduced the exact v2 ledger and exact v1 compatibility ledger byte-for-byte.

### Hard boundary

This release fixes inventory identity and pose retention. It does not align hair/head/body parts, fill any material-unproved face, recover original normals or tangents, recover bones/weights, create 4x textures or authored PBR, repack an RPCS3 mod, prove foreground replacement, or import a character into the native decomp. Full-character, RPCS3-round-trip, and native-import completion remain explicitly false. The immutable offline NPUA reference, RPCS3 profiles, emulator runtime, shadPS4, and Second Son decomp were untouched.

## Released xpp-tool 2.40.0 — five-page Zeke head union reaches 212/404

Release time: **2026-08-23, 12:22:37 PM CDT (America/Chicago)**. Public [issue #102](https://github.com/deucebucket/infamous-xpp-textures/issues/102) is closed completed through reviewed, merged [PR #103](https://github.com/deucebucket/infamous-xpp-textures/pull/103). Feature `af75f97a`, review correction `e950a729`, and final receipt `1795cac9` merged as [`85e4dd89`](https://github.com/deucebucket/infamous-xpp-textures/commit/85e4dd8976e94a8cbe02d65deeffdafd1952ec48); the topic branch is pruned locally and remotely.

The exact release receipt is also preserved on parent [issue #37](https://github.com/deucebucket/infamous-xpp-textures/issues/37#issuecomment-5387361926).

![Strict five-page Zeke head material audit with proved texture and unresolved peach faces](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-head-material-212-strict-unlit-neg58.png)

### RR — Really Readable rundown

- **What this is:** one complete **277-vertex / 404-triangle** retail Zeke head/skin mesh. Five exact runtime observations now prove the retail display material on **212** triangle occurrences; **192** remain peach and explicitly unassigned.
- **Why it looks like a partial head:** this XPP record is a component, not all of Zeke. Hair, eyes, teeth, glasses, clothing, and body live in other component records. Within this record, the peach faces are present geometry whose material ownership is still unproved—not holes.
- **What improved:** page one contributes 154 faces; page two adds 31; page three adds 15; page four adds 8; page five adds 4. The prior published three-page result was 200/404, so the sealed page-four and page-five captures supply **12** additional proved assignments.
- **Why this image was already here:** every truthful render is published when created instead of waiting on source release. This 1600×1200 matte/unlit audit went live while issue #102 was open and now remains the exact released component receipt.
- **What happens next:** preserve this exact head receipt in the canonical component ledger while genuinely different runtime states close the remaining 192 assignments. Hair, eyes, teeth, glasses, body, rigging, 4x/PBR, and mod round-trip work continue independently; none blocks publication of the others.

### Exact evidence and released repair state

- Page-four lineage A/B: **8,448 bytes**, SHA-256 `b65dcdc9d2fe251d04ad1f914d4d9459b9e8a6bbf3ecc7a010de55faf4607d0d`.
- Page-five lineage A/B: **8,447 bytes**, SHA-256 `4ac21e3a66be517866eab3ab15a48e27827d648c1808df978117b94aab8b6484`.
- Page-four strict material GLB A/B: **493,960 bytes**, SHA-256 `137c27a39bb0ba01a915efebc3ec05fe64945473a1b74bf294dec6b7a5aa2659`; report **5,920 bytes**, `c3ddfbc03f9469357be294f9b32a1d15cc583688d3de006cc50f1fb881478e38`.
- Page-five strict material GLB A/B: **493,956 bytes**, SHA-256 `897764985cf131e89853bd7dd7478e5bc5cb2bdc2812fc7114fb283ab6738990`; report **5,917 bytes**, `f99f91d277f0cd17bb2eedc04d5b50cc8afcf71cdb5d8b228ec37392874a54d3`.
- Five-page coverage receipt: **7,365 bytes**, SHA-256 `f9059ed8577d63b672bec67d43b4f609424b6f6e3146385862c05b1d3b0f16f7`; covered multiset `272f6d1fb550239459fa3b42a051349e301c260350cfcabf22abff9a83e94c87`; unresolved multiset `a950fbb41ea7ba35abf2a25e6e1a081c44279c535df6a96a35e59c9b30f3b88a`.
- Repaired source-environment A/B and isolated installed-wheel export: GLB **493,956 bytes**, SHA-256 `59d7e3b477bc5f2c28fc935874d52d39b33e2d182cd1af90544aaa73bb05131f`; report **6,574 bytes**, `2bf265a8e9684c39a09afc035725029aa33cb50465ff62c92c76e6bf4f080978`. Every output is byte-identical.
- Immediate Blender 5.2.0 audit: **1,671,003 bytes**, SHA-256 `66c2092628b912972adbfda2cae6271871a138e230988f920b0f9daf6028d68f`; 1600×1200, -58 degrees, `--unlit-base-color`, studio-light scale 0.
- Verification: focused exporter/coverage tests **25/25**; full suite **284/284**; changed-file Ruff format/check, Python compilation, and diff validation pass.
- Reproducible release: two pinned-epoch builds plus a final exact-commit rebuild are byte-identical at **255,656 bytes**, SHA-256 `98713fd06510f095321be72ae6acc100cc565a1e9fa605ce254e02afec1d5306`. A fresh environment installed 2.40.0 and reproduced the exact five-observation GLB/report.
- [Self-review](https://github.com/deucebucket/infamous-xpp-textures/pull/103#pullrequestreview-5002940687) rechecked the display/unassigned invariants and found one documentation problem: the first draft repeated the wheel hash inside README package metadata. Commit `e950a729` removed that self-referential claim before merge; CHANGELOG and TOOL-INVENTORY keep the external artifact receipt.

### The bug and hard boundary

The union correctly separates the two display-assigned maps (`C/N`) from the complete compatible shader-bound set (`A/C/N/S`). The old exporter incorrectly compared all four anchor maps against the two-name display set and failed closed with `material coverage union component drifted from the export`. Version 2.40 validates the display set against `C/N`, independently checks the bounded, unique, sorted compatible full-range set, embeds all four retail maps, and keeps `A/S` explicitly unassigned instead of inventing PBR roles. Missing, incomplete, duplicate, unsorted, or incompatible lists still fail closed.

This render proves one diagnostic head component with exact UV and retail display material coverage on 212 faces. It does not prove the remaining 192 face assignments, complete Zeke assembly, hair/head alignment, original normals/tangents, eyes/teeth/glasses, rigging, 4x maps, authored PBR, RPCS3 repack/replacement gameplay, or native-decomp import. No emulator was launched and no protected profile or NPUA reference changed.

## Released xpp-tool 2.39.0 — opening animation advances Zeke hair to 290/294

Entry time: **2026-08-23, 11:42:28 AM CDT (America/Chicago)** — public [issue #100](https://github.com/deucebucket/infamous-xpp-textures/issues/100) closed completed through reviewed, merged [PR #101](https://github.com/deucebucket/infamous-xpp-textures/pull/101). Feature `4695c6f7` plus self-review correction `52f11ece` merged as [`0633c044`](https://github.com/deucebucket/infamous-xpp-textures/commit/0633c04480623a05955e86e28026e72094d10879); the topic branch is pruned. The bounded foreground capture is tracked separately by private RPCS3 [issue #50](https://github.com/deucebucket/rpcs3-infamous-dev/issues/50), under still-open parent [issue #35](https://github.com/deucebucket/rpcs3-infamous-dev/issues/35).

![Canonical installed-wheel 290/294 matte Zeke hair audit](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-hair-material-290-strict-unlit-neg58.png)

![Foreground Game Mode page-five frame with Zeke in the opening reading/book animation](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-page5-foreground.png)

![Exact RPCS3 capture-complete frame for page five](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-page5-rpcs3-capture-complete.png)

### RR — Really Readable rundown

- **What happened:** the fifth bounded Game Mode capture targeted Zeke's opening reading/book animation instead of repeating the seated rooftop state. Two captured calls bind uniquely to the correct complete retail hair record. Their 274-face selection contains **two material-bound triangle occurrences that no earlier page supplied**.
- **What changed in Blender:** the exact retail hair mesh was already complete at 184 vertices / 294 triangles. The missing work was face-to-material proof, not another side or dimension. The strict editable GLB advances from **288 proved / 6 orange** to **290 proved / 4 orange**. The approved matte, evenly brown hair remains unchanged.
- **Why the tool needed a real extension:** page five binds four named textures, `Zeke_Hair_A/C/N/S`, while the canonical display anchor binds `C/N`. The decoded `C/N` pixels, descriptor identities, dimensions, and runtime prefixes are exact matches. Version 2.39 accepts that safe display subset and records `A/S` only as unassigned evidence. It does not invent PBR.
- **What happens next:** preserve this 290-face component and the locked appearance. Use the deterministic 80-key exclusion only for another genuinely different animation, state, pass, or LOD that can supply one or more of the final four assignments. Continue head/body/feet/rig and repack work independently; none of those gates waits for the last four hair faces.

### Follow-up proof — the final four are 3 + 1 embedded patches

Follow-up time: **2026-08-23, 11:52:08 AM CDT (America/Chicago)**. The released `xpp-tool character-material-gap-locator` revalidated the canonical installed-wheel 290/294 GLB and report in two independent runs. No source change, issue/PR, runtime launch, or new render was required.

- The two reports are byte-identical at **5,018 bytes**, SHA-256 `63fd443ddbae59e422cdcb9a9c0442fb87a481493e57cf3a5696aa7c20cf6757`.
- The four unresolved faces form **2 edge-connected and 2 vertex-connected components**, with triangle counts **3 + 1**.
- They use **8 unique vertices**. All 8 also belong to surrounding proved hair; there are **0 gap-only vertices**.
- Every unresolved face shares both an edge and a vertex with proved hair. The boundary contains **7 shared edges**.
- Together the patches occupy **0.005835053** of diagnostic surface area (**0.5835053%**) and **0.002500851** of UV triangle area (**0.2500851%**).
- The aggregate orientation split is **3 negative-Y / 1 positive-X / 0 degenerate**. Mesh axes are not proved camera directions, so this does not authorize a camera-facing label.
- The report intentionally withholds raw positions, indices, UV rows, payload lists, and paths. It proves topology location and adjacency, not which unobserved runtime state owns either patch.

**RR — Really Readable rundown:** the orange marks are now smaller and more precisely understood. Zeke's complete hair mesh is already present. We are waiting for the game to bind the correct material to one tiny three-triangle patch and one tiny single-triangle patch. Rotating the existing Blender model may show those spots, but only a genuinely different game pass/state/LOD can supply the missing assignment proof. The approved matte render remains the visual baseline and was not delayed for this follow-up.

### Foreground capture proof

- Session: `zeke-hair-opening-20260823-page5`; complete marker **SHA-256 `137f1ae9360554ddc6ba741d87633016fde1b39813fa48e5e48dbf1ff8d76113`**.
- Inputs: 501-row texture allowlist, **32,565 bytes**, SHA-256 `d5aa557786472068f197d84b003a59c1cb8b69bcd54e4c785d97b5090663400d`; exact 64-key starting exclusion, **4,172 bytes**, SHA-256 `28aa7b2fca6c6a1126d16d4145b84993632b265a37b4850afc5908a5146012fb`.
- Capture: **16 draws / 111 payload files / 495,160 payload bytes / 0 write failures**; 28 target uploads; one excluded key observed; shader reference proved; guest memory untouched.
- Foreground composite: **2,265,841 bytes**, SHA-256 `fb0b2f488eaa73b08b4ae79435e4528b5954f988a0207753da8f48fbb55a9a1f`.
- Exact RPCS3 frame: **1,699,762 bytes**, SHA-256 `765887f5eeb047fe34e095152ffd127d7e9d4ce4112932a4fe94b92032333c4a`.
- Descriptive 22-sample trace: **22.328 mean / 22.905 median FPS**, 15.560 minimum, 29.840 maximum; **455.909%** mean process CPU; **1,150,072 KiB** peak RSS; **86.364%** mean coarse GPU-busy sample. Startup and capture overhead are included, so these are reachability diagnostics, not a clean performance baseline.
- RPCS3 stereo audio was active at **48 kHz**. The process was terminated only after the capture sealed and exited promptly. No one-shot marker or RPCS3 process remains from the run. Retail/HD profiles and the immutable offline NPUA reference were untouched.

### Exact source, material, and four-face result

Two independent reductions are byte-identical.

- Fragment-sampler receipt: **17,788 bytes**, SHA-256 `781e6071d0aacecd342aa0c5052948e3e5841743282a707e8c40560b267f528e`; all 16 events statically reference target slots.
- Five-page source census: **162,903 bytes**, SHA-256 `04250d770e0ced6511b29f5a77a5811cf0b122999677c66655e08078b98ce62c`.
- Hair record **533752** remains **184 vertices / 294 triangles**, retail index SHA-256 `231100e4d154ed8a819829aa92586bc506c3a666a154d76298af8b5044a4a6ab`.
- Page-five events 15 and 16 both bind the complete 184-row source range and the same 274-triangle index payload, SHA-256 `85b88826b49de180fc89b3f8f65f0053ccebc0cdbe3aec8671bd98d4a3b0078a`. Event 15 adds exactly **2** occurrences; event 16 adds **0**.
- Covered multiset after page five: SHA-256 `b764039ab74e9b0956d286f1af6cd842c29e79bc0b28b1d46669fb9506ba4f83`. Remaining four-face multiset: SHA-256 `168f12193cccaeb44329ee1f6b9cbbe8e6d702fde3bff89e2d6aa2c0cc2369b7`.
- Four-map page-five material report A/B: **5,902 bytes**, SHA-256 `9ed45c545adb31abd71769fb18210b4b02be0fbcac6ae14171264ab5ceccd947`; its diagnostic GLB A/B is **288,176 bytes**, SHA-256 `a2f2e4967ea07e38affd78f1d9299fd4a0119d984b706619d5ff7f0d8b9efc09`.
- Deterministic continuation manifest A/B: **80 keys / 5,212 bytes**, SHA-256 `31c8fdb9f1b3c052c34f8a3317fbfe787687f07d04635c1de0c8854758126442`.

### xpp-tool 2.39.0 release proof

The permanent `character-material-coverage-union` and `character-material-coverage-export` IDs were extended; no disposable tool or new duplicate ID was created.

- Contract: display-assigned and unassigned suffix lists must be present together, bounded, unique, disjoint, and cover every texture. Shader-bound count drift, a missing/reassigned display anchor, or a conflicting repeated extra texture identity fails closed.
- Display compatibility pins descriptor, name, suffix, dimensions, decoded RGBA, and runtime-prefix identity. Only the generated embedded-PNG container hash is excluded from cross-pass identity; the canonical anchor owns the final embedded display PNG.
- Final installed-wheel A/B, including reverse full-observation order: **290 / 294** across four observations. GLB **179,204 bytes**, SHA-256 `a18546b7dcf6db48e54affa0acdb5c045f074fa369c1e3df8386a321b2e78745`; report **5,430 bytes**, SHA-256 `3cbdff5d85ab857c881e3b9d2bf73fc6ba7fc0addf481ae219be3344c5cd731e`.
- Verification: **279 tests**, Ruff format/check, Python compilation, diff validation, malformed assignment/count/identity rejection, deterministic A/B and input-order proof.
- Reproducible release: two pinned-epoch **254,618-byte** wheels, SHA-256 `c503da8d5e12741b271aa90f2ca286f501de022f18a95c22c8e6f17214a0c0b5`; a fresh isolated install reproduced the exact owned GLB/report.

### Every immediate render, with the canonical one identified

The first source-environment export reached the same 290/294 face set and the same decoded retail images but encoded the generated PNG containers differently. Its immediate Blender audit was published because renders are never withheld:

![First source-environment 290/294 audit](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-hair-material-290-source-env-unlit-neg58.png)

- First audit: **1,753,289 bytes**, SHA-256 `875926f8153084b45b9a63da329809e49d76ded876827802ff405d2d0bd94a0e`.
- Canonical installed-wheel audit shown at the top: **1,753,289 bytes**, SHA-256 `fd4dc943c38f1dd697eddf787c9f8756fe0af8dc48656adecb35cdc930f0f56e`.
- Both use Blender **5.2.0 LTS**, 1600×1200, -58 degrees, unlit base color, and studio-light scale 0. The installed-wheel image is the release receipt. Both visibly preserve the approved matte/even-brown look and mark only the four unresolved faces orange.

### Negative/setup evidence and hard boundary

One arm request contained a mistyped input hash and failed closed before creating a session or marker. One first fragment-sampler call omitted the mandatory v4 exclusion and failed before producing output. Both were corrected using the maintained interfaces; neither contributed model evidence. The first public code draft also said “four additional” faces; self-review corrected it to **two additional / four remaining** in commit `52f11ece` before merge.

This is a complete editable **hair topology with 290 proved face assignments**, not complete Zeke. It does not recover retail normals/tangents, bones, weights, feet, full head/body assembly, 4x textures, authored PBR roles, a replacement/repack round trip in RPCS3, or native-decomp import. Those lanes continue independently, and future renders remain publish-immediately artifacts rather than release gates.

## Released xpp-tool 2.38.0 — the six hair faces are two embedded patches

Entry time: **2026-08-23, 10:54:47 AM CDT (America/Chicago)** — [issue #98](https://github.com/deucebucket/infamous-xpp-textures/issues/98) is closed completed through self-reviewed, merged [PR #99](https://github.com/deucebucket/infamous-xpp-textures/pull/99). Source `2bfc61d5`, self-review hardening `18481074`, and merge [`006b8c25`](https://github.com/deucebucket/infamous-xpp-textures/commit/006b8c25254a82b9b9c0c63b745bd881d8c05756) are on clean, synchronized `main`; the topic branch is pruned locally and remotely.

![Accepted matte Zeke hair baseline with the six unresolved audit faces shown in orange](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-hair-partial-material-288-strict-unlit-neg58.png)

### RR — Really Readable rundown

- **What happened:** the maintained `character-material-gap-locator` revalidated the exact 288/294 strict hair GLB and report, then measured only the six unresolved faces in diagnostic mesh and proved UV space.
- **What it means:** the six faces form **two separate three-triangle patches**. They use **10 unique vertices**, all 10 are also used by surrounding proved hair, and every unresolved face shares an edge with proved hair. Zeke's hair is not missing a detachable chunk, another side, or another dimension. The remaining problem is six embedded material assignments.
- **Why this changes the search:** camera rotation can show the locations from another view, but camera movement alone does not guarantee a new GPU index/material draw. Page four already proved the same rooftop state repeats known hair faces. The next capture should seek a different in-engine animation, material pass, state, or LOD.
- **What happens next:** preserve the approved matte/even-brown visual baseline and use the permanent 64-key exclusion in a genuinely different Zeke state. The first new truthful render is published immediately; no render waits for the runtime issue, release, 360, 4×, or PBR work to finish.

### Exact gap evidence

- Strict material authority: GLB **179,204 bytes**, SHA-256 `f11dc2be73ccba0aaad2576b76ae8e904c7302e8e44f3a6aa18c1cbc81705e3b`; report **5,430 bytes**, SHA-256 `87a41528677928bb555217b6c21916dfef65ea85f81eabbbae91433a357034eb`.
- Component: retail record **533752**, **184 vertices / 294 triangles**; **288 material-proved / 6 unresolved**.
- Connectivity: **2 edge-connected components**, each containing **3 triangles**; **10 unique gap vertices / 10 shared with observed hair / 0 gap-only vertices**.
- Boundary contact: **9 shared boundary edges**; all **6 / 6** unresolved faces share at least one edge and vertex with observed hair.
- Relative size: **0.012627171** diagnostic surface-area fraction (**1.2627171%**) and **0.009167829** UV triangle-area fraction (**0.9167829%**).
- Diagnostic distribution: normalized vertex centroid `[0.579656133, 0.276086997, 0.621271159]`; extent fractions `[0.673230237, 0.592255791, 0.556612605]`. Those broad spans reflect two separated tiny clusters, not one large missing patch.
- UV distribution: normalized centroid `[0.391530098, 0.177946489]`; extent fractions `[0.730116365, 0.42678422]` across both clusters.
- Diagnostic dominant orientations: **3 negative-Y / 3 positive-X / 0 degenerate**. These are mesh-coordinate directions, not proved camera directions.

### Permanent-tool and release proof

- Maintained command: `xpp-tool character-material-gap-locator`; stable inventory ID `xpp-tool.character-material-gap-locator.v1`; compatible `if1-tex` entry point retained.
- Inputs are regular non-symlink files with explicit SHA-256 pins. GLB is capped at **64 MiB**; input report and output at **256 KiB**; vertices and triangles at **1,048,576** each. Output is atomic, new-only, and never overwrites evidence.
- The report withholds raw positions, UV rows, triangle indices, textures, source paths, and payload lists. It emits only deterministic aggregate connectivity, adjacency, bounds, normalized location, area, and orientation evidence.
- Self-review found and fixed a strictness defect before merge: exact `VEC3` float positions, `VEC2` float UVs, scalar unsigned-short indices, declared buffer-view bounds, and nonnegative indices are now mandatory. [The review and correction are recorded here.](https://github.com/deucebucket/infamous-xpp-textures/pull/99#issuecomment-5386904574)
- Verification: **8 focused / 274 full tests**, changed-file Ruff format/check, Python compilation, diff validation, malformed-schema and no-overwrite rejection.
- Source A/B and isolated installed-wheel reports are byte-identical at **5,020 bytes**, SHA-256 `1af28fdb445b9c6f8b75f801f92f9f7023ecadfb787b8120bb9cf0e337d0acab`.
- Two pinned-epoch wheels are byte-identical at **252,423 bytes**, SHA-256 `f4d1d34c8c91541f5837e1a660459f061bf3ae4837882aeaa74650d55e800ba4`; a fresh isolated environment installed 2.38.0, exposed the command, and reproduced the exact owned report.

### Visual and delivery boundary

This locator is an offline evidence tool. It created no GLB or PNG and therefore withheld no image. The accepted matte, evenly brown, no-shine/no-patchiness/no-split-light render above remains the locked regression baseline. Position axes are not proved object/world or camera space, and UV location does not identify which runtime pass owns a face. Complete hair ownership, full Zeke assembly, original normals/tangents, rigging, 4× maps, authored PBR, reverse packing, foreground RPCS3 replacement proof, and native-decomp import remain open.

## Foreground page four — correct hair source, zero new hair faces

Entry time: **2026-08-23, 10:28:07 AM CDT (America/Chicago)** — private runtime [issue #49](https://github.com/deucebucket/rpcs3-infamous-dev/issues/49) closed completed after the sealed foreground result. The accepted public matte hair render was not replaced because this gate created no new truthful hair-material output.

![Zeke visible in the foreground rooftop scene before page-four capture](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-page4-foreground-rooftop.jpg)

![RPCS3 foreground frame after the bounded page-four capture completed](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-page4-rpcs3-capture-complete.png)

### RR — Really Readable rundown

- **What happened:** the maintained private one-shot session tool launched the correct Game Mode shortcut, reached the rooftop scene with Cole beside seated Zeke, and captured a fourth page of 16 texture-bound draws after excluding the first 48 exact draw identities. The bundle completed before RPCS3 was stopped.
- **Did it find the right hair:** yes. Page-four events 14 and 15 both bind uniquely to retail `male_base_Zeke.xpp` record **533752**, whose complete source topology is **184 vertices / 294 triangles / 882 indices**. This is the same exact hair component used by the accepted Blender asset.
- **Did it close the six-face gap:** no. Both events selected the same 274-triangle runtime subset, and every selected occurrence was already inside the current 288-face union. Page four added **zero** new hair faces. The remaining six-instance multiset is unchanged.
- **What did improve:** seven other records gained exact triangle coverage. This is retained for the broader all-character component ledger rather than being discarded or mislabeled as hair.
- **What happens next:** use the deterministic 64-key exclusion only with a genuinely different Zeke view, pose, animation, or LOD. Do not repeat the same seated rooftop state. The accepted matte/even-brown render stays locked until new material evidence changes it.

### Exact runtime and validator proof

- Session ID: `zeke-hair-full-draw-20260823-page4`.
- Session receipt: **1,136 bytes**, SHA-256 `e6c17d0aaff593c88576e964d459830a0713e01ce5f2aa5bcad1d8b034c91526`.
- Observer: **5 frames / 2,560 entries / 85 target draws / 16 captured draws / 111 payload files / 494,966 payload bytes / 0 write failures**; capture limit reached; 28 target uploads; shader-reference proof present; guest memory untouched.
- Four-page source census A/B: **133,348 bytes**, SHA-256 `abd2a1a49c27e1147cecae0ae2bb3d072fc70ba94a859fae0ce367caea16a061`.
- Four-page totals: **64 captures / 60 unique exact source bindings / 4 unmatched / 0 ambiguous / 0 runtime-index rejections / 14 of 16 source records represented**.
- Fragment-sampler census A/B: **17,804 bytes**, SHA-256 `b3c1e26c2e06b6c9791bc85b0b2d177454d43051b0e638c0d6a7872d204bbe6e`; all 16 page-four events reference at least one allowlisted texture slot.
- Hair source: record **533752**, **184 vertices / 294 triangles**, source index SHA-256 `231100e4d154ed8a819829aa92586bc506c3a666a154d76298af8b5044a4a6ab`.
- Page-four hair draw: **274** triangle occurrences, runtime index SHA-256 `4778cd85e70fd2b58811820d5e4a701057098569eb177fecf9ae82ccd1249b3f`; observed twice, **0** new union occurrences.
- Hair union remains **288 / 294**; covered multiset SHA-256 `154a0bfe0b7e17e51c18219f2fd0e450bbfb70ffa0567d5bf4805c865f9ac53d`; six-gap multiset SHA-256 `2995b2531ee79b314a395356f6badc86a136b44aa23f31274b63880edd273165`.
- Next-page exclusion A/B: **64 keys / 4,172 bytes**, SHA-256 `28aa7b2fca6c6a1126d16d4145b84993632b265a37b4850afc5908a5146012fb`.

### Other record gains retained

| Retail record | Page-four gain | Four-page union |
|---:|---:|---:|
| 533336 | +8 | 133 / 232 |
| 533544 | +3 | 153 / 264 |
| 533968 | +2 | 577 / 1,242 |
| 534184 | +4 | 567 / 1,218 |
| 535048, packs family | +1 | 171 / 302 |
| 536072 | +30 | 780 / 1,260 |
| 536280, head family | +8 | 208 / 404 |

These rows are exact source-record topology coverage. Friendly body-part identity is stated only where an earlier strict ledger already proves it. They do not by themselves add UVs, materials, normals, rigging, or complete-model assembly.

### Foreground performance, audio, and image receipts

- Metrics: **71 samples**; **27.784 mean / 28.710 median FPS**, 5.770 minimum, 30.610 maximum; **419.690%** mean process CPU; **1,764,712 KiB** peak RSS; **86.662%** mean coarse GPU-busy sample. Startup and instrumentation are included, so this is reachability evidence rather than a retail baseline.
- Audio: Deck speaker sink and RPCS3 stereo stream active at **48 kHz**; the separate pad channel was also active.
- Foreground JPG: **138,906 bytes**, SHA-256 `895c137b3a3677005f0e2c302227bf4c657c5ffffae3391324760ca777cb5f79`.
- Exact RPCS3 PNG: **1,695,264 bytes**, SHA-256 `0a8c0da0f1b4407a169c3e49c5819c76a02d7a966c026b8a627a1ae4cc4e22ba`.
- The approved screenshots are stored on this public wiki and embedded with explicit public raw URLs, so the private RPCS3 wiki can show them without broken private-attachment routes.

### Boundaries

This run did not modify an XPP, PSARC, archive, protected retail/HD profile, or guest memory. NPUA remained immutable and offline. The emulator was stopped only after the capture sealed, and no one-shot marker remains armed. No new hair GLB or render was generated because the material union did not change; nothing visual was withheld. Complete Zeke assembly, the last six hair assignments, original normals/tangents, skeleton and skin weights, 4× maps, authored PBR, reverse packing, foreground replacement proof, and native import remain open.

## Released xpp-tool 2.37.0 — the six-face Zeke hair gap is identical across builds

Entry time: **2026-08-23, 9:47:18 AM CDT (America/Chicago)** — [issue #96](https://github.com/deucebucket/infamous-xpp-textures/issues/96) is closed through self-reviewed, merged [PR #97](https://github.com/deucebucket/infamous-xpp-textures/pull/97). Source `46d94e4` plus self-review hardening `963de9e` merged as [`7228835c`](https://github.com/deucebucket/infamous-xpp-textures/commit/7228835c43d4219b29f3cc6e57417ddc91578d9e); the topic branch is pruned locally and remotely.

![Accepted matte Zeke hair baseline after the 288/294 material bridge](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-hair-partial-material-288-strict-unlit-neg58.png)

### RR — Really Readable rundown

- **What happened:** the permanent `character-material-gap-oracle` took the existing BCUS 288/294 hair coverage receipt and compared its exact selected geometry against the independently extracted NPUA Zeke package. It matched by content rather than trusting record or texture-slot numbers.
- **What it means:** both builds contain the same **294 hair triangles**, in the same exact **882-index / 1,764-byte** topology stream. The six unobserved face identities are therefore the same on both sides. NPUA does not contain a more complete copy of this hair mesh.
- **Why this matters:** the second build remains valuable as a cross-build and possible future deployment oracle, but searching it for “missing” versions of these six faces would repeat finished work. Texture descriptor positions are shuffled across builds, so future tools must keep matching by content.
- **What happens next:** preserve the accepted matte, evenly brown, no-shine/no-patchiness/no-split-light render. Resolve the same six-face multiset from another compatible BCUS draw. Test NPUA in RPCS3 only under a separately authorized deployment gate; do not install or launch it merely to hunt different asset bytes.

### Exact proof

- Maintained command: `xpp-tool character-material-gap-oracle`; stable inventory ID `xpp-tool.character-material-gap-oracle.v1`.
- BCUS source: **4,548,160 bytes**, SHA-256 `c8820fc932d637fb651f8f06c54bc5fa3ae77bfe06346f17fd2b97b1b54d190c`.
- NPUA source: **4,548,040 bytes**, SHA-256 `f321915c2ad29dbac2b2f9ec5236daab38b07eeb188d977df224d132fd6e92e6`.
- Selected geometry on both sides: record **533752**, **184 vertices**, **294 triangles**, **882 indices / 1,764 bytes**, index SHA-256 `231100e4d154ed8a819829aa92586bc506c3a666a154d76298af8b5044a4a6ab`.
- Source coverage authority: **5,283 bytes**, SHA-256 `3f90252ab92980500ceea34dca3f5a9a486adb874109079aea233509a5dae825`; **288 covered / 6 unobserved**. Unobserved triangle-multiset SHA-256 `2995b2531ee79b314a395356f6badc86a136b44aa23f31274b63880edd273165`.
- Cross-build result: geometry mapping **3 → 3**, identical index stream, portable topology-gap identity, reusable texture allowlist by content, and non-portable descriptor indices.
- Source A/B and installed-wheel report: byte-identical at **2,922 bytes**, SHA-256 `ddf5d6071688174a8e77724cecb6f71fc06aeb8d4e2ba3e67c09ea0750137d1e`.
- Verification: **266 tests**, Ruff format/check, Python compilation, diff validation, malformed/ambiguous/oversized/symlink/alias/overwrite rejection, unsafe-path rejection, and atomic publication.
- Reproducible release: two pinned-epoch wheels are byte-identical at **244,057 bytes**, SHA-256 `61e776ab5a629b08ff77fc400ee351d9dc090eef426a48bd2917cb95b59e68b1`. The first unpinned build pair had equal size/content but different archive timestamps and was rejected before release.

### Scope and visual boundary

No emulator ran and the NPUA build was neither installed nor linked into RPCS3. This result proves a shared topology gap, **not** a target-build runtime material observation or binding. It does not close complete hair ownership, full Zeke assembly, original normals/tangents, skeleton, weights, 4× maps, authored PBR, reverse packing, RPCS3 replacement gameplay, or native import.

The image above is the already accepted strict matte baseline; no new render was generated or withheld by this offline oracle. Its six orange triangles remain an honest material-evidence marker, not missing geometry or a lighting defect.

## Released xpp-tool 2.36.0 — partial-range hair material bridge reaches 288/294

First-output time: **2026-08-23, 8:52:25 AM CDT (America/Chicago)** — published immediately while [issue #94](https://github.com/deucebucket/infamous-xpp-textures/issues/94) remained open. Release-completion time: **2026-08-23, 9:24:35 AM CDT (America/Chicago)** — issue #94 is closed through self-reviewed, merged [PR #95](https://github.com/deucebucket/infamous-xpp-textures/pull/95). Source `6cc56147` merged as [`99d28b63`](https://github.com/deucebucket/infamous-xpp-textures/commit/99d28b63fda9d66551cfde97ddc1ae2b3db5ee6d); the topic branch is pruned locally and remotely.

![Strict unlit Zeke hair audit after the page-one partial-range material bridge: 288 proved triangles and 6 orange unresolved triangles](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-hair-partial-material-288-strict-unlit-neg58.png)

### RR — Really Readable rundown

- **What happened:** the exact page-one draw now passes the same UV, shader, runtime-index, retail-record, and named-texture checks as the earlier full-range material observations. Combining it with pages two and three textures **288 / 294** retail hair triangles. The prior strict union textured 282 and left 12 orange; this progress render leaves **6 orange triangles** in two small regions.
- **What it means:** the approved matte, evenly brown, no-shine/no-patchiness/no-split-light appearance is preserved while material proof expands underneath it. This is a real six-face improvement, not a lighting change and not guessed texture extrapolation.
- **Why this was safe:** the page-one capture contains 183 of 184 source vertices, but its exact runtime index list uses only vertices **0–182**. The bridge re-reads those bytes, proves every referenced vertex is inside the captured slice, and rechecks the exact `Zeke_Hair_A/C/N/S` sampler identities before admitting any face.
- **What happens next:** preserve this accepted matte/even-brown baseline and capture a genuinely different compatible draw only for the remaining six triangles. Full hair ownership, component assembly, original normals/tangents, rigging, 4×/PBR, reverse packing, replacement gameplay, and native import remain separate gates.

### Exact release and visual receipts

- Blender **5.2.0 LTS**, 1600×1200, -58°, unlit base color, light-energy scale 0, exposure 2.0.
- PNG: **1,187,390 bytes**, SHA-256 `6b80f816abb734ad3e2dde45225252dd28521c34b099c0142e4a024d42095cc1`.
- Installed-wheel GLB A/B: **179,204 bytes**, SHA-256 `f11dc2be73ccba0aaad2576b76ae8e904c7302e8e44f3a6aa18c1cbc81705e3b`.
- Installed-wheel export report A/B: **5,430 bytes**, SHA-256 `87a41528677928bb555217b6c21916dfef65ea85f81eabbbae91433a357034eb`.
- Installed-wheel union report A/B: **5,283 bytes**, SHA-256 `3f90252ab92980500ceea34dca3f5a9a486adb874109079aea233509a5dae825`.
- Strict union: page one **276**, page two adds **11**, page three adds **1**; final **288 proved / 6 unresolved / 294 retail**.
- Verification: **252 tests**, changed-file Ruff format/check, Python compilation, diff validation, deterministic real-data A/B, dishonest/mapped-range/authority rejection, bounds, and atomic no-overwrite behavior.
- Reproducible wheel: two pinned-epoch builds are byte-identical at **238,586 bytes**, SHA-256 `10096f105406b83260591b12d1b60ecda63ce1196f7f06d78671c92a761463d7`; a fresh isolated environment installed 2.36.0 and exposed the eight-value partial-observation contract.

### Canonical-ledger promotion and history boundary

The current five-component Zeke ledger reproduces twice at **30,923 bytes**, SHA-256 `e61a78fbdc80cecaa97984cbc0cca3bd9a53df075134b0afbd7b5bba79a9553c`. It records **5 components / 5 current material observations / 6 published render receipts / 1 accepted-baseline component**, with hair at **288 proved / 6 unresolved**. This strict image is now an accepted visual baseline alongside the earlier clean matte preview.

The older 2.34 ledger remains the immutable authority for the three exact hair pass signatures and its then-current 282/12 union. It was not relabeled as 288/6 because that pass census predates the partial-range draw. History is preserved without attaching an old union hash to a newer result.

Boundary: this is a released strict hair-component receipt, not complete hair or Zeke. It does not prove the final six material assignments, retail normals/tangents, rigging, 4× textures, authored PBR, RPCS3 mod round trip, or native import.

## Partial-range hair draw proves a 288/294 topology union

Entry time: **2026-08-23, 8:24:32 AM CDT (America/Chicago)** — [issue #92](https://github.com/deucebucket/infamous-xpp-textures/issues/92) closed through self-reviewed, merged [PR #93](https://github.com/deucebucket/infamous-xpp-textures/pull/93). Source `7f5767c2` merged as [`fee450a7`](https://github.com/deucebucket/infamous-xpp-textures/commit/fee450a70576eb27db807d368addd729cf96db3f); the topic branch is pruned locally and remotely.

### RR — Really Readable rundown

- **What happened:** the older page-one hair draw contains a third face list that was not present in the strict material union. It has **276** triangle occurrences. The material exporter had correctly refused it because the captured source slice contains 183 of the retail record's 184 vertices.
- **What the permanent validator proved:** every page-one triangle is an exact occurrence from retail hair record **533752**. Its indices span **0–182**, entirely inside that exact 183-vertex slice, so the uncaptured final vertex is never referenced. The draw is safe topology evidence rather than a malformed partial mesh.
- **What changed:** page one contributes 276 faces; page two overlaps on 264 and adds 11; page three overlaps on 274 and adds one. The three distinct runtime index payloads therefore cover **288 / 294** retail topology occurrences and leave **6** unobserved.
- **What did not change:** topology ownership is not material assignment. The canonical editable hair GLB remains **282 material-proved / 12 material-unresolved** until page one's UV, shader, and named `Zeke_Hair` texture lineage is admitted through a strict material-union bridge. The approved matte/even-brown appearance remains locked.
- **What happens next:** reuse this exact receipt to bridge page one into the material chain without relaxing any UV or texture check. If that closes as expected, only a genuinely different state/draw should be captured for the six topology faces still unseen.

### Exact evidence — xpp-tool 2.35.0

- Maintained command: `xpp-tool runtime-xpp-source-census`; stable inventory ID `xpp-tool.runtime-xpp-source-census.v1`.
- Three immutable pages: **48 captured draws / 45 unique exact source bindings / 0 ambiguous / 3 unmatched**.
- Runtime-index admission: **45 retail subsets / 0 rejected**. Each admitted event is a bounded triangle list, stays inside its exact mapped vertex window, and is a multiset subset of its pinned retail record.
- Hair observations / distinct index payloads: **6 / 3** — page 1 events 15/16, page 2 events 15/16, page 3 events 14/15.
- Hair union: **288 covered / 6 unobserved / 294 retail**. Covered multiset SHA-256 `154a0bfe0b7e17e51c18219f2fd0e450bbfb70ffa0567d5bf4805c865f9ac53d`; unobserved SHA-256 `2995b2531ee79b314a395356f6badc86a136b44aa23f31274b63880edd273165`.
- Final A/B reports: **103,798 bytes**, SHA-256 `990a50de1cee155e5efc887e43c291c00047dedf74109bb8d658b5b4d474f865`; an occupied-output retry exited 1 and preserved the same hash.
- Verification: **247 tests**, Ruff format/check, Python compilation, diff and attribution scans, deterministic owned runs, out-of-retail and mapped-range rejection, payload privacy, bounds, and no-overwrite behavior.
- Reproducible wheel: two pinned-epoch **232,337-byte** builds, SHA-256 `8e264dd9ec4e672d6c0996e9371b5549ef8ef2f6390c918056f72ef726d46ee3`. A fresh isolated install reported 2.35.0, exposed the command, and reproduced the exact owned-data report.

### Visual and delivery boundary

This was a read-only offline reduction of existing captures. It created no GLB or PNG, so no image was withheld. It does not alter the accepted matte/no-shine/no-patchiness/no-split-light render. It does not yet prove page-one UV/material assignment, the last six topology faces, complete hair or Zeke assembly, original normals/tangents, bones/weights, 4× textures, authored PBR, RPCS3 repacking/gameplay, or native import.

## Exact hair pass census and canonical-ledger preservation

Entry time: **2026-08-23, 8:01:28 AM CDT (America/Chicago)** — [issue #88](https://github.com/deucebucket/infamous-xpp-textures/issues/88) closed through merged [PR #89](https://github.com/deucebucket/infamous-xpp-textures/pull/89), then [issue #90](https://github.com/deucebucket/infamous-xpp-textures/issues/90) closed through merged [PR #91](https://github.com/deucebucket/infamous-xpp-textures/pull/91). Both topic branches are pruned.

### RR — Really Readable rundown

- **What happened:** the game really does draw Zeke's hair with multiple shader and texture combinations. The permanent 2.33 census compares those draws face by face. The page-three four-map `A/C/N/S` pass and page-three `C/N` pass use different fragment programs and texture bindings, but both draw the exact same **275** triangle occurrences.
- **What it means:** those are two coats of material over the same geometry—not a second hidden chunk of hair. Page two and page three each contribute seven faces the other selection misses, so all known passes still cover **282 / 294** and leave the same **12** material-unobserved faces.
- **Why this matters:** every real pass must survive for faithful future materials, but treating layered passes as new mesh would duplicate faces and make the Blender asset worse. Version 2.34 now stores all three exact pass signatures in Zeke's canonical ledger while keeping page-specific animated position captures separate.
- **What happens next:** preserve the approved matte/even-brown hair appearance and every pass receipt. Capture again only for a genuinely different pose, state, or draw that can expose the remaining twelve. Do not repeat this four-map pass expecting extra geometry.

### Exact pass result — xpp-tool 2.33.0

- Stable tool: `xpp-tool.character-material-pass-census.v1`.
- Observations / pass signatures / runtime index payloads: **3 / 3 / 2**.
- Page-three `A/C/N/S` versus page-three `C/N`: **identical 275-face multiset**, zero left-only, zero right-only, same runtime index payload, different pass signature.
- Page two versus either page-three pass: **268** shared, **7** unique on each side, **282** in the pairwise union.
- Any-pass result: **282 covered / 12 unobserved / 294 retail triangles**; covered multiset SHA-256 `b200ac9b3a0e3c7a53ffb20c1da772194819b65f5e87920eda645eeb0b8da10c`; unobserved multiset SHA-256 `e45c2af0523a3e819b4b7111289060a57f1bed63283430716037c375dd050191`.
- Reversed-input A/B reports: **13,180 bytes**, SHA-256 `6b363998f495ea9e8bd318cff8da62a3e06c920088f8098f9b2c34cb8c280048`; occupied-output retry exited 1 and preserved it.
- Source `7cec23f4` merged as [`7cf8f0ba`](https://github.com/deucebucket/infamous-xpp-textures/commit/7cf8f0bad45d8902eedc5ffa4cc60de5c0473a01) after [self-review](https://github.com/deucebucket/infamous-xpp-textures/pull/89#pullrequestreview-5002412529).
- Verification: **244 tests**, changed-file Ruff/format, Python compilation, diff/attribution checks, deterministic A/B, bounds/rejections, and no-overwrite proof.
- Reproducible wheel: two **225,509-byte** builds, SHA-256 `0cfec335a3376de6d761a0a315ddc062eb9448087b03f0c1cc5d4301e3943633`; fresh isolated install passed.

### Canonical receipt result — xpp-tool 2.34.0

The maintained ledger now accepts repeatable checksum-pinned pass-census receipts only when their exact XPP, source record, vertex/triangle topology, retail index, texture family, covered/unobserved counts, and both union hashes reconcile with one already-admitted union material export. It validates every canonical observation/pass ID, group, relationship, count, equality flag, and false completion gate before attaching anything.

- Canonical totals remain **5 components / 5 material observations / 5 published render receipts / 1 accepted visual baseline**.
- New retained evidence: **1 pass census / 3 pass signatures / 2 runtime index payloads / 1 coextensive layered pair**.
- The census links to `infamous-1:bcus98119-v0100:zeke:p2:r533752`; page-two/page-three position receipts are not merged.
- Hair remains **282 proved / 12 unresolved**. Jacket remains 492/510, packs 167/135, head 174/230, and jacket detail 24/0.
- Reversed-input A/B ledgers: **44,794 bytes**, SHA-256 `d64a613f6be9a165537493c98f730d77945108a7969524207dcc7fd748e7f44e`; occupied-output retry exited 1 and preserved it.
- Source `5000fe39` merged as [`1f9fdd5f`](https://github.com/deucebucket/infamous-xpp-textures/commit/1f9fdd5f1fa879220f849e9f6dad8043723498df) after [self-review](https://github.com/deucebucket/infamous-xpp-textures/pull/91#pullrequestreview-5002432556).
- Verification: **245 tests**, strict reconciliation/rejection coverage, changed-file Ruff/format, Python compilation, diff/attribution checks, and deterministic real evidence.
- Reproducible wheel: two **230,065-byte** builds, SHA-256 `81f68fcc6ccd4005c03a6302c8d2e184c5e867367eaa34d9f926473db05e303c`; fresh isolated install exposed both new ledger inputs.

### Visual and scope boundary

This offline gate generated no GLB or PNG, so no image was withheld. The approved matte, evenly brown, no-shine/no-patchiness/no-split-light hair image remains the locked visual regression baseline shown below. The `A` and `S` suffixes and different fragment programs prove distinct inputs, not authored PBR meanings or compositing order. Missing-face assignment, complete hair/head/body/feet, original normals/tangents, skeleton, weights, 4× textures, authored PBR, RPCS3 round trip, and native import remain open.

## First exact repeated-draw hair-union GLB and strict render

First-output time: **2026-08-23, 6:53:58 AM CDT (America/Chicago)** — the image was published immediately rather than waiting for source release. Release-completion time: **2026-08-23, 7:12:16 AM CDT (America/Chicago)** — [issue #86](https://github.com/deucebucket/infamous-xpp-textures/issues/86), under parent [issue #37](https://github.com/deucebucket/infamous-xpp-textures/issues/37), is complete through merged [PR #87](https://github.com/deucebucket/infamous-xpp-textures/pull/87).

![Strict unlit Zeke hair union at -58 degrees: 282 proved triangles and 12 orange unresolved triangles](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-hair-union-strict-unlit-neg58.png)

### RR — Really Readable rundown

- **What happened:** the old coverage tool could prove that page two plus page three cover more hair faces, but it emitted only counts and hashes. The new permanent bridge revalidates both strict observations, rebuilds their exact retail-ordered triangle union privately, and exports one editable GLB using the existing proved positions, UVs, and retail `Zeke_Hair_C/N` images.
- **What it means:** this file now textures **282 / 294** retail hair triangles instead of only 275. The twelve peach/orange faces are the only remaining material-unproved faces in this record. The approved matte brown appearance is unchanged; this strict audit is separate from—and does not replace—the clean accepted baseline.
- **Why the orange pieces remain:** seeing a face in the retail mesh is not proof that this exact hair material belongs on it. The tool refuses to paint those twelve faces by guesswork. A later compatible runtime draw must provide their own exact triangle evidence.
- **What happens next:** keep this exact 282-face GLB and use a genuinely different pose/state/occlusion capture to close the remaining twelve faces. Do not repeat already-finished export work. This still does not prove complete hair, a full head/body, feet, original normals/tangents, bones/weights, 4× textures, authored PBR, RPCS3 repacking, or native import.

### Exact first output

- GLB A/B: **179,204 bytes**, SHA-256 `e4199e6e8e31635bbe7624164bed04b665224771e3a73851599d68b1fc534879`.
- Payload-free report A/B: **5,423 bytes**, SHA-256 `45bcea0b007be9b164b03168c7582806310ccf4195b58d3bfba892ece3f4566e`.
- Coverage: **282 proved / 12 unresolved / 294 retail triangle occurrences**, from exactly two checksum-pinned observations.
- Blender: **5.2.0 LTS**, 1600×1200, -58°, unlit base color, studio-light scale 0, exposure 2.0.
- PNG: **1,206,359 bytes**, SHA-256 `fb297acd2c725e57d8e2e0c59c99985d024a25daf59296e10d22392c20401fe4`.
- Transform receipt: **1,763 bytes**, SHA-256 `13012e4966ebda28aeb50249c7861930150eeae9a212361b9034fd3852af543f` (retained locally; it contains no new visual claim).
- Final source verification: **240 tests pass**, including deterministic union-index recovery, strict exporter reconciliation, exact anchor selection, declared texture suffix/name identity, bounds, malformed/ambiguous evidence rejection, component-ledger admission, CLI wiring, and atomic no-overwrite publication.
- Source flow: feature `18012dbf` → self-reviewed [PR #87](https://github.com/deucebucket/infamous-xpp-textures/pull/87#issuecomment-5385927407) → merge [`8c0e369a`](https://github.com/deucebucket/infamous-xpp-textures/commit/8c0e369a185cd778ff3f69edb8f938c1dcf6c141); issue #86 closed and topic branch pruned.
- Reproducible build: two pinned-epoch **219,696-byte** wheels, SHA-256 `f1bc08008d652fe73cbb4e86ab70b20658ff692947bea103139a786b1ae4fa1c`; a fresh isolated install exposed the command and reported version 2.32.0.

### Canonical ledger promotion

Promotion time: **2026-08-23, 7:19:34 AM CDT (America/Chicago)**. A second deterministic union export used the already-accepted page-two lineage as its anchor so the existing page-two visual-baseline receipt stayed attached to the same canonical component identity. Its A/B GLBs are **179,208 bytes**, SHA-256 `0dac13cb094f86c9c917a3c0c632ba3b79766709b4181a8a9f11532c2f6ca7ff`; its A/B reports are **5,432 bytes**, SHA-256 `2e1aa98fa183ade513e1e4e12dcaf54764d256cecde963cf7a9253c6d1dcf73d`.

The canonical Zeke ledger was then rebuilt with that union report plus the four existing jacket, packs, head, and jacket-detail receipts. Both outputs are byte-identical at **29,905 bytes**, SHA-256 `32dd7917a01e1feadb9ffbfe3cd519d112f926ca9cb6583e9e463164c36b8cc5`. It still contains **5 components / 5 material observations / 5 published render receipts / 1 accepted visual baseline**. Hair now reads **282 proved / 12 unresolved** instead of 275/19; jacket remains 492/510, packs 167/135, head 174/230, and jacket detail 24/0. An occupied-output retry exited 1 and preserved the exact ledger hash. No render was generated or withheld by this ledger-only promotion.

The first Blender invocation used a relative script path that the Flatpak sandbox resolved under `/app/blender`; it failed before import and produced no output. Repeating with the maintained absolute script path completed normally. That setup error is not model evidence and is recorded only so it is not repeated.

## Runtime page three — exact hair and head material coverage advances

Entry time: **2026-08-23, 6:26:55 AM CDT (America/Chicago)** — foreground capture, deterministic offline reduction, strict render, and immediate publication completed under private RPCS3 issue #46.

![Foreground page-three capture with Zeke visible in rooftop gameplay](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-page3-foreground.png)

![Strict unlit page-three Zeke hair audit at -58 degrees](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-hair-page3-strict-unlit-neg58.png)

### RR — Really Readable rundown

- **What happened:** RPCS3 ran in foreground Game Mode with the first **32** exact Zeke capture keys excluded. After the bounded 250-second scene gate, the observer captured the next **16** distinct texture-bound draws, wrote its completion marker, and was stopped cleanly.
- **What this adds:** 15 of 16 page-three events bind uniquely to editable records in retail `male_base_Zeke.xpp`; one remains unmatched. The exact three-page union adds **7 hair triangles** and **15 head triangles**. Hair is now **282 / 294** and head **200 / 404**. Jacket remains **493 / 1,002**, packs **170 / 302**, and jacket detail remains complete at **24 / 24**.
- **Why this orange render is still valid:** it is the strict page-three draw by itself, which proves **275 / 294** hair triangles. Orange marks the 19 faces this single draw cannot authorize. A like-for-like two-texture union with the earlier compatible hair pass proves seven of those faces and leaves **12** unproved overall. The accepted clean matte/unlit preview remains the appearance baseline.
- **What remains open:** full character assembly, feet, original normals/tangents, bones and weights, authored PBR, 4× textures, reverse packing, foreground replacement proof, and native-decomp import. The screenshot proves reachability; the single performance sample is not a benchmark.

### Exact coverage result

| Component | Prior union | Page-three observation | Three-page union | New faces |
|---|---:|---:|---:|---:|
| Hair, record 533752 | 275 / 294 | 275 / 294 | **282 / 294** | **7** |
| Head, record 536280 | 185 / 404 | 154 / 404 | **200 / 404** | **15** |
| Main jacket, record 534628 | 493 / 1,002 | 492 / 1,002 | **493 / 1,002** | **0** |
| Packs, record 535048 | 170 / 302 | 170 / 302 | **170 / 302** | **0** |
| Jacket detail, record 536488 | 24 / 24 | 24 / 24 | **24 / 24** | **0** |

The hair union uses page-three event 15, whose two-texture binding exactly matches the earlier hair observation. Page-three event 14 is a distinct four-texture pass and correctly fails the same-material union contract. That failure is real material-state evidence, not a pose or position mismatch; the permanent tool already ignores animated position payloads when checking material coverage.

### Runtime and deterministic receipts

- Launch: **6:01:45 AM CDT**; capture completed **6:06:33 AM**; clean teardown **6:07:59 AM**.
- Output: **16 draws / 128 files / 598,838 bytes**, including **111 payload files / 494,884 payload bytes**, with zero topology write failures.
- Completion marker SHA-256: `cbcd15adf93c6b0bfa603e73cfed3acf86051a801938cefdb8bd34c087c92ab2`.
- Next 48-key exclusion manifest SHA-256: `035fc54d0083f14d75dd22fa97b047020797fbf38cb01815320e0827aeabec34`.
- Foreground PNG: **1,695,088 bytes**, SHA-256 `e44d2c05b5d3937e85e796832c451f0f2f530cc4e86b5408ac91355827a04e31`.
- Strict unlit PNG: **1,197,737 bytes**, SHA-256 `373896ac7a9cf036c05aa4006b447d702b3de977eb9c4389c45a974656fa0f85`.
- Fragment sampler A/B: `2fd7e6bf6f54ccd28a1bc90256ba363dac632d3cb8ec4b9438b5aa09e54fe3b5`; vertex transform A/B: `9ae7d49e34ef8545fcb4afce6530a4df40edd786329b9a40809d5749ff56be01`.
- Three-page source census A/B: `2be0bb1a477ad92c50d0a8cea5b41ee8b884435a9e9ed9a224f7ac0aaefa5ad8`; **45 / 48 unique, zero ambiguous, 14 / 16 retail records represented**.
- Coverage receipts: hair `4a1d1cfb…51d30`, head `862d9345…c22f4`, jacket `892f31d4…3a9af`, packs `7b16b805…a908915`, detail `ad0fad22…1c4583`; every final report repeated byte-identically.

The last foreground diagnostic snapshot showed **18.28 FPS**, **458%** process CPU, **1,675,420 KiB** RSS, **98** threads, and **100%** GPU busy while the observer was active. It is retained only as a one-point diagnostic. The reused metrics collector produced two empty identical CSV headers because Gamescope exposed a stale active-window ID; those files are rejected setup evidence, not performance data.

No RPCS3 or public-tool source change was needed. The existing private observer plus merged public `character-material-coverage-union` command completed the gate, so there is no source branch or PR for this capture-only issue. Game archives and guest memory were untouched.

This wiki also supplies the byte-identical public image mirror used by the private RPCS3 devlog. Seven older inFAMOUS 1 visual receipts that lacked a public hash match were added alongside the two new page-three images; no logs, source, payloads, private paths, or new technical claims crossed that boundary.

## xpp-tool 2.31.0 — exact repeated-draw material coverage

Entry time: **2026-08-23, 5:52:08 AM CDT (America/Chicago)** — [PR #85](https://github.com/deucebucket/infamous-xpp-textures/pull/85) merged and [issue #84](https://github.com/deucebucket/infamous-xpp-textures/issues/84) closed completed under parent [issue #37](https://github.com/deucebucket/infamous-xpp-textures/issues/37).

### RR — Really Readable rundown

- **What happened:** the permanent `character-material-coverage-union` command now places repeated exact runtime face lists over the same retail XPP component and counts each retail triangle occurrence only once. It rechecks the strict material receipt, source record, UV identity, texture family, immutable runtime bundle, page exclusion, texture allowlist, and exact runtime index bytes before accepting an observation.
- **What it means:** the accepted matte/unlit Zeke view really can look excellent while still showing almost exactly the same geometry as an earlier view. Page two adds only **1** new main-jacket triangle, **11** new head triangles beyond page two's own set, **0** new pack triangles beyond page one, and **0** new detail triangles because that tiny record was already complete.
- **Why this matters:** another ordinary capture of the same seated pose is unlikely to fill the large orange/unproved regions. We now have a machine-checkable stop sign before spending time on redundant capture, lineage, GLB, and render work.
- **What happens next:** preserve the approved no-shine/no-patchiness/no-split-light appearance. For main jacket, head, and packs, capture only a deliberately different animation, camera, clothing/state, or occlusion condition and require the union report to prove new triangle occurrences before promoting it. Hair remains a separate page-coverage gate because page one did not contain its full source range.

### Exact Zeke result

| Component | Page-one observation | Page-two observation | Exact union | What page two added |
|---|---:|---:|---:|---:|
| Main jacket, record 534628 | 492 / 1,002 | 492 / 1,002 | **493 / 1,002** | **1** |
| Head, record 536280 | 154 / 404 | 174 / 404 | **185 / 404** | **31 beyond page one; 11 beyond page two** |
| Packs, record 535048 | 170 / 302 | 167 / 302 | **170 / 302** | **0** |
| Jacket detail, record 536488 | 24 / 24 | 24 / 24 | **24 / 24** | **0; duplicate complete control** |

The exact payload-free report receipts are:

- main jacket: `be2bd5691a17a62baa7a110cf674eafd9d84410ade7ea8149d90943a8de4dde4`;
- head: `ae86a31d1adede552478f186ccced04ce994a8c8e86c6707cc2f91fe655c81d0`;
- packs: `e5f48730d37ea4629fe67b6d7b335316a47c44883db11bbf3f7520375f74ccf6`;
- jacket detail: `f7d0d39a44f57693fd806c8f4236a6d6e97d2def898463919fda18a575dbd64a`.

Two runs per component are byte-identical. Reversing the two main-jacket observations also reproduces `be2bd569…dde4`, proving input-order independence on the owned data. An occupied-output retry exits **1** and leaves the original report unchanged.

### Tool, review, and build receipts

- Stable tool ID: `xpp-tool.character-material-coverage-union.v1`.
- Feature commit: [`03884f03`](https://github.com/deucebucket/infamous-xpp-textures/commit/03884f0317e9554ad46238f1e02001773a224dec).
- Reproducible-build correction: [`cd7ada4d`](https://github.com/deucebucket/infamous-xpp-textures/commit/cd7ada4dbde33f7240d4f41dd587b9e701d04bf2).
- Merge commit: [`ee944e5f`](https://github.com/deucebucket/infamous-xpp-textures/commit/ee944e5f8b6d135e7bbaf12289dcdfce968cca6c).
- Self-review: [implementation review](https://github.com/deucebucket/infamous-xpp-textures/pull/85#issuecomment-5385612696) and [reproducible-wheel correction](https://github.com/deucebucket/infamous-xpp-textures/pull/85#issuecomment-5385615940).
- Source module: `be1d615ea08bcbc0c93953fc863f38bd6e353eb4af9db45a3b42663fb7c358e6`.
- CLI wiring: `005a29653df7e9ae970b3aa39398f1ae0b39833ecefa0c6b3c3d1d1a59819f52`.
- Focused tests: `9731ddb3cfb3a9e7178f941232d4447402f0bcea73e5e7cd911dd7b51298a4c2`.
- Verification: **4 focused / 234 full tests**, Ruff formatting/check, Python compilation, deterministic A/B and reverse-order proof, duplicate/conflict/out-of-retail rejection, and occupied-output preservation.
- Wheel: two builds with `SOURCE_DATE_EPOCH=1787482208` produced identical **214,881-byte** files, SHA-256 `4ce849b9f0528ba7404d056de93a20ee11f24fa23d5f77f87e5ddf28e09d94a0`.

### Rejected setup receipt and scope boundary

The first wheel receipt was rejected during self-review because an unpinned ZIP timestamp changed its hash across otherwise identical builds. That is packaging nondeterminism, not model evidence. The tracked release record and PR were corrected before merge to use the twice-reproduced fixed-epoch receipt above.

This gate generated no model, texture, shader, index, game payload, GLB, or new render, so no image was withheld. It does not change the accepted current appearance and does not claim full character assembly, original normals/tangents, bones/weights, 4× textures, authored PBR, RPCS3 repack/gameplay, or native-decomp import.

## xpp-tool 2.30.0 — canonical Zeke component ledger

Entry time: **2026-08-23, 5:27:16 AM CDT (America/Chicago)** — [PR #83](https://github.com/deucebucket/infamous-xpp-textures/pull/83) merged and [issue #82](https://github.com/deucebucket/infamous-xpp-textures/issues/82) closed completed.

### RR — Really Readable rundown

- **What happened:** the new permanent `character-component-ledger` consumed five exact checksum-pinned material-export reports and one checksum-pinned visual-receipt manifest. It produced five canonical Zeke records instead of treating shared names such as `Zeke_Jacket` as one mesh.
- **What it means:** hair **533752**, jacket **534628**, packs **535048**, head **536280**, and jacket detail **536488** are now protected completed work at their exact current proof level. New events can join the same record only when immutable XPP/geometry facts agree; contradictory evidence fails instead of silently overwriting the checklist.
- **Why this is not full Zeke:** a material component is one GPU/source batch, not a whole human. Four current records still have unproved faces, and the ledger has no claim for every missing body/clothing/accessory record, assembly transforms, original normals/tangents, skeleton, weights, 4× maps, authored PBR, RPCS3 round trip, or native import.
- **What happens next:** pursue the four exact material-coverage gaps—hair **19**, main jacket **510**, packs **135**, and head **230** unresolved triangles—without redoing jacket detail's complete **24 / 24** material record. Then widen the same ledger to additional source pages/components until all known Zeke pieces reconcile.

### Accepted visual baseline

The **1600×1200** matte/unlit hair image at -58° is the single accepted visual baseline: **1,164,524 bytes**, SHA-256 `4771de26fd4aceb2a4ca56ac648a4d1e31d87e8d38c42a470f45046b237b024d`. The acceptance rule is precise: preserve no fake shine, patchiness, or half-light/split-tone presentation. This is presentation truth, not material-completeness proof; the exact runtime split remains **275 textured / 19 unresolved**.

The other four ledger image receipts are publication evidence only: jacket detail `81bcab81…dbba0`, main jacket strict audit `cfc44e17…c4d3d`, head strict audit `01cfbb89…9d88`, and packs strict audit `bdf4be09…6476`. They do not become accepted final looks or completion gates merely because they exist.

### Exact tool and evidence receipts

- Stable tool ID: `xpp-tool.character-component-ledger.v1`.
- Feature commit: [`58d4fbf8`](https://github.com/deucebucket/infamous-xpp-textures/commit/58d4fbf8cd84140e48405e4d4324f23677845b46).
- Merge commit: [`c69d4306`](https://github.com/deucebucket/infamous-xpp-textures/commit/c69d430617eafb8f45752b361cd98ef5fa6f6822).
- Self-review: [PR #83 record](https://github.com/deucebucket/infamous-xpp-textures/pull/83#issuecomment-5385522426).
- Ledger A/B/C: **28,843 bytes**, SHA-256 `755fb441c735671697953141074e92bce357049addb1bb831388cfccb76e6046`.
- Visual receipt manifest: SHA-256 `d4f1f971bf9bf90ea5f7b8dfcd91e65821d0fecc51b7d61f554b344103921777`.
- Wheel: **209,114 bytes**, SHA-256 `685e5f2fe633f0c53419727e8b980d0d154b692b93a03cd72fde34c15b17b215`.
- Verification: **4 focused / 230 full tests**, changed-file Ruff/format, Python compilation, deterministic input-order reversal, hash-drift/conflict/family/coverage/unknown-render rejection, and occupied-output preservation.

The tool accepts at most 256 material observations, 128 components, and 256 render receipts; every input is a regular non-symlink file with an exact SHA-256 pin. Material reports are capped at 1 MiB, the visual manifest at 256 KiB, and output at 1 MiB. It serializes only bounded names, counts, flags, and hashes—no model, texture, shader, game payload, or private path bytes.

### Setup-only negative evidence

The first owned invocation intentionally carried the wrong visual-receipt SHA-256 pin. The command rejected it before writing an output, then the exact computed pin produced the three accepted deterministic runs. The environment's virtual environment also lacked the optional `python -m build` frontend; that setup route produced no wheel. The maintained `pip wheel --no-deps --no-build-isolation` path then produced the exact verified 2.30.0 wheel above. Neither setup result contributes character/material evidence, but both are retained here so the same invocation mistakes are not repeated.

## Current conclusion

The current merged tooling checkpoint is `xpp-tool` **2.31.0**. The canonical ledger protects five proved Zeke material records, and the new union report proves that the second ordinary page adds almost no material coverage. The accepted matte/unlit appearance remains locked; next captures must deliberately expose different pose/state/occlusion surfaces. Every clean and strict render below remains component evidence, not a complete character, authored PBR/4× material, RPCS3 round trip, or native import.

Timestamp standard: every new entry from 2.20 onward records the exact date and time in **12-hour America/Chicago format**. Older date-only entries remain historically unchanged; no time is invented retroactively.

The first **runtime-complete Zeke geometry component** remains proved: `male_base_Zeke.xpp` **record 533752** is the hair component, bound to an exact runtime index beginning `231100e4…` and its exact captured position payload. Blender 5.2.0 renders the component as **one mesh, 184 vertices, and 294 triangles**.

“Runtime-complete” is component-scoped: the XPP record, runtime topology, position payload, and rendered shape reconcile. It does **not** mean the whole character is assembled or that UVs, retail materials, skinning, skeleton ownership, rigging, 4× textures, or injection are complete.

`xpp-tool` **2.11.0**, merged through [PR #45](https://github.com/deucebucket/infamous-xpp-textures/pull/45), adds full texture-identity allowlist generation on top of the location-independent cross-build oracle. The proved hair checkpoint uses the separate component path whose source and runtime ownership are both established; the larger allowlist does not weaken that ownership requirement.

### RR — Really Readable rundown

- **What happened:** the exact XPP record, runtime index, and position payload rendered a coherent Zeke hair component with 184 vertices and 294 triangles.
- **What it means:** one real character component has an end-to-end source-to-runtime-to-Blender evidence chain.
- **Why:** topology and payload identity now reconcile with the proved hair owner, but the mesh still has no proved UVs, retail material, skinning, armature, full-character assembly, 4× textures, or injection.
- **What the next test proves:** bind and publish the remaining components progressively, then reconcile XPP wrapper, LOD, material, joint palette, skeleton, and rig before assembling the complete Zeke model.

### RR — Really Readable render policy

- **What happens now:** partial, component, and progress renders publish immediately at quick normal resolution.
- **What “4K” means:** a **3840×2160 output canvas** showing the fully assembled, textured Zeke—head, hair, body/skin, clothes, and gear together. It does not mean every fragment needs its own 4K render.
- **Why 4× is different:** **4× source texture scale** describes texture resolution relative to the retail asset; it is independent of the render canvas. Retail textures can be shown at 4K, and 4× textures can be shown below 4K.
- **What publishes after assembly:** publish the first full-character 4K immediately, followed progressively by closeups, multi-angle shots, a turntable, 4×-texture mode, and a clearly labeled authored-PBR mode. None of those outputs gates counts, hashes, reports, screenshots, or any other safe wiki evidence.

The existing 4K hair partial predates this corrected policy and remains as historical evidence.

## xpp-tool 2.29.0 — permanent full-range material candidate census

Entry time: **2026-08-23, 5:07:32 AM CDT (America/Chicago)** — merge completion.

### RR — Really Readable rundown

- **What happened:** [issue #80](https://github.com/deucebucket/infamous-xpp-textures/issues/80) closed through self-reviewed, merged [PR #81](https://github.com/deucebucket/infamous-xpp-textures/pull/81). Version 2.29.0 adds `character-material-candidate-census`, a bounded maintained command that derives the full eligible list from pinned source evidence instead of copying candidates into shell commands.
- **What the complete list says:** page two contains **six** full-source-range candidates. Exact completion exclusions remove event 5 / record 536488 and hair events 15–16 / record 533752. The remaining event 3 / 534628, event 11 / 536280, and event 13 / 535048 all pass the unchanged geometry → packed UV → shader → named texture lineage.
- **Why the first general run was not the final completion-filtered run:** it excluded only event 5 and therefore truthfully rediscovered both already-completed hair events. Those 5-accepted reports remain private evidence; they were not mislabeled as new work. The corrected exact exclusion set yields the intended **3 accepted / 0 rejected** final census and prevents that duplication next time.
- **What this means:** accepted says each component is safe for the full lineage/export/render chain. It does not say all faces have their final material, that the pieces are assembled, or that any component is a full character.
- **What happens next:** reconcile jacket/head/packs into the canonical completion ledger, retain every published view, then run this same bounded census on the next evidence page without repeating completed events. Material placement, missing passes, rigging, 4×/PBR, reverse packing, and native import remain separate gates.

Exact final A/B output: **5,901 bytes**, SHA-256 `6a5b5c88924aa81103ad3c87f259e75d4d43f94ce80150efaf9e1b719b87692b`. The output is payload-free and contains each lineage-report SHA-256; an occupied-output retry exits 1 and preserves the first report. Changed-file Ruff and formatting pass, Python compilation passes, and **226 tests pass**. The wheel is **201,139 bytes**, SHA-256 `64a8047958200f10c35f90859771071669a45520f36ebc6f756e814a138faf9f`. Source [`d135a761`](https://github.com/deucebucket/infamous-xpp-textures/commit/d135a76199bc7a43143d97bd178796e38490fef0) merged as [`4a2b19a1`](https://github.com/deucebucket/infamous-xpp-textures/commit/4a2b19a1a169903cc4832a28d343f20ad8b13dee); issue and PR are closed/merged and the branch is pruned locally and remotely. No game payload, GLB, texture, report, or private path entered Git.

## Completed issue #80 — exact Zeke packs-family component

Entry time: **2026-08-23, 4:35:09 AM CDT (America/Chicago)** — render creation and immediate publication.

![Unlit preview of Zeke packs-family record 535048 at -58 degrees](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-packs-record-535048-unlit-preview-neg58.png)

![Unlit preview of Zeke packs-family record 535048 at 35 degrees](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-packs-record-535048-unlit-preview-035.png)

![Unlit preview of Zeke packs-family record 535048 at 145 degrees](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-packs-record-535048-unlit-preview-145.png)

![Strict unlit material audit for Zeke packs-family record 535048](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-packs-record-535048-strict-unlit-neg58.png)

### RR — Really Readable rundown

- **What happened:** page-two event 13 binds source record **535048** to half3 UV input 9 / `TEX0` and exact `Zeke_Packs_N/A/S/C` retail images. The complete source topology is **286 vertices / 302 triangles**.
- **What the picture proves:** the record forms a coherent linked pouch/pack assembly with repeated hard-surface pockets, edges, straps, and mapped retail detail. It is not a random texture pasted onto the prior jacket or head mesh.
- **Why it remains provisional:** exact runtime indices prove this family on **167 triangles** and leave **135 material-unobserved**. The readable picture is the explicit full-record preview, not a claim that those remaining triangles are settled.
- **What remains open:** exact attachment point, whether it is one belt/loadout state or only one subset, missing companion straps/clasps, native meaning of `A/S`, authored 4×/PBR, rigging, reverse packing, and full-character assembly.
- **What happens next:** add angle checks, reconcile these three newly proved records in the canonical completion inventory, and turn the repeated three-candidate procedure into a maintained batch census rather than a disposable script.

Exact image receipts: -58° **1,284,751 bytes**, SHA-256 `05d6f89dfd2aa0ae6a0b3785e1d97f009bbb1867103c675b96babe8da07d56fb`; 35° **1,246,596 bytes**, `6bd0815d2eede63839c05d1be7393f8bc6cf0546b31cb7436eda05e4f9945bd9`; 145° **1,182,536 bytes**, `e564405be7d135abaa821d286b414aeccfea4838dc8034fd49bf32c5d6552257`. All are 1600×1200, Blender 5.2.0, accepted unlit route. Deterministic preview GLB A/B is SHA-256 `543efe1880a6084acfa12f2327500df970cb3c75cace0dd05f89b602af1b02cf`; receipt A/B is `cbd5872eea65c4e1775b1b295830622658af409210c3f56c757e335b67ed19b7`. Strict GLB A/B is `eaabc1f999b3d0e15bb8f4c770b112d437432b2c32774bcd5cd81c8eaeaee2e1`; strict receipt A/B is `19387f598f24898b85abb3856c78d776922a430dc986982e7831753a1f2e1bd7`. Raw GLBs and retail images remain private/operator-owned outside Git.

The strict unlit audit followed at **4:46:08 AM CDT**: **1,255,786 bytes**, SHA-256 `bdf4be09c2bb820bc3c3b89c648a3a360d6547bd217349816eae8c680e0e6476`. It shows the exact **167 textured / 135 unresolved-orange** partition. The in-progress permanent renderer repair remains tracked in private decomp [issue #624](https://github.com/deucebucket/infamous-decomp/issues/624).

## Completed issue #80 — substantial jacket-and-arms component

Entry time: **2026-08-23, 4:33:43 AM CDT (America/Chicago)** — render creation and immediate publication.

![Unlit preview of Zeke jacket-family record 534628 at -58 degrees](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-jacket-record-534628-unlit-preview-neg58.png)

![Unlit preview of Zeke jacket-family record 534628 at 35 degrees](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-jacket-record-534628-unlit-preview-035.png)

![Unlit preview of Zeke jacket-family record 534628 at 145 degrees](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-jacket-record-534628-unlit-preview-145.png)

![Strict unlit material audit for Zeke jacket-family record 534628](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-jacket-record-534628-strict-unlit-neg58.png)

### RR — Really Readable rundown

- **What happened:** page-two event 3 binds source record **534628** to shader UV input 9 / `TEX0` and the exact `Zeke_Jacket_N/A/S/C` family. The full source record is **661 vertices / 1002 triangles**.
- **What the picture proves:** this record visibly contains a substantial upper-body garment assembly: jacket torso, lapels, star patch, sleeves, and geometry ending at the hands. It is much larger than record 536488's two small jacket-family detail islands.
- **Why it is still provisional:** the runtime draw proves this material on **492 triangles** and leaves **510 material-unobserved**. Preview mode makes all 1002 triangles readable by extrapolating the observed family; it does not silently convert that into exact full coverage.
- **What remains open:** exact human-readable sub-piece ownership inside the record, how it joins the head/lower body/accessories, whether other material passes cover the unobserved half, authored 4×/PBR semantics, bones/weights, RPCS3 reverse packing, and native import.
- **What happens next:** publish additional angle checks, retain the strict material partition, and continue to the independently proved packs component without withholding any valid view.

Exact image receipts: -58° **1,244,005 bytes**, SHA-256 `1db53a3d713c3c1286f6c4fb1dd53000dc1763f0f444c7a8eb9430c2300c8a0d`; 35° **1,177,210 bytes**, `5a59340fcc23aa72de763193ae9ae59515244d4b11af90efb607c46a4ee6c580`; 145° **1,126,462 bytes**, `3ad7432538961d5e76927d09cf03a99a08d6ef090edaeb4e8dcdf401996af504`. All are 1600×1200, Blender 5.2.0, accepted unlit route. Deterministic preview GLB A/B is SHA-256 `68e5cf9eff063ee597976a714a726564c545d0ec5cce4cab8993922edfd35ee8`; receipt A/B is `7ee821e432196f9dc51b82182dde75aedfa9dbee62000dffa37378229683fdf7`. Strict GLB A/B is `78dd2b52ac0d6e5a40732b990e057d4c89f3b0202388a565d16d8ef15bf0cb3f`; strict receipt A/B is `dd51c1b0bb49c6d303c50c03ae388e40b79c85f54ebb8c19fba69326bee63426`. Raw GLBs and retail images remain private/operator-owned outside Git.

The strict unlit image is **1,227,606 bytes**, SHA-256 `cfc44e17f58d2322911b61375c146a98904da4b3ad163fe5d0879c237abc4d3d`. It was created by the in-progress permanent mixed-material repair tracked in private decomp issue #624. Exact textured-versus-orange partition is visual audit evidence only; it does not make unobserved triangles invalid or prove their eventual material.

## Completed issue #80 — first exact Zeke head-family render

Entry time: **2026-08-23, 4:30:27 AM CDT (America/Chicago)** — render creation and immediate publication.

![Unlit preview of Zeke head-family record 536280 at -58 degrees](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-head-record-536280-unlit-preview-neg58.png)

![Unlit preview of Zeke head-family record 536280 at 35 degrees](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-head-record-536280-unlit-preview-035.png)

![Unlit preview of Zeke head-family record 536280 at 145 degrees](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-head-record-536280-unlit-preview-145.png)

![Strict unlit material audit for Zeke head-family record 536280](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-head-record-536280-strict-unlit-neg58.png)

### RR — Really Readable rundown

- **What happened:** the existing permanent lineage and material exporters accepted page-two event 11 / source record **536280**. The exact record has **277 vertices / 404 triangles**, shader-proved half3 UV input 9 at byte 4, fragment `TEX0`, and four uniquely named `Zeke_Head_N/A/S/C` retail images.
- **What the picture proves:** the geometry visibly contains a face profile, hairline, neck, and adjoining skin surface, while the UVs address coherent retail head imagery. This is much stronger than the earlier anonymous screenshot-space silhouette.
- **Why this is still a preview:** the exact runtime index subset proves the head family on **174 triangles** and leaves **230 material-unobserved** in this record. Preview mode extrapolates the observed family over those 230 faces for readability; the GLB and receipt retain that limitation.
- **What remains open:** a `Zeke_Head` texture family does not prove this record alone is the complete head. Other face/eye/mouth/hair/accessory passes, exact assembly placement, seams, normals, authored 4×/PBR, bones, rigging, RPCS3 reverse packing, and native import remain separate gates.
- **What happens next:** publish the other useful angles, retain a strict observed/unobserved audit view, then render the separately proved jacket and packs records without delaying any valid frame.

Exact image receipts: -58° **1,156,041 bytes**, SHA-256 `7b1f9809852cd57f7637338b5a3b6c14c6982e776a35c39cb927866210f44a14`; 35° **1,075,189 bytes**, `b0824cf8b3e1ee0b8b442248ed633b572355a279d858aa4f3caa83cb4a15e566`; 145° **1,129,228 bytes**, `9681d51bf708033bfb4a9ad29cb90f3ebc1da2ad9809a4657dbb81664f82d0a0`. All are 1600×1200, Blender 5.2.0, accepted `--unlit-base-color --light-energy-scale 0 --exposure 2` route. The deterministic preview GLB A/B pair is SHA-256 `75cc5672d5338a47b9d70aadcd4071742d07e567d9da4fcd763a4c9b754d4040`; its payload-free receipt A/B pair is `e5d13dab42bdf9020138b249b0f6835c7b1928fdf209c0137114827af4fba5ab`. The raw GLB and retail images remain private/operator-owned outside Git.

The strict unlit audit followed at **4:46:02 AM CDT**: **1,158,428 bytes**, SHA-256 `01cfbb89c90cbff7190008539ec962dd6eeb58440e1e672da0c723c82d4f9d88`. It shows the exact **174 textured / 230 unresolved-orange** partition. This is coverage truth, not a claim that the orange portion is bad geometry or that the clean preview is final material proof.

## xpp-tool 2.28.0 — complete four-map jacket-family export and first renders

Entry time: **2026-08-23, 4:06:47 AM CDT (America/Chicago)** — first render creation and immediate publication. Completion update: **4:22:04 AM CDT**.

![Unlit record-536488 jacket-family component at -58 degrees](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-jacket-event5-unlit-angle-neg58.png)

![Unlit record-536488 jacket-family component at 35 degrees](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-jacket-event5-unlit-angle-035.png)

![Unlit record-536488 jacket-family component at 145 degrees](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-jacket-event5-unlit-angle-145.png)

### RR — Really Readable rundown

- **What happened:** the merged permanent exporter consumed the 2.27 lineage and produced two final byte-identical **513,796-byte GLBs**. Each contains all **26 vertices / 24 triangles**, the exact UV layer, and all four shader-selected `Zeke_Jacket_N/A/S/C` retail images. `C` and `N` receive only the existing display wiring; `A` and `S` are embedded and explicitly unassigned.
- **What the picture proves:** the recovered UV coordinates address coherent, non-random retail imagery on both geometry islands. Every triangle in this record belongs to the exact runtime material draw, so there is no orange/unobserved remainder.
- **Why it looks like two floating scraps:** this is one anonymous packed geometry record rendered alone in its source-space diagnostic coordinates. Texture-family ownership does not make it the whole jacket. The separated islands may be small garment details or one pass; exact part naming and full-character placement remain unproved.
- **What happens next:** preserve this finished component in the canonical inventory, independently prove the native meaning of `A` and `S`, and repeat this durable chain over the remaining Zeke records. Assembly still waits for exact placement/identity evidence; renders never wait for assembly.

[Issue #78](https://github.com/deucebucket/infamous-xpp-textures/issues/78) is closed **COMPLETED** through self-reviewed, merged [PR #79](https://github.com/deucebucket/infamous-xpp-textures/pull/79). Source commit [`0435e75fd0f863aa8afef69612cddb1353c42bf7`](https://github.com/deucebucket/infamous-xpp-textures/commit/0435e75fd0f863aa8afef69612cddb1353c42bf7) merged as [`0dc3d880fb659209e656ae88962b9d72496e4099`](https://github.com/deucebucket/infamous-xpp-textures/commit/0dc3d880fb659209e656ae88962b9d72496e4099). The topic branch is pruned locally and remotely.

The final GLB C/D pair is **513,796 bytes**, SHA-256 `bd364627c4bd2e57cb7088320859d1839e5b67fa4d3d91acd487646ea83e3c47`. Its payload-free report C/D pair is **5,818 bytes**, SHA-256 `a208e1335c10ea5fb27585ede1499af26f075ddce57bc491d91ab9ce5815f09e`. The report records four embedded shader-bound images, display-assigned `C/N`, unassigned `A/S`, **24 observed / 0 unobserved triangles**, and no native-PBR claim. The installable 2.28.0 wheel is **196,356 bytes**, SHA-256 `c649fff162f5bc9b4ed1275da7ae93d0bbe2beb49c2c5f3884ed38ada87db71d`. Verification passed **6 focused / 223 full tests**, a deliberately reversed sampler-input test, wheel build, diff check, and attribution scan.

Exact visual receipts: -58° **987,141 bytes**, SHA-256 `81bcab81c3e73d1ff0b769a5dbdd237ccf9cf3f31320a517121cb485b04dbba0`; 35° **983,540 bytes**, SHA-256 `ed546f9624912b32761b9c127fe3d5ab532a3f7f68f0aec0ceec45b1f451e271`; 145° **994,118 bytes**, SHA-256 `cf389fbef50eae7e99e4af971d3e4b18a7f54d412e1a2b188eb8415ccc3d812c`. All are **1600×1200**. Blender 5.2.0 used the maintained `--unlit-base-color --light-energy-scale 0 --exposure 2` route. One preliminary launcher invocation used a Flatpak-internal relative script path, exited nonzero before importing the GLB, created no output directory, and contributed no asset evidence. The corrected absolute-script invocations produced these images.

This is a progress render, not a beauty render, full jacket, full Zeke, authored PBR, 4× material, rig, RPCS3 mod, or native-decomp import. The raw GLB and retail images remain private/operator-owned outside Git and the wiki.

## xpp-tool 2.27.0 — packed-source fix proves a second Zeke material chain

Entry time: **2026-08-23, 3:58:17 AM CDT (America/Chicago)** — merge completion and wiki publication.

[Issue #76](https://github.com/deucebucket/infamous-xpp-textures/issues/76) is closed **COMPLETED** through self-reviewed, merged [PR #77](https://github.com/deucebucket/infamous-xpp-textures/pull/77). Source commit [`87dee7d`](https://github.com/deucebucket/infamous-xpp-textures/commit/87dee7d) merged as [`484699763712dc0de14ecce62643970d6351322e`](https://github.com/deucebucket/infamous-xpp-textures/commit/484699763712dc0de14ecce62643970d6351322e). The topic branch is pruned locally and remotely.

### RR — Really Readable rundown

#### What happened?

The next source-bound Zeke component uses a **10-byte** packed row:

1. attribute 3 contributes four bytes at byte 0;
2. attribute 9 contributes three half-floats / six bytes at byte 4;
3. together they exactly cover the row without a gap or overlap;
4. only this descriptor order keeps all half-float values finite;
5. the vertex shader carries attribute 9 X/Y to output register 7;
6. the fragment shader reads that output as `TEX0` for all four target samplers.

The prior command used the renderer's padded host-upload rule, where a half3 may occupy eight host bytes. That rule is correct for preparing some PC GPU buffers but wrong for measuring this original packed XPP stream. It made the real row appear to require **4 + 8 = 12 bytes** and rejected it. Version 2.27 uses the source-proved **4 + 6 = 10-byte** guest layout while leaving conservative rules unchanged for unproved formats.

#### What does it mean?

We now have the second machine-checkable Zeke material chain:

- XPP record **536488**;
- **26 vertices**, **72 indices**, **24 triangles**;
- one exact source stream, SHA-256 `944f0eac05297fc4a7b1aa98d1a7fe82f6f70959d001e2c0c4890f5596badc97`;
- UV input 9 at byte 4, with observed X/Y bounds **0.217041015625–0.98974609375** and **0.01409912109375–0.619140625**;
- sampler 0 → `Zeke_Jacket_N.psd`;
- sampler 1 → `Zeke_Jacket_A.psd`;
- sampler 2 → `Zeke_Jacket_S.psd`;
- sampler 3 → `Zeke_Jacket_C.psd`.

Unlike the hair draw's **275 proved + 19 unobserved** triangle split, this runtime index list exactly matches the complete 24-triangle retail component. There is no material-unobserved triangle remainder inside this record.

#### Why is a full character still hard?

This result solves **material wiring**, not **assembly identity**. The GPU draws Zeke as batches, and the XPP stores anonymous geometry contracts beside named texture families. Knowing that this batch samples `Zeke_Jacket` still does not prove whether the geometry is a collar, clasp, jacket panel, strap-adjacent detail, or another pass. A complete editable character requires every piece to be found exactly once, placed in common object space, assigned the right UV/material state, and reconciled with bones, weights, LOD/state variants, glasses, book, clothes, hands, feet, and gear. That is why a recognizable fragment can arrive early while a trustworthy full Blender character takes longer.

#### What happens next?

Extend the permanent material exporter from the hair `C/N` pair to this four-texture family. `A` and `S` remain retail suffixes until a separate shader/material-state proof establishes their channel behavior; they are not silently converted into PBR alpha or specular maps. Any valid component render publishes immediately. The component then joins the canonical Zeke assembly inventory without being mislabeled as a full jacket or full character.

### Exact receipts

| Receipt | Exact result |
|---|---|
| Feature / merge | `87dee7d` / `484699763712dc0de14ecce62643970d6351322e` |
| Source record | offset `536488`; 26 vertices; 10-byte stride; 72 indices / 24 triangles |
| Vertex / fragment programs | `e82a77697d84e0dba1e6dea4f547516cfb297ba7cda0865989b02a42bc981ef0` / `586ed93209b0a92cf9077bd066bd45567c5f3fb2c125d2e7711330d6cfd228eb` |
| Packed layout | attribute 3: byte 0 / 4 bytes; attribute 9: byte 4 / 6 bytes; 1 of 2 permutations finite and complete |
| Deterministic report | 8,450 bytes; SHA-256 `ef38d50983af2ab79f18a60def0f54bd91794da198b3fa07862930eb0bf678e9`; two publications byte-identical |
| Wheel | `infamous_xpp_textures-2.27.0-py3-none-any.whl`; 194,856 bytes; SHA-256 `5ccd03942d1fc3d16be60c36a5a261df5ab4f8559ca48c1b9d8748ee0913b5c9` |
| Verification | 6 focused / 221 full tests; wheel build; `compileall`; diff and attribution checks |

The report is payload-free: it stores identities, counts, names, bounded numeric summaries, and lineage tokens, not XPP, vertex, index, shader, or texture bytes. This offline gate changed no emulator, game archive, profile, launcher, guest memory, or Blender asset. It created **no render**, so no image was withheld. The accepted unlit hair trio remains the visual baseline until the four-map exporter creates the next honest component view.

## Unlit base-color diagnostic — shine removed, UV/material seam retained

Entry time: **2026-08-23, 01:34:13 AM CDT (America/Chicago)** — final-code
three-angle render and immediate publication.

Private decomp [issue #622](https://github.com/deucebucket/infamous-decomp/issues/622)
closed through merged [PR #623](https://github.com/deucebucket/infamous-decomp/pull/623),
source `4340daa0`, merge `8ff9f061`. Exact-head CI run `32623320990` and an
approving review pass. The image result published at creation time rather than
waiting for source review; this update records its final accepted identity.

![Unlit Zeke hair base-color diagnostic at -58 degrees](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-hair-unlit-basecolor-angle-neg58.png)

![Unlit Zeke hair base-color diagnostic at 35 degrees](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-hair-unlit-basecolor-angle-035.png)

![Unlit Zeke hair base-color diagnostic at 145 degrees](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-hair-unlit-basecolor-angle-145.png)

### RR — Really Readable rundown

- **What changed:** the permanent diagnostic keeps the imported Base Color source
  and exact UV graph, then routes only that color through an emission shader. Studio
  lights, generated normals, the normal texture, alpha, metallic, roughness, and
  specular response cannot affect the hair.
- **What the pictures prove:** the white shine and broad half-light split disappear
  at all three angles. Those defects came from lighting/normal/material response in
  the review setup, not from retail base color.
- **What is still actually wrong:** the hard seam and conflicting strand directions
  remain while unlit. That defect lives in the surviving base-color/UV/material
  assignment. One proved draw covers 275 triangles; the other 19 faces are still
  presentation-only extrapolation.
- **Why this is not a beauty or PBR render:** unlit mode intentionally throws away
  light response to answer one diagnostic question. It is not the final hair shader,
  authored PBR, 4× texture work, full hair assembly, full Zeke, or an emulator mod.
- **What happens next:** locate the additional material/pass/state evidence for the
  19 faces and check whether other Zeke hair records participate. Once coverage and
  UV assignment are proved, return to a calibrated lit/PBR review.

Final-code PNG receipts: -58° **1,164,524 bytes**, SHA-256
`4771de26fd4aceb2a4ca56ac648a4d1e31d87e8d38c42a470f45046b237b024d`;
35° **1,247,772 bytes**, SHA-256
`3285d202b2d1e6fd822a1e5553ce5b8b60053b4d70cb2655c489231a4fe2d70a`;
145° **1,226,872 bytes**, SHA-256
`a725d464e6dbe74c3b03998805287f1a8dbc028845fb44131ac9a5c690133466`.
Blender 5.2.0 rendered 1600×1200 with light energy 0 and exposure 2. A repeated
-58° invocation refused the occupied output, exited 1 with Blender
`--python-exit-code 1`, and left the original hash unchanged.

## xpp-tool 2.26.0 merged — superseded lit multi-angle audit exposed the defect

Entry time: **2026-08-23, 01:19:15 AM CDT (America/Chicago)** — merge completion and immediate multi-angle publication.

[Issue #74](https://github.com/deucebucket/infamous-xpp-textures/issues/74) is closed **COMPLETED** through self-reviewed, merged [PR #75](https://github.com/deucebucket/infamous-xpp-textures/pull/75), source [`2dc3306401683909b96edf929591977662a5ef87`](https://github.com/deucebucket/infamous-xpp-textures/commit/2dc3306401683909b96edf929591977662a5ef87), merge [`0d878c0f1afd64b1464c17a9b3b9b56a8cc605fc`](https://github.com/deucebucket/infamous-xpp-textures/commit/0d878c0f1afd64b1464c17a9b3b9b56a8cc605fc). The branch is pruned locally and remotely.

The two lit images from this checkpoint remain in wiki Git history and by exact
receipt below. They are no longer embedded because the later unlit A/B proved that
their uneven brightness was confounded by lighting and generated-normal response.

### RR — Really Readable rundown

- **What was fixed:** xpp-tool now owns the strict 275-face material proof, the 19-face unresolved remainder, and an explicitly extrapolated clean-preview mode. The decomp review renderer separately merged its opt-in imported-material preservation switch through private issue #620 / PR #621, so it no longer adds fake metallic shine.
- **Why the new angles still look patchy:** removing fake shine exposed the asset truth instead of solving it. The broad light/dark rectangles and abrupt seams rotate with the mesh, so they are not a camera-only illusion. The current one-draw binding does not prove a final material assignment for every face, and diagnostic position/normals/alpha/state remain open.
- **What the images prove:** the exact retail topology, shader-proved UV rows, embedded named images, imported normal link, and matte material survive Blender from multiple directions. They also prove this component is not ready to call visually correct.
- **What this is not:** neither angle is full Zeke, a full hair solution, authored PBR, 4× textures, a rig, an RPCS3 mod, or a native-decomp import. The ugly parts are published because progress renders do not wait for beauty.
- **What happens next:** find the other draw/material/pass that explains the 19 faces and audit UV/alpha/state across the patch boundaries. Only then promote full-record material coverage and repeat the same permanent chain over the other 15 Zeke geometry contracts.

Exact angle receipts: angle 035 **1,930,091 bytes**, SHA-256 `a4c68a4450626273dc66974be90ea083168b228613b7846090ff2ecfe4b12bf8`; angle 145 **1,930,747 bytes**, SHA-256 `33b4433605f146690ec7adaf0ae880b424f245339309adfb3f2ff408edda08d7`. Both use Blender 5.2.0, the merged imported-material code path, 1600×1200 output, camera-relative lights, exposure 0.5, and light scale 0.0005. Two earlier preflight renders used the historical light scale and overexposed the object; they are retained locally as setup failures but are not evidence of asset behavior.

Verification: changed-file Ruff passes, `compileall` passes, **219 tests pass**, strict A/B GLB/report and preview A/B GLB/report are byte-identical, diff and attribution scans are clean. No game payload, GLB, texture sheet, XPP, shader, private path, or generated model entered Git. The wiki publishes only the review PNGs and payload-free facts.

## Live issue #74 current visual — matte full-record preview without hidden proof promotion

Entry time: **2026-08-23, 01:01:12 AM CDT (America/Chicago)** — preview render creation and immediate publication.

The lit preview remains in wiki Git history but is no longer embedded; the current
unlit trio above is the honest material/UV diagnostic.

### RR — Really Readable rundown

- **What happened:** the permanent exporter now has two explicit policies. `observed-only` is the proof/audit view: 275 retail-material faces and 19 orange unbound faces. `preview-full-record` applies the observed hair material to all 294 exact retail triangles so the object can be judged without warning patches.
- **Why this is honest:** the clean preview's receipt retains `full_topology_material_coverage=false` and `unobserved_material_preview_extrapolated=true`. The picture is useful and visually complete, while the report refuses to turn the 19 inferred assignments into evidence.
- **What the picture shows:** the imported metallic `0`, roughness `1`, color map, normal-map connection, alpha graph, exact topology, and shader-proved UV rows survive Blender import. The old chrome appearance is gone.
- **What remains open:** some gray transitions remain visible in the underlying material/UV result. Their cause must be isolated among alpha handling, another material/pass/state, diagnostic position meaning, or UV convention. Full Zeke, recovered retail normals, 4×, PBR, rig, reverse packing, and native import remain false.
- **What happens next:** publish more matte angles as created, compare the strict and preview modes, and find the missing material/state coverage before any full-record material promotion.

Deterministic preview A/B GLB: **177,084 bytes**, SHA-256 `39d8773b4deecaff5ebcf6cabae3b5e5b19b14a6030f47d3b3e56f95c0e71f6b`. Preview A/B report SHA-256 `d1261f53a968e3720b805796ac50db39e84e5ef7e8b3b6c88f8e7651e7e928a8`. Render: **1,896,008 bytes**, SHA-256 `8f4e3ebaf85db68772482ca82dfd9c27f8ef68b6412e8db250c965092a2adb1f`. No game payload is published.

## Live issue #74 correction — imported material preserved and exact triangle scope exposed

Entry time: **2026-08-23, 12:55:02 AM CDT (America/Chicago)** — corrected render creation and immediate publication.

![Corrected matte hair with the exact observed material subset and orange unobserved faces](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-hair-preserved-material-observed-subset.png)

### RR — Really Readable rundown

- **What happened:** the first three progress images were rendered through the decomp review tool's historical rigid-vehicle presentation, which rebuilt every imported material with metallic `0.18` and roughness `0.48`. That was the shine. The in-progress permanent renderer switch now preserves the imported GLB graph: metallic `0`, roughness `1`, exact color texture, imported normal-map link, and alpha handling.
- **What the topology correction found:** the full retail record has **294 triangles**, but the exact shader/material event draws **275** of them. Exact triangle-multiset subtraction proves every observed triangle belongs to the full record and leaves **19** full-record triangles not observed by this material event. The exporter now writes two primitives: retail hair C/N on the 275 proved faces and orange unlit diagnostic clay on the 19 unproved faces.
- **What the new picture means:** the hair itself is no longer falsely chrome-like, and the bright orange patches are not damage or a guessed repair. They deliberately show where this exact draw cannot authorize the hair material.
- **What remains unknown:** the 19 faces may use another material, another pass, another state, or simply be absent from this draw. Vertex-position meaning, recovered retail normals, full character, rig, 4× textures, authored PBR, RPCS3 reverse pack, and native import remain open.
- **What happens next:** finish both permanent issue/PR tracks, publish every corrected angle immediately, and find the material event(s) that cover the orange faces before promoting full-record material coverage.

Corrected deterministic A/B GLB: **178,024 bytes**, SHA-256 `1a2a3eaa8229a2c870b99793996dd948db108397c42f83db5360f0ca018f0b68`. Corrected A/B report: SHA-256 `81e24c77402524c7d7739dfdec4d627158df99eb9b7afaaf46b515f004f3944f`. Render: **1,926,801 bytes**, SHA-256 `0ab98e0860b6540c77d367770e40abec91a63e504c2aedb3e6017835885fbe23`. The renderer fix is tracked separately in private decomp [issue #620](https://github.com/deucebucket/infamous-decomp/issues/620); the exporter remains in public [issue #74](https://github.com/deucebucket/infamous-xpp-textures/issues/74). No GLB, texture sheet, XPP, shader, index payload, or other game data is published here.

## Live issue #74 visual checkpoint — first proved-UV retail-material hair render

Entry time: **2026-08-23, 12:35:18 AM CDT (America/Chicago)** — render creation and immediate publication.

**Rejected presentation retained for history:** all three images below used the rigid-vehicle metallic override. They are not the current material view and are intentionally absent from the wiki Home page. Their files remain only so this failure cannot be forgotten or repeated.

The rejected shiny PNG files remain in repository history and the exact receipts below, but they are no longer embedded anywhere in the current wiki pages.

### RR — Really Readable rundown

- **What happened:** the in-progress permanent `character-material-export` command consumed the merged 2.25 lineage, exact retail XPP, and immutable runtime bundle. Two builds produced byte-identical **176,524-byte GLBs** with **184 vertices, 294 triangles, one `TEXCOORD_0` layer, generated inspection normals, and two embedded retail images**. Blender 5.2.0 imported and rendered the first GLB through the existing maintained decomp review renderer.
- **What the picture proves:** the exact retail hair color image is addressing the recovered hair topology through the shader-proved UV rows. It is no longer a clay-only component or a manually guessed texture assignment.
- **What the pictures do not prove:** vertex attribute 0 remains the explicitly labeled position hypothesis. The review normals are generated from triangles, not recovered retail normals. The two new angles expose a sharp transition across the shell. The exact UV lineage survives, but coordinate convention, diagnostic position meaning, alpha/material behavior, and a real atlas seam must now be isolated instead of visually “corrected.” Native PBR semantics, full Zeke, 4× textures, rigging, RPCS3 repack, and native import remain open.
- **What happens next:** finish permanent tests/docs and issue → PR → review → merge for [issue #74](https://github.com/deucebucket/infamous-xpp-textures/issues/74), inspect more angles for orientation/seams, and publish each valid view immediately. The image never gates the code receipt and the code receipt never delays the image.

Render receipts: first **1,869,877 bytes**, SHA-256 `86afba8f4e98378e1dd67d3e1ae137f4027b2c6335abfab1b30732fa60c124d6`; angle 035 **1,889,186 bytes**, SHA-256 `744832a6d954fe568518bbf0f164e3c1e82f8553ace0661f97e3f64f9f9ab9ea`; angle 145 **1,912,356 bytes**, SHA-256 `82dd00fc8fb94d94e6792ca8623fd19cd606d4d80627be951a41cc028594feb9`. Current deterministic GLB SHA-256 `dfb578f4cf865d65030cd52148861d9cf69b5b416b2f10fa3db71f8bbd430d12`. These are pre-merge checkpoints and may be superseded by the reviewed release build. No GLB, texture sheet, XPP, shader, or game payload is published in the wiki.

## xpp-tool 2.25.0 — permanent Zeke geometry-to-UV-to-texture lineage

Entry time: **2026-08-23, 12:17:54 AM CDT (America/Chicago)** — public merge completion.

[Issue #72](https://github.com/deucebucket/infamous-xpp-textures/issues/72) is closed **COMPLETED** through self-reviewed, merged [PR #73](https://github.com/deucebucket/infamous-xpp-textures/pull/73), merge [`a3134e7905a8f7cafabffb3616b668049dbcc2bc`](https://github.com/deucebucket/infamous-xpp-textures/commit/a3134e7905a8f7cafabffb3616b668049dbcc2bc). The reusable command and tests are registered in the permanent tool inventory; the topic branch was pruned locally and remotely.

### RR — Really Readable rundown

#### What happened?

The permanent `character-uv-texture-binding` command joined evidence that previously sat in separate piles:

1. XPP record **533752** supplies one exact **184-row × 8-byte** stream.
2. That stream has two packed descriptors. Only one ordering completely tiles the stride while keeping its half-float values finite: attribute 3 at byte 0 and attribute 9 half2 at byte 4.
3. Component-level vertex-shader lineage proves input 9 X/Y reaches vertex output register 7.
4. RPCS3's actual RSX mapping identifies output 7 as fragment `TEX0`.
5. Both target fragment `TXB` instructions directly use that `TEX0` coordinate.
6. Their exact runtime prefixes map uniquely to `Zeke_Hair_N.psd` and `Zeke_Hair_C.psd`.

Observed attribute-9 bounds are U **0.005100250244140625–0.994140625** and V **0.0287017822265625–0.7763671875**. Sampler 0 maps to descriptor 20 `Zeke_Hair_N.psd`, mip level 7, 174,760 prefix bytes, 512×512 format `0x86`. Sampler 2 maps to descriptor 8 `Zeke_Hair_C.psd`, mip level 6, 87,376 prefix bytes, 256×256 format `0x88`.

#### What does it mean?

We no longer merely have a plausible hair mesh and plausible hair textures near one another. We have the exact coordinate wire the game uses between them. That makes a correctly texturable Blender component possible and gives the later reverse packer and native importer one common, machine-checkable material record.

#### What is reconstructed instead of captured?

The older v4 capture stored descriptor type, component count, and stride but did **not** directly serialize byte offsets. The tool reports that limitation. It accepts byte 4 only because both descriptors must completely tile the exact eight-byte row and the reversed order interprets the leading `0xff` bytes as non-finite half floats. If more than one valid layout survives, the command fails instead of guessing.

The `C` and `N` suffixes are preserved as retail names. They are not promoted to a native PS3 PBR contract. A color/normal material interpretation remains a bounded next-gate hypothesis until the exporter and render validate it.

#### Why is the native mod lane easier per asset but longer up front?

For RPCS3, the asset must be converted back into the exact XPP/PSARC shape the retail executable expects, including its fixed allocation and format behavior. For the native decomp, we can eventually define an importer around the canonical mesh/UV/material/skeleton manifest itself. That removes repeated retail-container archaeology from each later mod.

The catch is that the native asset/resource loader, material system, renderer, and enough gameplay integration must exist first. Therefore native mods are likely **easier per finished asset**, not magically closer today. The short delivery goal remains a harmless reversible RPCS3 mod; the same canonical asset is retained for the longer native goal.

#### What happens next?

The next bounded gate writes the proved half-float coordinates as a deterministic GLB `TEXCOORD_0` accessor, binds the exact retail hair color/normal family, and publishes the first honest textured progress render immediately. After that, the same proof must be repeated across Zeke's remaining pieces, materials, orientation, rig/state/LOD, and completeness inventory. One recognizable hair piece never becomes “full Zeke.”

### Exact receipts

| Receipt | Exact result |
|---|---|
| Source / merge | `9d4e93b6cdeb9adf71f76db7364381899709b195` / `a3134e7905a8f7cafabffb3616b668049dbcc2bc` |
| First geometry record | offset `533752`; **184 vertices**; **8-byte stride** |
| Exact source stream | SHA-256 `e287640998f04e8a7bb2d8d7b26b952e54cde9ccc4a2fee668d5069af91940bc` |
| Vertex / fragment programs | `200c9d39f2bfe79187915711fbfe632108bb936ac3ad2479173eb725aac4716f` / `b401b2094db8532f9a79cab5e458c5a2e39840fb9e3508e4663f5ea7d85d52ef` |
| Runtime texture prefixes | sampler 0 `eaa3dad8b30333a2267ebc7dbbf2047f0d2d4821b88a6771c718593611d472a2`; sampler 2 `ae6113a0cefd2a779c246f2a4d23eaed41550f9eb75f771232ab83ec6bea4cf6` |
| Deterministic report | **9,668 bytes**; SHA-256 `281c6f4947d8793e86817c9725f477ba9f285601baa4fef7f9e27bb2fbfcd962`; two final runs byte-identical |
| Verification | changed-file Ruff lint; `compileall`; **11 focused / 215 full tests**; diff and attribution/secret-language scans |

The report contains hashes, counts, names, bounded numeric summaries, and lineage tokens only. No XPP, texture, shader, vertex, index, game payload, proprietary path, address, or render entered Git or this wiki. This offline gate did not touch RPCS3 source, runtime, launcher state, guest memory, or archives. It created no render, so there is no new image to publish or withhold.

## xpp-tool 2.24.0 — canonical completion inventory and independent delivery lanes

Entry time: **2026-08-22, 11:39:44 PM CDT (America/Chicago)** — merge completion.

[Issue #70](https://github.com/deucebucket/infamous-xpp-textures/issues/70) is closed **COMPLETED** through self-reviewed, merged [PR #71](https://github.com/deucebucket/infamous-xpp-textures/pull/71), merge [`07303acc13a393074fc19c9eb6aadc9210cca101`](https://github.com/deucebucket/infamous-xpp-textures/commit/07303acc13a393074fc19c9eb6aadc9210cca101). The feature commit is [`9e6a25c5d29a7a3aadb9b719cec395ec643d2b9b`](https://github.com/deucebucket/infamous-xpp-textures/commit/9e6a25c5d29a7a3aadb9b719cec395ec643d2b9b), the [self-review](https://github.com/deucebucket/infamous-xpp-textures/pull/71#issuecomment-5384246506) found no blocker, and the feature branch was pruned locally and remotely.

### RR — Really Readable rundown

#### What happened?

The new maintained `asset-completion-inventory` command reads four exact authorities without importing their payloads into Git:

1. the decomp graphics/assets tally;
2. the 57-row owner-held retail static-GLB manifest;
3. a metadata-only snapshot of the owner-held gallery tree;
4. the complete BCUS/NPUA Zeke census selected for the first unfinished batch.

Every input is a bounded regular non-symlink file with a required SHA-256 pin. The command validates declared counts, successful GLB receipts, safe relative output paths, duplicate claims, candidate identity in both census targets, and unique canonical record IDs. It strips private contact paths, keeps game/model/texture/render bytes outside the report, and writes deterministic JSON only to a new path.

The earlier tally said “20 finished 8K renders.” Exact reconciliation shows that means **20 gallery files**, not 20 asset renders:

| Evidence class | Exact result |
|---|---:|
| Successful retail static GLB exports | **57** |
| Unique 8K asset renders | **19** |
| Gameplay screenshots in that total | **1** |
| Duplicate gallery file entries | **1** (`swat-rifle-8k.png`) |
| Exact normalized render-to-GLB joins | **9** |
| Unresolved render subjects | **10** |
| Corrected texture records | **15,437**; tally says **98.1% good** |
| Character renders | **0** |
| Canonical/evidence records | **68** |
| Whole-asset verdicts | **0 complete / 58 partial / 10 unknown** |

#### What does it mean?

The inventory prevents duplicate work without lowering the definition of done:

- a proved retail static GLB skips only `retail_static_glb_export`;
- an existing 8K PNG skips only `existing_8k_gallery_render`;
- the gameplay screenshot is evidence of the running game, not a model render;
- the duplicate file is recorded once and does not inflate render coverage;
- a render joins a static model only under case-insensitive exact alphanumeric stem identity after removing terminal `8k`/`pbr` tags;
- ambiguous, suffix-only, or composite names remain unresolved.

No GLB or PNG is promoted to complete orientation, alignment, piece coverage, UV/material correctness, skinning, 4×/PBR, RPCS3 round trip, or native import. Existing work is protected; missing work stays visible.

#### Why are native mods the longer but eventually easier lane?

Retail RPCS3 mods have to satisfy code we do not control: XPP layout, descriptor/fixup rules, PSARC membership and order, build-local identities, guest memory behavior, and the original loader's assumptions. That is why one apparently simple texture or model replacement can require so much reverse engineering.

The native decomp can eventually read our canonical mesh/material/skeleton record through an importer we define. Once the decomp asset/resource layer and renderer exist, each later native mod should need less format-specific chipping away. The difficult part is reaching that native runtime first. Therefore:

- **near-term priority:** complete editable asset → reversible retail XPP/PSARC → foreground RPCS3 gameplay proof;
- **long-term reuse:** the same canonical record → decomp importer → native runtime proof;
- **dependency rule:** native readiness never blocks the retail emulator result.

#### Why is Zeke the first unfinished batch?

The inventory does not choose him from a loose filename guess. The pinned 2.23 census independently proves:

- the same target package in both builds;
- 31 named texture descriptors per build;
- 16 packed geometry contracts per build;
- 31 / 31 unique cross-build texture identities despite 31 / 31 index reorderings;
- multipart object names;
- false complete-Blender, character-render, RPCS3-round-trip, and native-import gates.

The next work is therefore exact and bounded: bind every geometry record to the named piece inventory, prove UV/material-to-texture selection, prove object-space orientation/alignment and rig/state/LOD relations, export one complete editable Blender asset, then round-trip one harmless retail edit in RPCS3. Native import reuses that record later.

#### What happens to renders?

Nothing waits for a beauty package. Any honest component render, partial assembly, full-body render, face close-up, new angle, or turntable publishes when it exists. A missing render never blocks hashes, counts, reports, screenshots, or another devlog entry. A partial image remains labeled partial. The full Zeke study still means complete body/clothes/hair/gear, multiple close views, 360-degree coverage, retail and 4× textures, and a separately labeled authored-PBR mode.

### Exact receipts and verification

| Receipt | SHA-256 / result |
|---|---|
| Decomp tally input | `4b12fa345f65d21bee2e1b1e6e23f6841564e0af2b48c215cbb21facb2bea763` |
| Retail GLB manifest input | `4ede7af780b8c8d3e582cf6e356a5a07b2dd933f71cc71f84fd88c96fa265efe` |
| Metadata-only gallery snapshot | `cfeaf9f545a9b615e06ed42156bbb0efb58eab916cb0cdb67c74b595f1c13ee5` |
| Zeke census input | `3147038834efd92e38bdfccf3e8cf41be6172c080cbff0866ffd99cc236e3e5f` |
| Final inventory | **139,615 bytes**; `4fa987496ecd55ff7ae402fa5719152151192849f7e6648eb0d6dff67db8740a` |
| Determinism | two final runs byte-identical |
| Tests | **211 passed**; focused inventory **5 passed** |
| Other checks | changed-file Ruff lint/format, `compileall`, CLI help, wheel build, diff check, hash/doc reconciliation |
| Wheel | **174,139 bytes**; `a3068e40ae66bb0f2c52fcdc3472d7203a482c2dd65f789a02c82b286b21e4ab` |

Repository-wide Ruff still reports four pre-existing findings in untouched early files; all changed Python files pass. No model, texture, game payload, render, Drive ID, private contact path, or local path entered Git or the wiki. This metadata-only work created no visual, so there was no new image to publish or withhold.

## xpp-tool 2.23.0 — permanent multipart character/item census

Entry time: **2026-08-22, 11:05:54 PM CDT (America/Chicago)** — merge completion.

[Issue #68](https://github.com/deucebucket/infamous-xpp-textures/issues/68) is closed **COMPLETED** through self-reviewed, merged [PR #69](https://github.com/deucebucket/infamous-xpp-textures/pull/69), merge [`e3bed3f950c3707fcbd661952866776c446b555c`](https://github.com/deucebucket/infamous-xpp-textures/commit/e3bed3f950c3707fcbd661952866776c446b555c). The feature commit is [`edb0cc4360a98313ab9a4b5762d7b046c42dd5c6`](https://github.com/deucebucket/infamous-xpp-textures/commit/edb0cc4360a98313ab9a4b5762d7b046c42dd5c6), the [self-review](https://github.com/deucebucket/infamous-xpp-textures/pull/69#issuecomment-5384128988) found no blocker, and the feature branch was pruned locally and remotely.

### RR — Really Readable rundown

#### What happened?

The new permanent `character-asset-census` command does not assume that one filename, mesh, texture sheet, or draw is a whole character. For one target in each of two builds it:

1. pins both extracted-profile manifests and both ordinal OID manifests by SHA-256;
2. rereads and verifies every declared XPP by byte count and SHA-256;
3. binds every target texture descriptor to its manifest name;
4. counts proved packed geometry contracts without inventing human part names;
5. records aligned named-object references by XPP chunk type;
6. compares exact descriptors plus substantial mip/prefix identities across both complete package corpora;
7. maps cross-build texture identity by content and layout instead of trusting a build-local descriptor index;
8. emits explicit false completion and delivery gates into a deterministic, payload-free report.

The first owned Zeke run produced two byte-identical reports:

| Evidence | Exact result |
|---|---:|
| BCUS profile | **2,296 packages / 1,830,450,040 bytes / 15,437 descriptors** |
| NPUA profile | **2,742 packages / 1,939,494,696 bytes / 16,120 descriptors** |
| Combined census | **5,038 packages / 3,769,944,736 bytes / 31,557 descriptors** |
| Target package per build | **31 textures / 16 geometry contracts** |
| Cross-build texture mapping | **31 / 31 unique identities; 31 / 31 reordered indices** |
| Substantial exact sharing outside target | **0** |
| Substantial partial mip/prefix sharing | **0** |
| Only exact outside-target reuse | one **8-byte 1×1** gray utility descriptor in five other packages per build |
| Final JSON | **366,682 bytes**; SHA-256 `3147038834efd92e38bdfccf3e8cf41be6172c080cbff0866ffd99cc236e3e5f` |

#### What does it mean?

**Proven:** Zeke is multipart. The target package contains named texture families for packs, pants, head, hair, jacket, and a combined hands/feet/collar/glasses surface, plus eye, glasses lookup-strip, offset-map, comic-book, and utility textures. Its aligned object references include names for head, jacket, hair, shoes, glasses, straps, clasps, firearm, and book. All meaningful target texel payloads are self-contained in `male_base_Zeke.xpp` in both builds.

Other packages may still select clothing visibility, animation, state, flavor, or LOD. The negative corpus result says they do not carry another exact substantial copy of these Zeke texture bytes; it does not say those control relationships do not exist.

**Cross-build consequence:** descriptor number is not asset identity. Every one of the 31 matching textures moved to a different descriptor index in NPUA. Content/layout identity and manifest names are the safe oracle; BCUS offsets or indices cannot be copied into the other build.

#### Why is a full textured character still difficult?

The package currently gives us three strong but separate ledgers:

- named objects and props;
- 16 packed geometry records;
- 31 named texture descriptors.

It does not yet give us the missing arrows between those ledgers. We still must prove which object name owns each mesh record, which material references which descriptor family, which UV region belongs to each surface, which pieces are alternate LOD/state/flavor variants, and how the skeleton/weights attach. A filename match cannot safely answer those questions. Guessing would create exactly the failures this project is avoiding: missing feet, duplicate clothing, swapped textures, wrong orientation, and a partial model mislabeled as complete.

#### Why will native mods eventually be easier?

RPCS3 mods must satisfy the retail game: original XPP layout, descriptor order rules, PSARC membership, loader expectations, and runtime memory behavior. A native decomp can define a stable loader for our canonical mesh/material/skeleton manifest and does not need to imitate every historical packing quirk.

That makes each **native mod** cleaner once the native renderer and asset systems exist. It does not make the native decomp itself short: those engine dependencies are the longer road. The project therefore keeps two independent delivery verdicts. Retail-compatible RPCS3 round trip is the near-term goal; native-decomp import reuses the same canonical asset record later and never blocks the emulator result.

#### What happens next?

[Issue #70](https://github.com/deucebucket/infamous-xpp-textures/issues/70) is now complete through the 2.24 entry above. It corrected the 20-file gallery total to **19 unique asset renders + 1 gameplay screenshot**, retained **57 retail GLBs with zero export failures** and **15,437 corrected texture records**, and kept character renders at zero. Only the exact proved work class is skipped. This prevents “all assets” from becoming “redo everything we already have.”

Then the first unfinished character/item batch is selected from evidence. Its canonical record will independently track complete body/pieces, orientation/alignment, UVs, materials, retail and 4× textures, skeleton/weights, state/LOD variants, Blender output, immediate progress renders, RPCS3 reverse pack, and native-decomp import.

### Verification and publication boundary

Verification passed **206 tests**, focused Ruff lint/format, `compileall`, CLI-help smoke, diff check, two byte-identical complete-corpus reports, real profile/package hash validation, and attribution scan. Bounds are 4,096 packages / 8 GiB per profile, 256 MiB per package, 16 MiB workspace/OID inputs, 512-row anchor windows, 20,000 detailed matches, and 2 MiB deterministic new-only output.

No model, GLB, texture payload, private path, or render enters Git or this wiki. This census created no visual, so no image was withheld. Existing partial images remain published; the full-body 4K, closeups, multi-angle views, turntable, retail-versus-4× materials, and authored PBR study publish incrementally only when their real inputs exist.

## xpp-tool 2.22.0 — proper similarity breaks the affine-family tie

Entry time: **2026-08-22, 10:38:43 PM CDT (America/Chicago)** — merge completion.

[Issue #66](https://github.com/deucebucket/infamous-xpp-textures/issues/66) is closed **COMPLETED** through self-reviewed, merged [PR #67](https://github.com/deucebucket/infamous-xpp-textures/pull/67), merge [`21104ea440542b08c1986737ac15e4fef8992954`](https://github.com/deucebucket/infamous-xpp-textures/commit/21104ea440542b08c1986737ac15e4fef8992954). The feature commit is [`5eef48b980c4059263c5851ee03e9240a0af425d`](https://github.com/deucebucket/infamous-xpp-textures/commit/5eef48b980c4059263c5851ee03e9240a0af425d), the [self-review](https://github.com/deucebucket/infamous-xpp-textures/pull/67#issuecomment-5384037212) found no blocker, and the feature branch was pruned.

### RR — Really Readable rundown

#### What happened?

The 2.21 unrestricted affine fit could stretch X, Y, and Z independently. That made several different decode formulas mathematically indistinguishable. Version 2.22 adds a narrower **proper similarity** test: one real rotation, one translation, and one positive uniform scale. It also reports a separate mirrored alternative instead of silently allowing reflection.

`scale-offset-unsigned` now ranks first on both independent stream-1 pairs:

| Record | Proper-similarity R² | Normalized RMSE | R² margin over next candidate |
|---|---:|---:|---:|
| proved 184-vertex Zeke hair | `0.9999999971` | `0.0000091454` | `0.6379963210` |
| exact 26-vertex visible fragment | `0.9912978824` | `0.0222147720` | `0.0192858807` |

#### What does it mean?

One numeric family survives a physically narrower shape-preserving relationship on both records and is effectively exact on proved hair. That makes it the strongest source-position decoder candidate so far.

It remains a candidate. The metric does not execute the retail decoder or prove its coordinate space, so `numeric_family_selected=false` and `position_semantic=false` stay mandatory. UVs, materials, names, skeleton/weights, complete assembly, PBR, RPCS3 injection, and native import also remain separate gates.

#### What happens next?

Prove the candidate against the executed decode arithmetic or an equally direct independent authority, then use separate evidence for the UV and rig streams. The permanent command retains the result; no one-off analysis becomes the final tool.

Verification passed **202 tests**, exact proper/reflected synthetic cases, focused Ruff/format, `compileall`, diff check, and two byte-identical owned reports. The tool serializes metrics and rankings, not transform coefficients or source/runtime vertex rows. This arithmetic-only gate created no render and withheld no image.

## xpp-tool 2.21.0 — packed stream 1 survives a two-record runtime test

Entry time: **2026-08-22, 10:17:14 PM CDT (America/Chicago)** — merge completion.

[Issue #64](https://github.com/deucebucket/infamous-xpp-textures/issues/64) is closed **COMPLETED** through self-reviewed, merged [PR #65](https://github.com/deucebucket/infamous-xpp-textures/pull/65), merge [`9dbaedccff5f26604aca3fc05000fba0f0db9ee0`](https://github.com/deucebucket/infamous-xpp-textures/commit/9dbaedccff5f26604aca3fc05000fba0f0db9ee0). The feature commit is [`efd16a3d8ad397fbdcf7920cdf091869927d68fc`](https://github.com/deucebucket/infamous-xpp-textures/commit/efd16a3d8ad397fbdcf7920cdf091869927d68fc), the [self-review](https://github.com/deucebucket/infamous-xpp-textures/pull/65#issuecomment-5383962709) found no remaining blocker, and the feature branch was pruned locally and remotely.

### RR — Really Readable rundown

#### What happened?

The missing capability was a repeatable way to ask which packed XPP stream actually tracks the exact runtime vertices for the same triangle topology. The new maintained command:

1. selects one proved character record;
2. requires the supplied runtime index bytes to match that record's retail triangle list exactly;
3. hashes the complete runtime `float32x3` buffer and records an explicit contiguous row window;
4. unpacks every eligible three-component source stream under every existing numeric-family hypothesis;
5. measures full three-axis source rank, R-squared, RMSE, normalized RMSE, and maximum point residual;
6. emits only hashes, counts, metrics, rankings, and false semantic gates into a deterministic new-only JSON report.

The first owned run exposed a useful fail-closed correction: record 536488 uses 26 vertices, but its exact capture buffer contains 27 rows. The final command does not silently trim it. It hashes all 27 rows and records that rows **0–25** are the explicit topology-paired window.

The no-tool lane closes as **`returned-with-evidence`** and the capability remains in the durable inventory as `xpp-tool.character-source-runtime-correlate.v1`.

#### What does it mean?

| Record | Independent identity | Vertices / triangles | Top stream | R² | Normalized RMSE | Source rank |
|---|---|---:|---:|---:|---:|---:|
| `533752` | proved Zeke hair | 184 / 294 | 1 | `0.9999999971724675` | `0.000008989444045002873` | 3 |
| `536488` | exact visible fragment; human part name unproved | 26 / 24 | 1 | `0.9943533659580065` | `0.017894691152948963` | 3 |

**Proven:** stream 1 is uniquely top-ranked in both independently topology-paired records, and both stream-1 source clouds have full three-axis rank. The hair fit is effectively exact. This is the strongest evidence yet that stream 1 is the packed source position carrier.

**Inference:** record 536488's larger residual may reflect skinning, another transform, or a slightly different capture boundary. The metric alone does not choose among those explanations.

#### Why did the older side image look flat?

That image rotates post-projection GPU coordinates whose spans are only about **0.240 × 0.390 × 0.00781**. Its third visible dimension is tiny because the camera projection has already collapsed most useful object-space depth. It is like rotating a traced image card, not rotating the original character asset.

The packed source is different: both validated stream-1 datasets vary independently on all three axes. Therefore the flat view does **not** mean only one aspect or one dimension exists in the XPP. It means that particular runtime replay used a thin screen-space fragment/view.

#### Why is this still not a texturable full Zeke?

The candidate numeric families are affine-related. A free affine fit absorbs their different scales and offsets, so all retain the same quality metrics. This command correctly reports them as indistinguishable and leaves `numeric_family_selected=false` and `position_semantic=false`.

UV identity, texture/material assignment, normals/tangents, joint indices, weights, skeleton, hidden/culled geometry, component names, complete-body assembly, 4× texture mode, authored PBR, and a safe reverse-import path all remain separate gates. Hair is the only independently named complete component in this comparison; the 26-vertex record is not promoted to glasses, book, clothing, or body.

#### What happens next?

Constrain the canonical stream-1 scale/offset and coordinate space with source parameters, the known SPU chain, and additional independently paired records. Then rank/decode the remaining packed streams against exact runtime UV/rig evidence. Every usable decoder stays in `xpp-tool`; no one-off script becomes the final path.

### Exact receipts and publication boundary

| Evidence | Exact receipt |
|---|---|
| Retail XPP | 4,548,160 bytes; SHA-256 `c8820fc932d637fb651f8f06c54bc5fa3ae77bfe06346f17fd2b97b1b54d190c` |
| Hair correlation report | two byte-identical runs; 5,266 bytes; SHA-256 `7311178dac90ad5ccb327f02ad473f7ca1f6b14e60edb5e6bca306cc7f924454` |
| Visible-fragment report | two byte-identical runs; 5,992 bytes; SHA-256 `433da1488d9bf5a4e53111932e446769442ca6c4e1256bde6be876ae68200af4` |
| Hair topology / runtime array | SHA-256 `231100e4d154ed8a819829aa92586bc506c3a666a154d76298af8b5044a4a6ab` / `2f251f252cea37855ef79765e64a8a1827df786cf0040f1e08e3c5d14f9d8bb8` |
| Visible topology / full runtime array | SHA-256 `d175b90f5f9eaf53fb68f52ba7159f3dbe1f671cfaa3cb11ecacb29b91f20e4f` / `30b2bec0d2991e04a7e9b62bd178fda808e301d615bc8ea56d55bbd7e5289baf` |
| Permanent implementation / CLI | SHA-256 `6f7714e6f3af5fbd603c4964d48ad859c2cdd360be83b8f724eac13166727f01` / `9489fe6f53ee728778a07d21dae34e293446c6e616051d2f713dd0696b607429` |
| Verification | 201 tests; focused Ruff and format; `compileall`; diff check; deterministic owned A/B; real overwrite exit 1 with original hash preserved |
| Bounds | XPP 64 MiB; runtime index and positions 16 MiB each; report 256 KiB; immutable regular non-symlink inputs; one process; network none; 60-second operator bound; new output only |

No new visual was produced by this arithmetic-only gate, so no render was held back. Existing progress renders remain published immediately. No XPP, runtime array, index payload, vertex values, GLB, private path, or game data is attached.

## xpp-tool 2.20.0 — permanent packed-source diagnostic export

Entry time: **2026-08-22, 9:37:52 PM CDT (America/Chicago)** — merge completion.

[Issue #62](https://github.com/deucebucket/infamous-xpp-textures/issues/62) is closed **COMPLETED** through self-reviewed, merged [PR #63](https://github.com/deucebucket/infamous-xpp-textures/pull/63), merge [`b97186c098fbe5d5d307b72c2711a55998572c9c`](https://github.com/deucebucket/infamous-xpp-textures/commit/b97186c098fbe5d5d307b72c2711a55998572c9c). The feature branch was pruned locally and remotely.

![Packed-source diagnostic angle 000](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-xpp-tool-220-record-536488-source-angle-000.png)

![Packed-source diagnostic angle 090](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-xpp-tool-220-record-536488-source-angle-090.png)

![Packed-source diagnostic angle 210](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-xpp-tool-220-record-536488-source-angle-210.png)

### RR — Really Readable rundown

#### What happened?

The missing capability was a reusable source-space inspection command. The older numeric probe could classify three candidate formula families but could not emit inspectable geometry. A local discovery probe answered the minimum question, then the result was promoted into maintained `xpp-tool` rather than left as a one-off script.

The permanent command now:

1. selects exactly one proved character record and one descriptor-backed packed stream;
2. rechecks exact packed-stream, parameter-block, and triangle-index identities;
3. unpacks the MSB-first integer rows with the existing audited reader;
4. applies only the caller-selected numeric family;
5. requires finite float32 coordinates and at least one nondegenerate triangle;
6. publishes a deterministic GLB to a new path without overwriting even during a competing publication race.

The no-tool lane therefore closes as **`returned-with-capability`**. Stable tool ID: `xpp-tool.character-source-diagnostic-export.v1`.

#### What does it mean?

**Proven:** retail record **536488 / `0x82fa8`**, its exact **127-byte** stream 1, and its exact **26-vertex / 24-triangle** topology can travel reproducibly from the editable XPP into Blender. Three final endpoint-family runs produced byte-identical GLBs and reports. The output renders as two separated islands from multiple camera angles.

The separately captured runtime-decoded version of this record has the same broad two-island silhouette. That is useful source/runtime agreement, but it is not sufficient to name the islands or prove the decoder.

#### Why does this have depth while the 14-record side view looks flat?

The 14-record view is made from normalized-device coordinates after the game camera has projected the scene. Its imported spans are roughly **0.240 × 0.390 × 0.00781**, so its depth is only a tiny fraction of its width and height. A side view naturally becomes a near-line.

This new command starts from packed source values before that screenshot placement. The endpoint hypothesis yields substantial variation on all three axes, so a rotated view does not collapse into one card. That is progress toward object space, not proof that the chosen source formula is correct.

#### Why can the image not prove the formula?

The three known candidate families—endpoint interpolation, offset-plus-scale, and scale-plus-offset—are all axis-wise affine transformations of the same unpacked integers. Their scale and translation can change drastically while their broad topology remains recognizable. Appearance and an unconstrained affine fit therefore cannot distinguish them.

The next proof must recover the actual decode operation or constrain the relationship with independent runtime values strongly enough to reject the wrong families. Until then, `position_semantic_proved=false` remains mandatory.

#### What happens next?

Use the permanent command across the exact mapped record set while separately tracing the packed-to-decoded arithmetic for record 536488. The decisive gate is a fixed numeric rule that predicts the complete runtime-decoded array within an explicit error bound and survives a second record. Only then can packed stream 1 be promoted to editable position data. UV, normal/tangent, joint, weight, skeleton, material, 4× texture, PBR, complete-body, and reverse-injection gates follow independently.

### Exact evidence and tool inventory receipt

| Evidence | Exact result |
|---|---|
| Retail source | 4,548,160 bytes; SHA-256 `c8820fc932d637fb651f8f06c54bc5fa3ae77bfe06346f17fd2b97b1b54d190c` |
| Record / topology | `536488` / `0x82fa8`; 26 vertices; 24 triangles; all 24 diagnostic triangles nondegenerate |
| Packed stream 1 | 127 bytes; widths `13/13/13/0`; SHA-256 `795dd95cc2d90fe8fb824fea1de4fa944baf22a43cd128a2e07866cfc28a61a7` |
| Parameter block | SHA-256 `d2c04799b82b451432f5979fce54c069026e2a429e394f3db7d8c8e692907133` |
| Triangle indices | SHA-256 `d175b90f5f9eaf53fb68f52ba7159f3dbe1f671cfaa3cb11ecacb29b91f20e4f` |
| Deterministic GLB | three final runs; 2,144 bytes; SHA-256 `c16e5f38564e78909db8e387e869f90ac679bb68ddc78ef52b2534e5c9a069e3` |
| Deterministic JSON | three final runs; 1,792 bytes; SHA-256 `c0be37006aff1d2d73bb46d81f5a7c0a39ebe964f0072a71c07555d960c6d063` |
| Verification | 196 tests; focused Ruff and format; `compileall`; diff check |
| Permanent implementation | SHA-256 `90378a871f18387c50aefa4ac484424334c91025e5411750404550cce39de7cc` |
| Bounds | XPP 64 MiB; GLB 64 MiB; concurrency one; network none; new outputs only; operator wall clock 60 seconds |

The self-review caught and fixed a real publication race: a precheck followed by replace-on-rename could overwrite a competing output. The merged writer now uses a same-directory hard-link publication that fails if the destination appeared, and the test suite simulates that race. A real existing-output attempt exited 1, preserved the original GLB hash, and emitted no stray report.

Published normal-resolution renders:

| View | Size | SHA-256 |
|---|---:|---|
| Angle 000 | 843,081 bytes | `7eacfc0abc468c9872aabd684ac55094023df9f662b3109ed534c5d166fc9a31` |
| Angle 090 | 832,498 bytes | `0efe3455b7f803b5b8399536d7b53f1271669ef7d5076ae8e7f1fd1e45adb004` |
| Angle 210 | 816,178 bytes | `6597599bb2fa8571a1d4b24bbccd6324e6a6e3c44599944eda2faeb70788ae48` |

[Payload-free tool receipt](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-xpp-tool-220-source-diagnostic-summary.txt). The XPP, GLBs, JSON coordinate reports, packed/decoded arrays, game data, and private paths remain unpublished. These are ordinary progress renders, not the promised full-body 4K, 4×-texture, PBR, closeup, or turntable outputs.

Correction: an older entry listed this record as `0x830e8`. The proved decimal offset **536488** is `0x82fa8`; this update corrects the transcription without rewriting the historical result.

## 2026-08-22 — xpp-tool 2.19.0 binds paged draws to exact XPP source records

[Issue #60](https://github.com/deucebucket/infamous-xpp-textures/issues/60) is closed **COMPLETED** through merged [PR #61](https://github.com/deucebucket/infamous-xpp-textures/pull/61), merge [`8330ea85dd14f8f177f3667f78264cedc41ceda3`](https://github.com/deucebucket/infamous-xpp-textures/commit/8330ea85dd14f8f177f3667f78264cedc41ceda3). The feature commit is [`86bb1bde35985c52529d3b66c97aaa0c1d333b46`](https://github.com/deucebucket/infamous-xpp-textures/commit/86bb1bde35985c52529d3b66c97aaa0c1d333b46), with completed [self-review](https://github.com/deucebucket/infamous-xpp-textures/pull/61#issuecomment-5383704077).

![Front view of the 14 exact source-record diagnostic assembly](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-xpp-source-bound-14-records-front.png)

![Isometric view of the 14 exact source-record diagnostic assembly](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-xpp-source-bound-14-records-isometric.png)

![Side view showing the screenshot-space assembly collapsing edge-on](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-xpp-source-bound-14-records-side-edge-on.png)

### RR — Really Readable rundown

#### What happened?

`runtime-xpp-source-census` revalidates the exact retail XPP, all **16 / 16** character topology contracts, the complete two-page capture chain, the cumulative exclusion manifest, the texture allowlist, and every captured payload identity before comparing bytes.

For each runtime block it uses the captured range start, range count, and stride to test a bounded stream-zero slice from every XPP character record. A mapping is accepted only when exactly one source record matches. Zero matches remain unmatched; multiple matches remain ambiguous.

The accepted real result is:

| Census field | Exact result |
|---|---:|
| Runtime pages / draws | **2 / 32** |
| Unique exact draw bindings | **30 / 32** |
| Ambiguous draw bindings | **0** |
| Distinct mapped XPP records | **14 / 16** |
| Per-page result | **15 unique + 1 unmatched** on each page |
| Observed source layouts | **13 records × 10 bytes; 1 record × 8 bytes** |
| Exact full index identities | **1 record** |
| Unseen source contracts | **772 vertices / 2,808 indices** and **573 vertices / 2,124 indices** |

The initial issue probe reported 13 mapped records because it assumed a 10-byte record everywhere. The merged implementation preserves the captured stride and therefore correctly recovers the independently proved hair record's **8-byte** source layout as record fourteen. The [final issue correction](https://github.com/deucebucket/infamous-xpp-textures/issues/60#issuecomment-5383707366) preserves that history.

#### What does it mean?

**Proven:** 30 captured draws contain exact byte windows from 14 specific records in the editable XPP. The two pages often redraw those same records with different ranges or render state. This turns the prior visual/family relationship into a source-proven relationship.

The source-bound page-two assembly selects events **2–15** only. Its GLB contains 14 mesh objects; Blender references **3,673 vertices** and **3,937 triangles**. The front and isometric renders show a coherent seated character-shaped cluster. The front decoded pixels are identical to the earlier page-two render, so this checkpoint improves provenance rather than appearance.

**Independent identity remains narrow:** record 533752 was already proved to be Zeke's hair by a separate source-to-runtime chain. This new census does not assign human names such as jacket, hand, pants, book, glasses, or shoe to the other 13 records.

#### Why does the side view collapse?

The replay uses post-transform normalized-device coordinates from the GPU. Those coordinates are excellent for placing triangles back onto the screenshot, but their depth range is only about **0.00781** in the Blender import while the two visible dimensions span about **0.240** and **0.390**. Turning the camera sideways therefore produces an almost edge-on line.

That ugly view is useful proof: we have source identity plus screenshot placement, but not the original 3D positions needed for a freely rotatable, texturable model. Pulling triangles from the GPU alone cannot restore UV meaning, material ownership, bone indices, weights, bind transforms, hidden geometry, or the source package hierarchy after those inputs have been split across buffers and draw calls.

#### What will the next test prove?

Decode the original-space position and attribute layout for the 14 mapped records, then reconcile each with its captured draw without using screenshot-space depth as object depth. In parallel, classify alternate runtime layouts for the two unseen source records and capture a pose where lower legs and feet are actually visible. Only then can a Blender assembly advance toward UV/material, skeleton/weights, full-body, 4× texture, PBR, and reverse-import gates.

### Determinism, release, and artifact boundary

| Evidence | Exact receipt |
|---|---|
| Retail source XPP | 4,548,160 bytes; SHA-256 `c8820fc932d637fb651f8f06c54bc5fa3ae77bfe06346f17fd2b97b1b54d190c` |
| Source-census report | 32,411 bytes; SHA-256 `bb7f8735af1b3ad7a71b6feddd8cb2365b9789aeb9bd62b26f9742a01b580587`; three source runs plus installed-wheel run byte-identical |
| Local diagnostic GLB | 108,928 bytes; SHA-256 `e665760d65c4da4150e1781594a4f8053fd118601db55b8175a7e8ba97cde6c0` |
| Local assembly report | 11,261 bytes; SHA-256 `e9c170a40b75a422eb8db4df91b5a6dff673a9ec62dd3464b0370c84fad77972` |
| Verification | **190 tests**; focused Ruff and format; `compileall`; diff check |
| Wheel | 140,011 bytes; SHA-256 `a599046fa7e6fe90e36236f8b5cf4791be0caaa23d505be2adc4de1f9f3ccb73`; installed version 2.19.0 reproduced the report |

The repository-wide Ruff run still reports four pre-existing unused-variable/import findings in untouched legacy files; the changed files pass focused Ruff. The unsupported `xpp-tool --version` smoke returned parser status 2, after which direct package-version import proved 2.19.0 and the installed command completed the real census successfully. This is a CLI-surface setup note, not negative source-correlation evidence.

The three source PNGs contained the local Blender working path in metadata. Metadata was stripped while decoded RGBA pixels remained byte-identical:

| View | Local source receipt | Published receipt |
|---|---|---|
| Front | 1,009,106 bytes; SHA-256 `713b894e9ea3b91499ef85e18cde8600b801844a783a85aef07d7c09b16f8fea` | 819,645 bytes; SHA-256 `f28c99f15e8ce24f227d856989725f62f0495dca32b07b2c84108f237aef3c3e` |
| Isometric | 973,047 bytes; SHA-256 `f7d0756b5b6e96e703f68080809a380f4cf851312be1d5c31b6e6c96a23bb2c8` | 774,743 bytes; SHA-256 `4789184b5ff70e766ef2dd47342309b331a0744298d5ea2f66e56543701a4268` |
| Side / edge-on | 850,038 bytes; SHA-256 `d86474ff2e99d4693612511ad652e38ac8bf04d8bbf3355a5f4f664d50944fa9` | 636,954 bytes; SHA-256 `d5f1b4bf229b29519c69f16aa26f417f1d01213cadd1dc84ec0e50dc2805070b` |

Only the three sanitized renders are published. The XPP, runtime payloads, reports, GLB, Blend files, textures, game data, and private paths remain local. No emulator run, RPCS3 source change, guest-memory mutation, FPS result, PBR render, 4× texture result, or full-character claim occurred in this offline gate.

## 2026-08-22 — xpp-tool 2.18.0 proves page two is mostly repeated draw families

[Issue #58](https://github.com/deucebucket/infamous-xpp-textures/issues/58) is closed **COMPLETED** through merged [PR #59](https://github.com/deucebucket/infamous-xpp-textures/pull/59), merge [`9dae1d76aa3319530ce6e8025d069abb061afaa1`](https://github.com/deucebucket/infamous-xpp-textures/commit/9dae1d76aa3319530ce6e8025d069abb061afaa1). The feature commit is [`97c815047a414bf4704bad0060ef676397a49511`](https://github.com/deucebucket/infamous-xpp-textures/commit/97c815047a414bf4704bad0060ef676397a49511); review hardening [`044be4a9e1a453f685383be5e463efaf56ef6c42`](https://github.com/deucebucket/infamous-xpp-textures/commit/044be4a9e1a453f685383be5e463efaf56ef6c42) makes the weak tier explicitly mean target texture plus **vertex program**, not fragment-program or material-semantic proof.

![Page-two screenshot-space replay](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-page2-screen-space-seated-cluster.png)

![Checked page-one plus page-two overlay](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-pages1-2-screen-space-overlay.png)

### RR — Really Readable rundown

#### What happened?

`runtime-page-family-census` revalidated both complete bundles, the exact cumulative exclusion, the texture allowlist, completion-marker identities, and zero capture-key overlap. It compared all **256 page-one/page-two draw pairs** without publishing raw payloads.

The result contains **9 strong one-to-one family candidates**:

- **1 exact-geometry pair:** index bytes and all ordered vertex-stream bytes repeat.
- **3 exact-vertex-stream pairs:** all ordered vertex streams repeat while the index selection changes.
- **5 stable-layout partial-stream pairs:** ordered layout and target-texture/vertex-program identity repeat, with at least one exact stream and at least one changed stream.

Page two therefore classifies as **9 strong persistent-family candidates**, **6 weak target-texture/vertex-program-only states**, and **1 novel observed target-texture/vertex-program signature**. Across the full pair matrix there are **22 weak relations** and **225 unrelated pairs**.

#### What does it mean?

**Proven:** a changed capture key is not automatically new geometry. At least nine page-two draws have conservative, one-to-one structural relationships to page one. Six more retain only weak target-texture/vertex-program compatibility.

**Inference:** **15 / 16** page-two draws being strong or weak prior relatives explains why the second render looks like another seated-Zeke state and why the overlay adds ghosted coverage instead of clean feet.

**Still unknown:** a strong family is not a proved source component or Zeke owner. The lone novel signature is not proved new body geometry. UVs, retail materials, world space, bones, weights, inverse binds, full-body completeness, PBR, 4× textures, and reverse import remain open.

#### Why is the GPU route so repetitive?

The capture key distinguishes exact index bytes, target texture bindings, and fragment-program state. Animation, clipping, a different triangle subset, or another render pass can therefore produce a new key for surfaces already represented in the first page. The GPU is faithfully showing per-frame work; it is not preserving the source asset as one convenient Zeke object.

#### What will the next test prove?

Do not capture page three from the same seated view. Use a camera, animation, or LOD where the lower legs and feet are actually rendered. In parallel, correlate the nine strong runtime families back to XPP topology so a runtime family can become an editable component only after source ownership is independently proved.

### Exact receipts

| Evidence | Exact result |
|---|---|
| Real chain | 2 pages; 32 draws; 256 comparisons |
| Strong families | 9; every family has one event per page; zero within-page ambiguity |
| Strong tiers | 1 exact geometry; 3 exact vertex stream; 5 stable-layout partial stream |
| Page-two classification | 9 strong; 6 weak-only; 1 novel observed signature |
| Deterministic report | 19,075 bytes; SHA-256 `dd3b462b0e7ebec7e08a87bcfe40e6b29ddf5d6f51accfc05656929168bd14f7`; two source runs plus installed-wheel run byte-identical |
| Verification | 183 tests; 6 focused; focused Ruff and format checks; `compileall`; diff check |
| Wheel | 135,695 bytes; SHA-256 `919383f297c42f0049d8fdc74f4983441aa1208988e0f0bfe3160ed8633ea4e8`; version 2.18.0 |

The repository-wide Ruff pass still reports four pre-existing unused-variable/import findings in untouched legacy files; the changed Python files pass focused Ruff. A direct `python -m build` route was shadowed by an ignored local `build/` directory, so the accepted wheel used pip's isolated PEP 517 builder. These are setup/baseline records, not negative model evidence.

No emulator run, RPCS3 source change, new render, game payload, capture bundle, generated report, or private path is published for this offline gate.

## 2026-08-22 — xpp-tool 2.17.0 validates page two and a 32-draw overlay

[Issue #56](https://github.com/deucebucket/infamous-xpp-textures/issues/56) is closed **COMPLETED** through merged [PR #57](https://github.com/deucebucket/infamous-xpp-textures/pull/57), merge [`56f872d5445e114df7087657c8d66efc9321cdb5`](https://github.com/deucebucket/infamous-xpp-textures/commit/56f872d5445e114df7087657c8d66efc9321cdb5). Verification passed **177 tests**, `compileall`, focused Ruff, diff-check, and a clean wheel build.

![Foreground rooftop proof with seated Zeke visible](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-page2-foreground-zeke.png)

![Page-two screenshot-space replay](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-page2-screen-space-seated-cluster.png)

![Checked page-one plus page-two overlay](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-pages1-2-screen-space-overlay.png)

### RR — Really Readable rundown

#### What happened?

The private foreground observer consumed the exact 16-key page-one exclusion manifest and wrote a complete v4 bundle. It observed one excluded key, captured the next 16 unique keys, reached its bounded 16-draw limit, and wrote 111 payload files / 494,974 bytes without changing guest memory.

Page two validates as **6,288 selected vertices / 4,273 triangles**. The exact two-page chain validates as **32 non-overlapping keys, 12,600 selected vertices, and 8,534 triangles**. Fragment-sampler, vertex-transform, screen-position replay, cumulative exclusion, and page merge outputs were each reproduced byte-for-byte.

#### What does it mean?

**Proven:** the paging contract works on real foreground gameplay, the second bundle excludes page one exactly, and both pages align to the same screenshot region. Page two visibly reconstructs the seated character cluster at a slightly different animation state.

**Visual inference:** the cluster agrees strongly with seated Zeke in the exact foreground frame. The two-page overlay fills more of the head/body outline. It does not produce a single coherent pose because page one and page two were captured at different instants.

#### Why is a full editable character still hard?

The GPU sees a stream of draws, not a source asset named “Zeke.” His skin, jacket, straps, hands, pants, props, depth/shadow passes, and animation states can be separate submissions. By capture time, source containers, material ownership, skeleton hierarchy, skin weights, UV meaning, and bind transforms are no longer packaged as one convenient object. Paging by exact runtime key can therefore collect another pose of already-seen surfaces before it finds an occluded shoe.

This is why the full model requires both directions of evidence:

1. runtime draws prove what was actually rendered and where;
2. XPP/source records prove editable topology, UVs, materials, joints, weights, and how to rebuild the game data.

#### What will the next test prove?

Correlate page-one and page-two events by persistent source topology and material identity, then target a camera/scene/LOD where the missing lower body is actually visible. Do not spend page three on the same seated view unless it can discriminate a new component. Feet, complete body ownership, UVs, retail materials, bones, weights, inverse binds, PBR, 4× texture binding, and reverse import remain open.

### Exact receipts

| Evidence | Exact result |
|---|---|
| Page-one exclusion manifest | 16 keys; 1,052 bytes; SHA-256 `9fc830b3b514d18cfc81fa56eafef5f0953be9a98cd5f38087408d6545f30a39` |
| v4 completion | 16 captured draws; 1 observed exclusion; 111 payload files; 494,974 payload bytes; limit reached |
| Page-two GLB | 115,584 bytes; SHA-256 `17f9bb11f1ef358c396213ef1c5f9ece8219f1b53badc3b7c39df07110ae5ad4` |
| Cumulative 32-key manifest | SHA-256 `a08b105b33ded9859d6532f3821f74258c030d5fa178a4b47fe116174418f650` |
| Two-page GLB | 234,220 bytes; SHA-256 `01d2b6b254c99051ccb729164eff99e875aaeff0becaac86f62730389c67b914` |
| Foreground screenshot | 1,280×720; published SHA-256 `3193b0fd536a45a8e7bff7a022fdf0da14bae04683b313c4897313582e5bd59a` |
| Page-two render | 1,280×720; published SHA-256 `f28c99f15e8ce24f227d856989725f62f0495dca32b07b2c84108f237aef3c3e` |
| Two-page overlay render | 1,280×720; published SHA-256 `9ba668bde983b9286ab4dbf11024427384577c59751a533be0ef96c4ddcba4a2` |
| Runtime snapshot | 317 seconds; 476% process CPU; 1,755,924 KiB RSS; 100% GPU busy; active stereo 48 kHz RPCS3 audio |

The performance snapshot is descriptive and capture-heavy; it is not a retail-performance benchmark. No FPS sample was collected for this gate. No capture payload, GLB, game data, or private path is published.

## 2026-08-22 — xpp-tool 2.16.0 screenshot-space replay aligns all 16 v3 draws

[Issue #54](https://github.com/deucebucket/infamous-xpp-textures/issues/54) is closed **COMPLETED** through merged [PR #55](https://github.com/deucebucket/infamous-xpp-textures/pull/55), merge [`ec0cc42f85435ac85955c66ae455dd034061898f`](https://github.com/deucebucket/infamous-xpp-textures/commit/ec0cc42f85435ac85955c66ae455dd034061898f). The feature source is [`8d781576a9ae1c79e876390f6713e86caeba9217`](https://github.com/deucebucket/infamous-xpp-textures/commit/8d781576a9ae1c79e876390f6713e86caeba9217).

![Release-colored screenshot-space replay of all 16 v3 draws](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-v3-release-screen-space-seated-cluster.png)

### RR — Really Readable rundown

#### What happened?

The merged 2.16 replay consumed **16 exact v3 draws**. Its report contains **6,312 captured positions / 4,261 triangles**; Blender references **3,926 vertices**. All 16 draws statically reference a target sampler.

The replay places vertices in **screen/NDC space**. NDC means normalized device coordinates: the GPU's standardized coordinates immediately before pixels are mapped onto the screenshot. The exact replay aligns with the captured screenshot; it does not reconstruct the game's 3D world coordinates.

The release geometry outputs were byte-identical at **115,628 bytes**, SHA-256 `a55e78cca0d52238b5e1aadc19c56ca2be3fc844763adb70981c1ee57a9179be`. The two release reports were also byte-identical at **12,412 bytes**, SHA-256 `cd28c3b971cbb8d0bce7395ae40182c1044b8bcf9efbb42db1a4c1a4e26fd8c2`. Neither artifact is published.

#### What does it mean?

**Proven:** all 16 captured draws can be replayed into the exact screenshot-aligned arrangement. The release diagnostic assigns one color to each event, making the layered result easier to follow. It forms a coherent seated character-shaped cluster: head and face placeholder geometry, layered jacket and shirt pieces, arms and hands, pants and legs, and a held book or newspaper.

That is the strongest assembled visual checkpoint in this lane. It goes beyond the earlier isolated glasses and book because many more captured parts now occupy a coherent on-screen arrangement.

#### Why is it still not a complete Zeke model?

The character-shaped reading is a strong **visual inference**, not an ownership proof. The capture may omit occluded, culled, or other-pass geometry and attributes. Screenshot-space alignment also cannot supply world-space transforms, UVs, proven materials, normals, tangents, skeleton, skin weights, inverse transforms, or reverse import and repack.

This is therefore **not** a complete body, complete character, world-space model, textured model, PBR render, rigged or skinned model, or mod-ready asset.

The corrected neutral pass and first-pass view below are retained as earlier progress checkpoints:

![Neutral corrected screenshot-space replay of all 16 v3 draws](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-v3-final-screen-space-seated-cluster.png)

![First-pass screenshot-space replay of all 16 v3 draws](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-v3-first-pass-screen-space-cluster.png)

The omitted edge-on view was an axis-view setup mistake. It is not negative evidence about the replay or geometry.

#### What will the next test prove?

Correlate this screen-aligned cluster with independently owned geometry and the pieces or attributes missing from the captured pass. That gate must separate “looks like the visible seated character” from “proved editable Zeke model.”

### Published image receipts

The source PNGs contained a local working-file path in ancillary metadata. Metadata was removed without changing any decoded RGBA pixel. Only the sanitized images are published.

| Image | Source receipt | Published receipt |
|---|---|---|
| Release-colored screen-facing replay | **990,263 bytes**, SHA-256 `dd11ce88470bad4cf20cfe99b872b9c0bb6bce3178c60e89c710f8c3110d154d` | **794,783 bytes**, SHA-256 `8497ef6467212bfaf21e59ac7c3060bc89d996c880ef65791cca73663bd3836b` |
| Neutral corrected screen-facing replay | **997,408 bytes**, SHA-256 `7aab98d9ca50c912edea8c29ed44771885477a261d6d6dacafcdf70f3b1e23d7` | **802,301 bytes**, SHA-256 `886e78366e95c625788859ba40fba0ba2b97d925f5fe0adef5858bc95c3ddd0d` |
| First-pass screen-facing replay | **978,603 bytes**, SHA-256 `95bc91d63f8cf82b3e1f17747efd9b279179df5d108da2dfdc7a00f5b7f1ff69` | **779,798 bytes**, SHA-256 `84b10b2823accbe66f8ba16127422d93af9d8e42800edcf46b280f01d77afb42` |

No GLB, JSON report, captured payload, fragment program, texture, private path, or game data is published.

## 2026-08-22 — xpp-tool 2.15.0 validates fragment-referenced sampler bundles

[Issue #52](https://github.com/deucebucket/infamous-xpp-textures/issues/52) is closed **COMPLETED** through merged [PR #53](https://github.com/deucebucket/infamous-xpp-textures/pull/53), merge [`1cdb8aa806af07f6798c7e35d904a76b1abc0ebc`](https://github.com/deucebucket/infamous-xpp-textures/commit/1cdb8aa806af07f6798c7e35d904a76b1abc0ebc). The feature source is [`b99f3eee4e972f1e86a7198f8b01bd1f827bb617`](https://github.com/deucebucket/infamous-xpp-textures/commit/b99f3eee4e972f1e86a7198f8b01bd1f827bb617), with a completed [self-review](https://github.com/deucebucket/infamous-xpp-textures/pull/53#issuecomment-5383156267).

### RR — Really Readable rundown

#### What happened?

The new `runtime-fragment-sampler-census` command independently decodes each captured fragment program. A **sampler** is the program input used to read a texture. The decoder handles the fragment texture opcodes and sampler numbers, constant slots, branch words, and the exact program end. It then reconciles three facts:

1. which samplers the captured program statically references;
2. which slots held target texture identities;
3. which mask the runtime capture recorded.

The v1 and v2 bundle contracts remain compatible. V3 bundles are also accepted by the existing transform-census and position-replay tools, so adding fragment proof does not break the earlier analysis chain.

#### What does it mean?

**Proven:** the offline tool can distinguish “target texture was enabled in a slot” from “the captured fragment program contains a static reference to that sampler.” Only the intersection qualifies for the sampler census.

In plain language, an object no longer enters the next assembly step merely because a relevant texture happened to be plugged in. The shader must at least contain an instruction that refers to that texture input.

#### Why does this matter after the glasses-and-book correction?

The tight affine replay recovered glasses, while the broad event 2 geometry is the book being read. Both are props, not Zeke body geometry. The v3 gate still filters the **enabled-but-unused** texture-binding class before assembly, but it is not an object classifier: a book draw that genuinely references its sampler may correctly survive.

**Unknown at this merged-tool checkpoint:** which prop draws used their statically referenced sampler on the executed runtime path. The later merged 2.16 analysis above covers a v3 capture, but static reference still does not prove that a branch executed, that sampled texels contributed to visible pixels, or that the capture identifies source ownership, UVs, or materials.

#### What will the next test prove?

Capture the same scene under v3 and run the sampler census. The result must show which glasses-and-book draws retain a target slot that the active fragment program statically references. A later runtime-execution or pixel-contribution gate is still required wherever static reference cannot distinguish actual sampling.

### Exact verification and publication boundary

- Verification: **152 tests passed**, plus `compileall`
- Wheel: **118,830 bytes**, SHA-256 `b6e38174f612a464d424c308f7ce11249e80ef69b07b679c9ffe651669a84881`
- Compatibility: exact v1/v2 behavior retained; v3 transform census and position replay supported

No fragment payload, capture bundle, program, texture, GLB, JSON report, model data, game data, or private path is published. At the 2.15 merge this was a tooling-only gate; the later merged 2.16 runtime analysis is recorded separately above. Neither checkpoint is a material, ownership, full-character, injection, or performance claim.

## 2026-08-22 — xpp-tool 2.14.0 replays affine positions into the first coherent assembly

[Issue #50](https://github.com/deucebucket/infamous-xpp-textures/issues/50) is closed **COMPLETED** through merged [PR #51](https://github.com/deucebucket/infamous-xpp-textures/pull/51), merge [`09727fd02e4007b473a722e58381325b3fc2371b`](https://github.com/deucebucket/infamous-xpp-textures/commit/09727fd02e4007b473a722e58381325b3fc2371b). The feature source is [`dee592734bed760fa8fd57d12208e4f23c912ef0`](https://github.com/deucebucket/infamous-xpp-textures/commit/dee592734bed760fa8fd57d12208e4f23c912ef0), with a completed [self-review](https://github.com/deucebucket/infamous-xpp-textures/pull/51#issuecomment-5383087365).

### RR — Really Readable rundown

#### What happened?

The new **position replay** follows the captured vertex program far enough to express output 0 as a finite affine function of attribute 0. “Affine” means a matrix-and-offset transform: it can rotate, scale, and place geometry without accepting arbitrary shader behavior.

The replay deliberately fails closed. It rejects branches, indexed constants, nontrivial conditional writes, saturation, indexed inputs, nonlinear multiplication, singular projection matrices, and incomplete capture bundles. It therefore does not pretend to understand programs outside the proved subset.

The projection made from event 4 constants **263–266** validated. Events **4–16** decomposed with exact residual **0**. Multiplying the selected projection by its computed inverse produced an identity residual of `2.2204682838651785e-15`, within floating-point precision.

#### What does it mean?

**Proven:** the bounded replay can use captured instructions and constants to place separate draw payloads into one common diagnostic view. The tight event **1 + 3** assembly contains **254 captured vertices / 155 triangles**; Blender references **173 vertices**.

![Tight assembly, isometric view](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-position-replay-tight-iso.png)

![Tight assembly, front view](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-position-replay-tight-front.png)

![Tight assembly, side view](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-position-replay-tight-side.png)

![Tight assembly, top view](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-position-replay-tight-top.png)

**Corrected visual identification:** the two rounded lens surfaces, surrounding frame, and arms are glasses. This is the first coherent multi-draw prop assembly evidence in the model lane.

**Unknown:** exact source-package ownership, retail material, UV mapping, and injection. The glasses do not establish Zeke's body, clothes, skin, rig, skeleton, or weights.

The character-model goal remains an **editable and texturable Zeke**: complete body, clothes, and hair; UVs, normals, and tangents; material slots; skeleton and weights; inverse transforms; GLB/Blender editing; and a validated reverse import and repack path. Prop recovery is useful pipeline evidence but does not close those character gates.

#### Why does the broad result matter?

The event **1 + 2 + 3** assembly contains **336 vertices / 203 triangles**. Event 2 is the flat book being read beside the glasses:

![Broad events 1–3 assembly showing glasses beside the book being read](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-position-replay-broad-progress.png)

That broader result is still important: exact texture binding and a valid position replay are not enough to decide whether a draw belongs to the target character or to a nearby prop. The book is valid recovered geometry, but it is a false inclusion only when the intended assembly target is Zeke's character model.

#### What will the next test prove?

Perform exact fragment-program and sampler analysis. The next gate must prove which bound texture a draw actually samples, then use that result to reject unrelated draws and attach only proved materials. Until then, the glasses interpretation remains visual inference and the assembly remains diagnostic.

### Determinism, release, and publication receipts

| Artifact | Exact result |
|---|---|
| Tight event 1 + 3 GLB | **6,236 bytes**, SHA-256 `09499a10dcdb6d23e18beb7527bb3c785a704a1055579e9803b771bfdc7c745f` |
| Tight event 1 + 3 JSON | **3,180 bytes**, SHA-256 `f313a24bd1e1e93f375877f2bfa3c6dd502d91f1ae856efb25c0dd7fe4f594e0` |
| Broad event 1 + 2 + 3 GLB | SHA-256 `ffaa47136f4cab2c498cdf34f20649d817a8a9ec98ce7cae5fb3e64eb8b01de6` |
| Broad event 1 + 2 + 3 JSON | SHA-256 `51ed7b3a240cb659fa21f1c4b56230f4b81db1f8433b37a947a07abd23c5e605` |
| Verification | **138 tests passed** |
| Release wheel | **115,704 bytes**, SHA-256 `45917213f3e2d45f746b2249d008720c8332ab4317752e1ecdb6af47f74da6f6` |

The tight output was deterministic across three runs; the broad output was deterministic across two. The GLBs and JSON reports remain local and unpublished.

Local source-render receipts before metadata sanitization:

| Render | Size | SHA-256 |
|---|---:|---|
| Broad events 1–3 | **907,272 bytes** | `60d3cb4760c6e98db1b96f1e6f7aee5fd77cfb8996459b3aa85d1bd57ad1a01f` |
| Tight isometric | **927,794 bytes** | `6c3d4a2ea4ec2f9c5564dfaca9e60d1e39f1ff02d7796c1e2d246ff312095f30` |
| Tight front | **934,567 bytes** | `7d8a39b9cfa2aad56207e6f31a8d792889e9cee9ffda6fef12a493a64b14f82d` |
| Tight side | **902,359 bytes** | `3c99c744aaab9cb239c38f1e68bf3972d11e1c8edb2d51729cbca2e897bb90` |
| Tight top | **896,523 bytes** | `33fad225288fe67de1e70c9a296b684678284928f5b16ad68289afb89e414ec4` |

The source PNGs contained Blender's local working-file path in ancillary metadata, so those exact byte streams were **not** published. Metadata was stripped while preserving decoded RGBA pixels byte-for-byte. Published receipts are:

| Published render | Size | SHA-256 |
|---|---:|---|
| Broad events 1–3 | **698,336 bytes** | `9ee5ab3171487ceb88f808f19c90c4f98b3db7202478a4721320cb01c7262ba9` |
| Tight isometric | **731,493 bytes** | `96aa0b0bbf8070ed5ca668d4851dc33c419aa8016ffcd662aa266539863e4427` |
| Tight front | **737,189 bytes** | `f2123b86f6e50e7d4cbc33df2023929794a14f9278ff578db59db6cc99cf39f7` |
| Tight side | **725,144 bytes** | `8b920a9841236b2b25554a633b647f3411121624c3c9ca292d55dfb35b8b22e0` |
| Tight top | **697,123 bytes** | `28aaedfc31f2e7fb78dedebab12db943fce5e19d97ba4d804c50ac81c937a3b1` |

No raw GLB, JSON report, vertex program, constant bank, captured payload, texture, game data, or private path is published. These normal-resolution images are immediate progress evidence, not the future full-Zeke 4K render.

## 2026-08-22 — xpp-tool 2.13.0 analyzes the real 16-event program census

[Issue #48](https://github.com/deucebucket/infamous-xpp-textures/issues/48) is closed **COMPLETED** through merged [PR #49](https://github.com/deucebucket/infamous-xpp-textures/pull/49), merge [`e979da188e9bcd68979c7431c416f799e90273e3`](https://github.com/deucebucket/infamous-xpp-textures/commit/e979da188e9bcd68979c7431c416f799e90273e3). The reviewed source head is [`77b83f3`](https://github.com/deucebucket/infamous-xpp-textures/commit/77b83f3d4d95526eddfb60bf206568b55d7b9dbd); the [self-review](https://github.com/deucebucket/infamous-xpp-textures/pull/49#issuecomment-5383030549) caught and fixed the usable-constant boundary before merge.

### RR — Really Readable rundown

#### What happened?

The new offline census walks the captured RSX vertex instructions for each of the **16 real events** and records only reachable input use. A vertex **attribute** is one numbered input stream presented to a draw. A **constant** is a numbered four-value row supplied alongside the program. Indexed constant addressing would select a row dynamically; no event used it here.

| Census result | Exact finding |
|---|---|
| Events using indexed constants | **0 / 16** |
| Attribute 0 | Explicitly read by **every** program |
| Event 1 attributes | **0, 2, 9** |
| Event 3 attributes | **0, 2, 3, 9, 10** |
| Other grouped reads | Attributes **8, 9, and 10** also occur |
| Attribute 1 weight reads | **0** |
| Observed `TXL` operations | **0** |

`TXL` is a texture-lookup instruction. Its absence means this bounded vertex-program census did not observe that lookup form; it does not prove textures are unused elsewhere in the graphics pipeline.

Two complete analysis passes produced byte-identical reports for all 16 events, SHA-256 `ce16bce9ef11967e0534272476279fe456574a37bd8445342f73a38a42609c85`.

#### What does it mean?

**Proven:** the tool identifies the explicit attribute reads and directly referenced constant rows in the captured programs. It does not need to guess from the rendered shapes.

For the program shared by events **4–10**, referenced constants **256–262** and **463–467** vary across draws, while **263–266** and **462** remain stable. For the program shared by events **12–16**, **256–262** vary while **263–266** and **465–467** remain stable.

**Inference:** that mix is compatible with fixed per-draw placement. The lack of an observed attribute-1 weight read is also compatible with geometry that was pre-posed or CPU-skinned before the GPU consumed it. Neither interpretation is proved by the census alone.

#### Why is this not a skeleton or assembled model?

Program input use is not semantic identity. A changing constant may represent placement, camera, lighting, or another state. Likewise, “attribute 0 is read” does not by itself prove that it is the final character position. Bone palettes, skinning, joint ownership, draw ownership, component assembly, and a recognizable full-character render all remain **false / unproved**.

#### What will the next test prove?

Run a bounded arithmetic replay for the relevant vertex instructions using the captured attribute values and fixed constant rows. The gate succeeds only if the replay reproduces an exact, repeatable position relationship. Until then, fixed placement and pre-posed or CPU-skinned geometry remain hypotheses.

### Release and publication boundary

- Tests: **133 passed**
- Wheel: **108,858 bytes**, SHA-256 `367350efbdcbcfb0fcc25e332ad59ea20b19b81ccfd36b76684aa87a38203e56`
- Deterministic report receipt: two byte-identical 16-event reports, SHA-256 `ce16bce9ef11967e0534272476279fe456574a37bd8445342f73a38a42609c85`

No raw vertex program, constant bank, report, GLB, captured payload, texture asset, game data, or private path is published for this checkpoint. It is an offline tooling result, not an injection, assembly, render, or performance claim.

## 2026-08-22 — xpp-tool 2.12.0 validates vertex-program and transform-constant inputs

[Issue #46](https://github.com/deucebucket/infamous-xpp-textures/issues/46) is closed **COMPLETED** through merged [PR #47](https://github.com/deucebucket/infamous-xpp-textures/pull/47), merge [`8fd5e36f7bd42c9cbbd8ba2835500b4b7ebdee1a`](https://github.com/deucebucket/infamous-xpp-textures/commit/8fd5e36f7bd42c9cbbd8ba2835500b4b7ebdee1a). The release is `xpp-tool` **2.12.0**.

### RR — Really Readable rundown

#### What happened?

The runtime-topology validator now accepts a v2 bundle containing two fixed inputs for every draw:

| New per-draw input | Exact size |
|---|---:|
| Vertex program plus entry data | **8,708 bytes** |
| Transform-constant bank | **8,192 bytes** |

The existing v1 bundle remains valid. The new inputs pass the same immutable-file, exact-name, exact-size, exact-hash, descriptor, index, and payload-bound checks as the earlier geometry-only contract.

Verification passed **32 focused tests / 127 full tests**. The wheel is **103,793 bytes**, SHA-256 `75575c2a26ffaef9a62665238f487a4ebb659aa4986a46b922c94dcc534fb0ca`.

#### What does it mean?

**Proven:** the tool can carry a draw's exact vertex instructions and constant bank into deterministic offline analysis without weakening the v1 path. The corresponding runtime gate captured 16 v2 draws; one event validated twice to byte-identical **6,616-byte** GLBs, SHA-256 `5608e52ee82b3cb8dcec5f494ec1db4fb54618348452c9d7b124387ecdd1b827`, and byte-identical JSON reports, SHA-256 `e17a215f3a5094bb2ee2fe5daf175ec9b4d2d2ac9a1d8986e4f022c1d9d3729f`.

**Inference:** repeated vertex-program families paired with different constant banks are the relationship needed to explain why the earlier source-center translation did not assemble the draws. The captured constants may include placement, skinning, camera, lighting, or other state; their meanings are not yet decoded.

**Unknown:** bone matrices, joint ownership, shader sampling, XPP ownership, rigging, and full-character assembly. A valid program and constant bank do not prove that a draw belongs to Zeke.

#### Why does this matter?

The prior bundle preserved geometry but not the GPU inputs that transform it. That left the assembly experiment trying one crude translation. Version 2 preserves the actual program family and constant state so the next analysis can compare draws that share code but differ in state.

#### What will the next test prove?

Analyze shared program families against their changing constant banks and resulting positions. A successful gate must identify a reproducible placement or skinning relationship; otherwise the values remain captured state rather than proved bone transforms.

No runtime payload, GLB, JSON report, transform bank, vertex program, game texture, private path, or full log is published. This is a tooling and evidence-contract milestone, not a model, HD proof, injection result, or performance improvement.

## 2026-08-22 — Gameplay-timed full-identity census publishes 16 unowned candidates

Run 5 calibrated timing only: it reused the accepted census and 501-hash allowlist with `min_age_ms=250000` and a five-frame window. No emulator source changed.

![Foreground proof for the gameplay-timed capture](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-gameplay-capture-foreground.png)

### RR — Really Readable rundown

#### What happened?

The durable completion reached the **16-draw capture cap**:

| Contract field | Result |
|---|---:|
| Target hashes | **501** |
| Minimum age / frames | **250,000 ms / 5** |
| Captured draws / cap reached | **16 / yes** |
| Payload files / bytes | **48 / 40,512** |
| Observed / target uploads | **31,032 / 28** |
| Bound addresses | **28** |
| Shader reference proved | **no** |
| Guest memory | **untouched** |

All sixteen events validated twice with byte-identical outputs. Every export used an explicit attribute-0 **float32×3** position hypothesis. Candidate sizes ranged from **4 to 476 vertices** and **2 to 272 triangles**.

#### What does it mean?

**Proven:** later gameplay timing exposes substantially more texture-bound geometry than the earlier one-draw window. The capture cap, payload bounds, guest-memory boundary, and deterministic validation all held.

**Unknown:** which objects own the draws. There is no proved UV, sampled-material assignment, rig, skeleton, XPP owner, or Zeke owner. The contact sheet shows many bounded pieces, but not one recognizable complete Zeke.

![All 16 gameplay candidates in one contact sheet](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-gameplay-candidates-contact-sheet.png)

Events 3–16 mostly bind exact BCUS `male_base_Zeke` texture descriptors **18, 19, and 1**: descriptor 19 is the Zeke color atlas, descriptor 18 is the grayscale/spec atlas, and descriptor 1 is the strap/belt mask. This proves **Zeke-material binding**, not shader sampling or object ownership.

Reinserting those events with each recorded `source_bounds_center` into raw source space did **not** assemble Zeke. The combined bounds were approximately **17,835×7,807×2,666**, and outliers dominated the frame:

![Failed source-center assembly for events 3–16](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-gameplay-events-03-16-failed-assembly.png)

#### Why are all sixteen still candidates?

The selector proves an enabled texture identity was bound at each capture. It does not prove the shader sampled that texture, and it does not make the draw a character asset. `shader_reference_proven=0` for the completion. Shape alone is also insufficient: panels, strips, and small closed forms may belong to environment, effects, props, or other passes.

#### What will the next test prove?

Correlate each candidate with sampled-texture evidence and the per-draw shader and bone transforms needed to place it. The failed combined render proves simple source-center translation is insufficient. Promote only candidates whose ownership and transforms survive those tests; do not assemble all sixteen by appearance.

### All sixteen immediate progress renders

Each image is a quick normal-resolution view. These are **unowned candidates**, not 4K output, a full body, or a full Zeke model.

![Event 01 candidate](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-gameplay-candidate-event-01.png)

![Event 02 candidate](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-gameplay-candidate-event-02.png)

![Event 03 candidate](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-gameplay-candidate-event-03.png)

![Event 04 candidate](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-gameplay-candidate-event-04.png)

![Event 05 candidate](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-gameplay-candidate-event-05.png)

![Event 06 candidate](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-gameplay-candidate-event-06.png)

![Event 07 candidate](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-gameplay-candidate-event-07.png)

![Event 08 candidate](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-gameplay-candidate-event-08.png)

![Event 09 candidate](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-gameplay-candidate-event-09.png)

![Event 10 candidate](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-gameplay-candidate-event-10.png)

![Event 11 candidate](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-gameplay-candidate-event-11.png)

![Event 12 candidate](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-gameplay-candidate-event-12.png)

![Event 13 candidate](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-gameplay-candidate-event-13.png)

![Event 14 candidate](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-gameplay-candidate-event-14.png)

![Event 15 candidate](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-gameplay-candidate-event-15.png)

![Event 16 candidate](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-gameplay-candidate-event-16.png)

### Published image receipts

| Image | Size | SHA-256 |
|---|---:|---|
| Foreground | **1,514,317** | `d447ded2eb1f8e6c7cc749b782b7049617cd8d16936449a3ce6e036855d0937a` |
| Contact sheet | **199,869** | `b729f6cffdbf4b15ade93dc7b26e2f3798537fc4b2eaf28b338590918be4bfe1` |
| Failed events 3–16 assembly | **817,488** | `dbe3c747c6eae2b4dfbd26892f68218c5e414d8ecf91d01d008d83bea944e6da` |
| Event 01 | **888,972** | `f8226875caa8c6dee53b36eafd4e6b559b3c93d4689149cdd9dcfa97188ae572` |
| Event 02 | **883,887** | `301b6ae02467863ac926bf5d49a2b7b51e433d57943eed1d8cdcd41aa7b651c0` |
| Event 03 | **896,201** | `2d67a391e49d5fd4b04678e3a0adac2252dbf386b0490756c9dbccd4916711a2` |
| Event 04 | **822,355** | `2f2dd368749bbbc8e5cff72436a7851b6c826d10e87e15334b47d98243f5ef28` |
| Event 05 | **874,610** | `29c59e4e7520d91f2cb61bff8e131f8418252aad0e556454e1a582eade1f588e` |
| Event 06 | **819,271** | `65a989e7d7b7ccfe2b89d2e0860faf57ee093af5e9fb499a297469a7b8e4b69a` |
| Event 07 | **877,736** | `1a702ad54ad639d452c2a73fd4027d1feedf118c795b2743533d1826c42d66c3` |
| Event 08 | **874,410** | `1f9b739214c9355b75d124c6b4bed1124ba249fac21052febbf0ce3f6f620be1` |
| Event 09 | **838,819** | `b46efedff97f657c370e31d705c96788c8ebda2f859606581c784c0443b72614` |
| Event 10 | **844,341** | `c20b6a8787a629cfc345b7f4a4076c5f7379bdf527396236a60d6ce9dc10b9be` |
| Event 11 | **856,251** | `bfc69b38dc384b6f8a72ab801ddb6006f1e92472a052c0278387ec766a9f34f8` |
| Event 12 | **830,473** | `23a540923fca5aedc15b950bd24f5c84f7d168e033d43beb2719e2ad4256a6b4` |
| Event 13 | **872,973** | `182d0365865230e0b3f9be63ee923b1d893bb6af28fe7dbba4d0b9066e851ba0` |
| Event 14 | **869,780** | `223ada3f209c60ef25ec9e35d9bbc78bb59c6646e6998988ab7628c522c6ca0f` |
| Event 15 | **856,146** | `186d8c683f6fd076fd02293f9f0b18b17e6e56c3df6b7d35cc35bb4e953e3117` |
| Event 16 | **858,737** | `6244757f3e9eebf60e3f700ce7893934fdfcf85f7abe8d31a862fef5ef8c9b52` |

No decoded retail texture image, GLB, JSON report, raw payload, runtime log, private path, or game data is published. The full-Zeke 4K policy remains unchanged.

## 2026-08-22 — xpp-tool 2.11.0 full-identity gate captures one still-unowned draw

[Issue #44](https://github.com/deucebucket/infamous-xpp-textures/issues/44) is closed **COMPLETED** through merged [PR #45](https://github.com/deucebucket/infamous-xpp-textures/pull/45), merge [`87f0dc060bd0dd5dce6993b2f9b018c32e01c901`](https://github.com/deucebucket/infamous-xpp-textures/commit/87f0dc060bd0dd5dce6993b2f9b018c32e01c901). The release passed **119 tests**.

### RR — Really Readable rundown

#### What happened?

`xpp-tool` 2.11.0 generated a deterministic runtime allowlist from the exact cross-build texture oracle. It contains **501 lines / 32,565 bytes**, SHA-256 `d5aa557786472068f197d84b003a59c1cb8b69bcd54e4c785d97b5090663400d`. The runtime parser is fail-closed at **512 entries** and **40 KiB**.

Two foreground tests then separated whole-descriptor identity from full runtime identity:

- **Run 3 — whole-descriptor negative:** **28 whole hashes**, Zeke visibly present, exact completion at **10,275 observed uploads / 0 target uploads / 0 captured draws**. A surrounding later scene counter was roughly 10,994, but the durable run-3 completion record is the exact 10,275 value and is the only one used for the negative.
- **Run 4 — full-identity positive:** **501 target hashes**, **10,994 observed uploads**, **28 target uploads / 28 bound addresses**, and **one captured draw**. The three local payload files totaled **2,148 bytes**; guest memory remained untouched.

Run 4 event **1,209,939** contained **60 vertices / 114 indices / 38 nondegenerate triangles**. The validator ran twice and produced byte-identical **4,176-byte** GLBs, SHA-256 `0022bfc6b77f885931c37e00fb1ce995c74bdc3ab49ea8cfc1ab83e19a145d08`, and byte-identical **2,024-byte** JSON reports, SHA-256 `9c10e7ec8be776550e010ee30faebb84cd67f109ce936d1c58e202b4c6242c85`.

![Foreground proof for the full-identity capture](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-full-identity-foreground.png)

#### What does it mean?

**Proven:** the whole-descriptor form did not match a runtime upload in run 3, while full and mip-prefix identities selected one draw in run 4. The expanded allowlist, strict runtime parser, capture, validator, and Blender path all operated as designed.

**Also proven:** the three quick Blender views are disconnected flat panels. They are unrecognizable and are **not Zeke, a full body, or a proved body part**.

![Angle 1: disconnected panels](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-full-identity-draw-angle-01.png)

![Angle 2: disconnected panels](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-full-identity-draw-angle-02.png)

![Angle 3: disconnected panels](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-full-identity-draw-angle-03.png)

#### Why is the identity result narrower than ownership?

The draw had two exact identities in enabled fragment-texture slots **0 and 2**:

| Runtime identity | Cross-build descriptor mapping | Shape and runtime prefix |
|---|---|---|
| `ef53635f49d24db7e3375d7a1f4b0f477b6659f43cfc29b73ce692b06d889257` | BCUS **19** / NPUA **7** | **512×512**, format `0x88`, **349,520 bytes** |
| `c25654855cf871f1acb3cf1838b8eeb8e5c7c01a94169602c67de40c4b4b5529` | BCUS **28** / NPUA **8** | **128×128**, format `0x86`, **10,920 bytes** |

Cross-build identity proves that the same texture payload is recognized in both builds. It does **not** make addresses portable, make descriptor numbers semantic, prove shader sampling, or establish draw, XPP, or Zeke ownership. The capture explicitly records `shader_reference_proven=0`.

#### What will the next test prove?

Narrow the surface allowlist to a texture relationship with stronger ownership evidence. The next candidate must be distinguishable from shared environment or utility surfaces and must produce recognizable topology or independently proved XPP ownership before it enters character assembly.

### Exact tool and publication receipts

- Wheel: **102,726 bytes**, SHA-256 `8a424234f3a2801c4cfb12c6d22669fe37d635d7e558d63343193bd24ea79118`
- Test suite: **119 passed**
- Allowlist: **501 lines / 32,565 bytes**, SHA-256 `d5aa557786472068f197d84b003a59c1cb8b69bcd54e4c785d97b5090663400d`
- Runtime bounds: **512 entries / 40 KiB**

| Published image | Size | SHA-256 |
|---|---:|---|
| Foreground capture proof | **1,513,891 bytes** | `8bc69d0bca4dfa9d27d5a55bcf5d27a1edd886a262888561df8b6e41b356740c` |
| Blender angle 1 | **894,199 bytes** | `db03e80648b0c19db834d0a38bbe7c2c12e5d0423fce0b19e91f2c9910ffda67` |
| Blender angle 2 | **862,993 bytes** | `0be98aedd2ffe5cc279026ccc2b914e7b8f59c5f6bc1faf7b74b8a2dfde58b74` |
| Blender angle 3 | **888,051 bytes** | `0e62aadb5a733d854be4259441016da879339f210a15f3f3e70b8cc8a880c809` |

The allowlist, GLBs, JSON reports, raw payloads, private paths, and game data remain unpublished. The four normal-resolution images publish immediately as progress evidence; they do not satisfy or gate the future 3840×2160 fully assembled, textured Zeke render.

## 2026-08-22 — Texture-bound topology capture completes, but the texture is a dummy false positive

The first healthy texture-bound topology capture completed in the foreground game scene and produced a strict offline export. Its success condition was not merely “produce a file”; it had to select a draw through a meaningful Zeke texture identity and yield recognizable character geometry. It failed that identity condition.

![Foreground proof for the completed texture-bound capture](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-texture-bound-capture-foreground.png)

### RR — Really Readable rundown

#### What happened?

Event 1 used a **31-target exact texture allowlist** and selected one draw. The bounded capture contained **66 unsigned 16-bit indices**, **3 interleaved blocks**, **5 attributes**, and **133 captured vertices**. The source draw used `range_first=7`; the strict exporter initially rejected that nonzero base because its payload had already been sliced locally. After normalizing the bundle to local range zero without changing the captured bytes, all **22 / 22 triangles** were valid and nondegenerate.

The deterministic exporter produced the same **4,820-byte** GLB twice, SHA-256 `8173ecffba7be750f2c0f443468653d97914bbeaa98f69d35fdd38a8cfe40124`, and the same **1,950-byte** JSON report twice, SHA-256 `bd0c52cea82cf5df882846807ab83f3325c4ae1bc98f2d199bdf608d733b8428`.

#### What does it mean?

**Proven:** runtime texture-slot selection, bounded draw capture, strict normalization, deterministic GLB export, and Blender import all completed for this draw.

**Also proven:** three Blender 5.2 quick renders show disconnected, unrecognizable triangles. They do **not** show Zeke, a complete character, or a recognizable body component.

![Quick angle 1: disconnected triangles](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-texture-bound-false-positive-angle-01.png)

![Quick angle 2: disconnected triangles](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-texture-bound-false-positive-angle-02.png)

![Quick angle 3: disconnected triangles](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-texture-bound-false-positive-angle-03.png)

#### Why was the selected draw not Zeke evidence?

The bound texture SHA-256 `6e1395fcd6729a616dfded8fd8f67e5553c9889b77bd47f177796536213cc118` maps cleanly across builds—BCUS descriptor **22**, NPUA descriptor **25**—but it is only a **1×1, 8-byte, format `0x86`** texture. That shape is consistent with a dummy or broadly shared utility identity, not a discriminating character texture.

The runtime binding contract records only an enabled fragment-texture address. **Shader sampling was not proved, and draw ownership was not proved.** Therefore, the cross-build texture match was exact while the Zeke correlation was a false positive. This is a useful negative: it validates the pipeline and identifies a precise allowlist class to exclude.

#### What will the next test prove?

Exclude tiny and dummy-like texture identities before the next bounded visible-scene capture. A candidate advances only if its texture identity is meaningful, its capture contract stays exact, and its topology is recognizable or independently tied to a proved character component.

The existing render policy is unchanged: progress images publish immediately at quick normal resolution. The first new-policy 3840×2160 image remains the fully assembled, textured Zeke with head, hair, body/skin, clothes, and gear together. A 4× source texture scale remains separate from a 4K output canvas.

### Tool and publication boundary

The Blender tool state moved **present-unwired → reused Flatpak Blender → returned-with-evidence**. An initial `EEVEE_NEXT` invocation failed only because Blender 5.2 expected the `BLENDER_EEVEE` engine enum; the corrected invocation produced all three images. This was a narrow setup correction, not a geometry result.

| Published image | Size | SHA-256 |
|---|---:|---|
| Foreground capture proof | **1,514,569 bytes** | `b78a361c652cf5f3237f7c7aa77ac82397603bbeebe3ee10c2d6695b197b4a60` |
| Blender angle 1 | **851,566 bytes** | `4a8094b09cb2e3b8ca5245e7a7477fa3a524da2683387a0d37ff55cfa7c4a1b6` |
| Blender angle 2 | **859,298 bytes** | `e8bedd614e368912a935345d6c59601453f79299cba81036ad774a2ccf4b2b39` |
| Blender angle 3 | **849,717 bytes** | `11585ddea9bc9274c275c0194032bcfa1fec987309a8767c2448d0ecc16f0ffb` |

No GLB, JSON export report, captured payload, binding table, local path, raw game data, or proprietary geometry is published.

## 2026-08-22 — xpp-tool 2.9.0 cross-build character oracle

[Issue #42](https://github.com/deucebucket/infamous-xpp-textures/issues/42) is closed **COMPLETED** through merged [PR #43](https://github.com/deucebucket/infamous-xpp-textures/pull/43). The feature commit is [`f677ce9f0d921b58dda36178f57dce10d926f0ad`](https://github.com/deucebucket/infamous-xpp-textures/commit/f677ce9f0d921b58dda36178f57dce10d926f0ad), merged as [`469d2b0d1191709603c8224ad198aa2ef9c2cb00`](https://github.com/deucebucket/infamous-xpp-textures/commit/469d2b0d1191709603c8224ad198aa2ef9c2cb00). The [self-review](https://github.com/deucebucket/infamous-xpp-textures/pull/43#issuecomment-5382646818) completed before merge.

### RR — Really Readable rundown

#### What happened?

The new `character-oracle` compared sanitized texture and character contracts from two owned builds while deliberately ignoring storage-location fields.

- **31 / 31 texture descriptors** matched uniquely, with **0 missing** and **0 ambiguous**. All 31 occupied different descriptor indices between builds.
- Each build contained **852 texture identities** representing **536 unique exact hashes**. The exact texture allowlist is reusable; descriptor numbers are not portable.
- **16 / 16 character contracts** matched location-independently, with **0 missing** and **0 ambiguous**.
- The character contracts covered **7,453 descriptor-local vertices**, **30,429 indices**, **10,143 triangles**, and **48 packed streams**.

Two final reports were byte-identical at **6,704 bytes**, SHA-256 `b2118d39965f127cb7073a6e1bbb23f916a2846d49fa7281ec5b8af749c4bfa8`. The full suite passed **102 tests**. The fresh `xpp-tool` 2.9.0 wheel is **99,761 bytes**, SHA-256 `e55dc61bab87f8023ff41f784e689e8d4b247a9b12edb5a257bfa92e93e9d74a`.

#### What does it mean?

**Proven:** texture and character identities can be recognized across these builds by their exact content and structural contracts even when their numeric positions change.

In plain language, descriptor index is an address, not an identity. The oracle finds the same logical record after the build rearranges it. That gives the texture lane a reusable exact allowlist and gives the model lane a deterministic way to compare all 16 known character contracts without hard-coding offsets.

#### Why is this not an export or model result?

The oracle compares existing evidence; it does not decode a complete retail vertex stream or authorize mutation. **Repack, export, and injection remain false.** There is no new render because a screenshot would not demonstrate cross-build identity matching.

During self-review, a preliminary owned-build report failed because live parser contracts used tuples while saved JSON reports used lists. The normalizer was corrected to handle both representations and the fixture now uses tuples to prevent regression. That rejected preliminary report is **setup and tool-validation evidence**, not semantic negative evidence about the character data.

#### What does the next test prove?

The next gate remains one complete decoded retail character vertex stream. It must correlate packed stream bytes, decoded values, runtime arrays, exact topology, and character ownership. Closing that gate would advance reconstruction; this oracle alone does not prove UVs, materials, skinning, a rig, a full-character export, or runtime injection.

### Publication boundary

The raw reports, private paths, package details, archive and license material, payload identities, and proprietary data remain outside this wiki. Only aggregate counts, deterministic report receipt, public source links, and test/build receipts are recorded here.

## 2026-08-22 — xpp-tool 2.8.0 validates runtime-only topology exports

[Issue #38](https://github.com/deucebucket/infamous-xpp-textures/issues/38) is closed **COMPLETED** through merged [PR #39](https://github.com/deucebucket/infamous-xpp-textures/pull/39). The feature commit is [`6f53ca31c29750c9a3b815d2ab49639a8feb2ee7`](https://github.com/deucebucket/infamous-xpp-textures/commit/6f53ca31c29750c9a3b815d2ab49639a8feb2ee7), merged as [`b93db18862a38e40286814228c5cd04bc3a3b3c1`](https://github.com/deucebucket/infamous-xpp-textures/commit/b93db18862a38e40286814228c5cd04bc3a3b3c1).

### RR — Really Readable rundown

#### What happened?

`runtime-topology-diagnostic-export` accepted one complete owned runtime capture bundle and exported it twice. Both GLBs—a compact binary 3D interchange format—were byte-identical at **6,064 bytes**, SHA-256 `719bebeccb722023f465b7eb37bf751652e82e202f730595ca753f2ee575426d`. Both **1,286-byte** JSON reports were also byte-identical, SHA-256 `699192e2a6d3fc1dfa9485cae423445ac47488b0ecb6624f286596b361ecd4e6`.

Blender 5.2.0 imported exactly **one mesh with 184 vertices and 294 polygons**, **zero UV layers**, and **zero armatures**. The full post-merge suite passed **96 tests**.

#### What does it mean?

**Proven:** a complete runtime-only draw bundle can travel through a deterministic, fail-closed export and arrive in Blender with its topology intact. This lets researchers visually triage captured geometry before its package owner is known.

In plain language, the tool can show “what shape do these exact runtime bytes make?” It does not answer “which XPP record owns them?” or “what should this attribute mean?”

#### Why is the contract strict?

The input bundle is treated as immutable evidence. The exporter requires a regular, non-symlink directory and an exact regular-file set—no missing, extra, or substituted files. It validates the completion record and binding schema, reconstructs descriptor hashes and attribute masks, requires contiguous bounded blocks and unique attributes, verifies payload sizes and SHA-256 identities, bounds the index data, checks big-endian 16-bit triangle indices, and refuses output inside the input bundle.

The caller must explicitly select one finite, zero-frequency **float32×3 position hypothesis**. “Hypothesis” is important: the tool can interpret three 32-bit floating-point values as XYZ for this diagnostic, but it does not claim those values are proved model-space positions.

#### What remains unknown, and what comes next?

**Unknown:** draw ownership, XPP correlation, position semantics, UVs, materials, rigging, complete-character assembly, texture assignment, 4× content, authored PBR materials, and injection. A recognizable diagnostic shape does not close any of those gates.

- [Issue #24](https://github.com/deucebucket/infamous-xpp-textures/issues/24) continues stage-aware packed-stream correlation.
- [Issue #36](https://github.com/deucebucket/infamous-xpp-textures/issues/36) tracks assembly of independently proved components.
- [Issue #37](https://github.com/deucebucket/infamous-xpp-textures/issues/37) tracks UV and texture ownership plus honest retail, 4×, and authored-PBR display modes.

Partials publish immediately at quick normal resolution, and safe evidence publishes without waiting for a render. The existing 4K hair partial predates that policy. Once head, hair, body/skin, clothes, and gear are assembled and textured, publish the first 3840×2160 full-character render immediately; closeups, angles, turntable, 4×-texture mode, and labeled authored-PBR mode follow progressively without gating other evidence.

### Publication boundary

No new render was created for this result. The two GLBs, two JSON reports, immutable capture bundle, payloads, private paths, and model bytes remain outside the wiki and Git. The exact hashes above prove the local deterministic result without distributing those artifacts.

## 2026-08-22 — Runtime-complete capture closes the first component export chain

The model toolchain can now carry one exact known component from its package record through a complete runtime draw bundle into Blender. Public [assembly issue #36](https://github.com/deucebucket/infamous-xpp-textures/issues/36) tracks the remaining components, and [UV/material issue #37](https://github.com/deucebucket/infamous-xpp-textures/issues/37) tracks retail texture ownership plus honest retail, 4×, and authored-PBR material modes.

### RR — Really Readable rundown

#### What happened?

Proven `male_base_Zeke.xpp` **record 533752** now has the exact runtime index plus **three captured vertex streams** required for a runtime-complete component export. Blender reproduces the hair component as **184 vertices / 294 triangles**.

#### What does it mean?

One of the sixteen known Zeke geometry targets has crossed the complete component pipeline: exact package owner → exact runtime topology and streams → inspectable Blender geometry. This is the same proven hair component already published below, not a second or larger model claim.

#### Why is the model still incomplete?

**Proven:** the hair record, exact index, three runtime streams, topology counts, and coherent hair-shell geometry agree. **Unknown:** the other **15** known geometry targets, full body and clothing assembly, UV ownership, retail material bindings, skeleton and rig, 4× texture assignment, authored PBR materials, and runtime injection.

The neutral render is diagnostic. It does not demonstrate a textured, rigged, PBR, or full-character result.

#### What will the next test prove?

[Issue #36](https://github.com/deucebucket/infamous-xpp-textures/issues/36) will bind and assemble additional proven components as safe artifacts become available. [Issue #37](https://github.com/deucebucket/infamous-xpp-textures/issues/37) will separately establish UV and retail texture ownership before comparing retail, 4×, and authored-PBR material modes.

Partials publish immediately at quick normal resolution; renders never block other safe evidence. The first partial below predates that policy and remains 4K. The first new-policy 3840×2160 render publishes as soon as the textured head, hair, body/skin, clothes, and gear form one full Zeke; later closeups, angles, turntable, 4×-texture mode, and labeled authored-PBR mode publish progressively.

![Proven Zeke hair component from the runtime-complete record](/deucebucket/infamous-xpp-textures/wiki/assets/zeke-hair-record-533752-first-4k-public.png)

The existing public PNG is **6,262,555 bytes**, SHA-256 `e5b1d121605c5e093da5408fc93dbd167d6a75f12b863ef1db5e92c774a6e6e9`. No GLB, `.blend`, runtime stream, index payload, game data, local path, or private implementation artifact is published.

## 2026-08-22 — First runtime-complete Zeke component: hair

The success condition was a complete component-level chain: one proven XPP owner, its exact runtime index topology, its exact captured position payload, and a Blender render whose counts and shape agree. `male_base_Zeke.xpp` **record 533752** met that condition for Zeke's hair component.

### RR — Really Readable rundown

#### What happened?

The package record and runtime draw were bound to index SHA-256 beginning `231100e4…`. The exact captured position payload produced one Blender 5.2.0 mesh with **184 vertices and 294 triangles**. The neutral Workbench render is a coherent hair shell rather than an arbitrary pair of islands.

#### What does it mean?

**Proven:** record 533752 is the Zeke hair component, the runtime index topology matches, the position payload is exact, and Blender reproduces the expected component counts and visible shape.

In plain language, the research has moved from “this draw is exact but we do not know what it is” to “this exact draw is Zeke's hair.” That is the first component-level source-to-runtime-to-Blender chain to close.

#### Why is this not a full Zeke model?

The imported component has **zero UV layers and zero armatures** and uses a neutral diagnostic material. **Unknown:** retail UVs and material ownership, skin weights, joint indices, joint palette, skeleton hierarchy, bind transforms, neighboring components, LOD assembly, texture assignment, 4× content, round-trip replacement, and injection.

The exact runtime position payload is proved for this draw. That does not by itself establish original pre-skin model-space semantics for every source stream or authorize reshaping the package.

#### What will the next test prove?

Continue binding the remaining exact Zeke components and publish each safe artifact as it completes. Partial component renders use quick normal resolution. The first new-policy 4K render is a 3840×2160 image of the fully assembled, textured Zeke—head, hair, body/skin, clothes, and gear—not a 4K requirement for each fragment.

### Exact evidence

| Check | Result |
|---|---:|
| Proven source | `male_base_Zeke.xpp` record **533752** |
| Runtime index SHA-256 | `231100e4…` |
| Mesh objects | **1** |
| Vertices / triangles | **184 / 294** |
| Blender / render | **5.2.0 LTS / neutral Workbench material** |
| UV layers / armatures | **0 / 0** |
| Full character / rig / retail material | **not proved** |

![First 4K partial: proven Zeke hair component](/deucebucket/infamous-xpp-textures/wiki/assets/zeke-hair-record-533752-first-4k-public.png)

The sanitized **3840×2160** PNG is **6,262,555 bytes**, SHA-256 `e5b1d121605c5e093da5408fc93dbd167d6a75f12b863ef1db5e92c774a6e6e9`. Its decoded pixels match the accepted original, MD5 `1a93efa26f3b20fb25da751955b54023`.

- [Sanitized component import summary](/deucebucket/infamous-xpp-textures/wiki/assets/zeke-record-533752-first-4k-summary.json): **703 bytes**, SHA-256 `b44f8b695277df33f073640539e9762fee249159bf645d87f2b9f624bbc73f47`

No GLB, `.blend`, runtime payload, export report, render script, local path, or proprietary model file is published.

### Resolution and evidence-publication policy

This first hair partial was rendered at 4K before the resolution policy was corrected and remains as historical evidence. Future partial, component, and progress renders publish immediately at quick normal resolution.

“4K” means a **3840×2160 output canvas**. The first new-policy 4K publishes immediately when one textured full Zeke includes his head, hair, body/skin, clothes, and gear. Closeups, multi-angle shots, a turntable, a 4×-texture mode, and a clearly labeled authored-PBR mode follow progressively.

“4× textures” describes the source texture scale relative to retail; it is separate from the 4K canvas. Artifacts publish as soon as each passes its evidence and boundary checks. No render or display mode gates safe counts, hashes, logs, summaries, screenshots, or other wiki evidence.

## 2026-08-22 — xpp-tool 2.7.0 Blender diagnostic export

[Issue #34](https://github.com/deucebucket/infamous-xpp-textures/issues/34) is closed **COMPLETED** through merged [PR #35](https://github.com/deucebucket/infamous-xpp-textures/pull/35), merge [`f890c2cffb25ab7ae118ae8ae40cd9b3ea12a44e`](https://github.com/deucebucket/infamous-xpp-textures/commit/f890c2cffb25ab7ae118ae8ae40cd9b3ea12a44e). The success condition was narrow: export one exact draw deterministically, import it into Blender without inventing missing semantics, render the resulting geometry, and keep proprietary geometry artifacts outside Git.

### RR — Really Readable rundown

#### What happened?

`character-export` produced the same deterministic GLB twice from one complete RSX binding report and its exact hash-bound attribute payload. The caller explicitly selected attribute 0 as a **position hypothesis**; the tool recorded that choice but did not infer or approve it.

Blender 5.2.0 LTS imported the local GLB and completed a 1600×1000 Workbench render. The imported scene contains **one mesh object, 26 vertices, 24 triangles, zero UV layers, and zero armatures**. The render visibly contains **two disconnected geometry islands**.

#### What does it mean?

**Proven:** exact triangle topology and exact payload identity can travel through a deterministic diagnostic GLB into Blender and produce reproducible inspectable geometry.

In plain language, one real captured draw can now be looked at in a standard 3D tool. The result is intentionally small and unpolished because the tool refuses to manufacture missing model structure.

#### Why is this not a Zeke model or injection result?

**Inference:** attribute 0 may represent position because the caller selected it for this diagnostic and the result forms geometry. **Unknown:** whether those values are original model-space positions or already transformed draw-time data.

UVs, retail materials, skin weights, joint indices, joint palettes, skeleton hierarchy, inverse bind transforms, full-character assembly, rigging, texture assignment, 4× content, round-trip replacement, and injection all remain unproved. A topology-correct fragment is not a complete character.

#### What will the next test prove?

1. Inventory all exact Zeke draw pieces in a controlled scene.
2. Classify which exact streams are pre-skin positions, UVs, weights, and joint indices.
3. Bind each piece to its XPP wrapper, LOD, material, palette, and skeleton owner.
4. Export a complete rigged character only after those relationships reconcile.
5. Add 4× textures only after UV and material identity are proved, then require a fail-closed Blender round trip and game replacement test.

### Exact proof and publication boundary

| Check | Result |
|---|---:|
| Blender version / engine | **5.2.0 LTS / Workbench** |
| Mesh objects | **1** |
| Vertices / triangles | **26 / 24** |
| UV layers / armatures | **0 / 0** |
| Position semantic proved | **false** |
| Rigged / injection authorized | **false / false** |
| Post-merge tests | **89 passed** |
| Wheel | **88,418 bytes**, SHA-256 `59f0b8680a020f3e8ad70ffb410d6a59ed7d42b3dfaec0dbed0d725c6e906ab4` |

![Blender diagnostic render of the exact draw fragment](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/zeke-record-536488-diagnostic-render.png)

The accepted local render is **1,540,927 bytes**, SHA-256 `668047672eaf0c7364e6ea5f4964165a39c6e0505e00f2ecf1e667731b3f7776`. Its PNG metadata contained a workstation path, so that exact byte stream remains local. The published PNG is a metadata-free lossless re-encode with the same decoded 1600×1000 RGBA pixels: **1,201,487 bytes**, SHA-256 `9fbaa3ab4264f3700bb0f635e088a03982c2e2ad21121a3c9ab8acd454864a6a`. Decoded-frame MD5 is `1b8ce1f319bd6b8a8fab99128a8800c1` for both files.

- [Sanitized Blender import summary](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-blender-import-summary.json): **653 bytes**, SHA-256 `a876fb029f2a79db3e3fb003683d1cbf9398f75ede1478a18d1130d8c3c69bf6`

The GLB, `.blend`, raw attribute payload, complete export report, render script, and their identities remain local. No path, model payload, game geometry file, license material, or private implementation artifact is published. This is a diagnostic export milestone, not a full model, texture upgrade, injection, or game-runtime result.

## 2026-08-22 — Parent issue #24: stable half-float attr0 pool excluded from known Zeke topology

This sanitized model-lane checkpoint advances open [issue #24](https://github.com/deucebucket/infamous-xpp-textures/issues/24) without changing the public repository or `xpp-tool`. A private runtime diagnostic tracked as issue #31 and merged PR #32 applied the read-only identity gate proposed by the prior format inventory.

### RR — Really Readable rundown

#### What happened?

Five visible-Zeke frames produced **150 candidates = 150 entries = 150 parsed rows**, exactly **30 per frame**. The census found **13 stable vertex/index/descriptor identity triples**, each present in every frame. It accepted only half-float3 attribute-0 blocks with zero frequency and matching array/block strides; payload logging was off and guest memory was untouched.

#### What does it mean?

All 13 stable half-float attribute-0 identities are eliminated as candidates for the **known Zeke XPP topology set** in this scene. Exact index-hash overlap was **0 / 16**, and index-buffer-size overlap was also **0 / 16**.

The known Zeke binding remains the separately proven five-array draw: attribute 0 is float32 and attribute 9 is half-float3. That distinction narrows the Blender/model path away from the stable half-float attr0 pool and back toward reconstruction of the known draw.

#### Why is this not export or ownership proof?

**Proven:** the census completed without truncation while Zeke was visible, the aggregate is deterministic, and the 13 stable identities do not match the known Zeke topology hashes or sizes. **Unknown:** which models or passes own those 13 identities, and the semantic meaning of any array. They may still be valid data for other scene objects or passes.

The screenshot proves reachability and scene coverage only. It does not identify a mesh, assign position/normal/UV/weight meaning, show an HD change, or authorize export or injection.

#### What will the next test prove?

Build an offline model correlator around the known Zeke five-array draw. It must reconstruct the draw and join it to skeleton, joint palette, weights, bind transforms, and material ownership. The immutable NPUA80480 reference remains a second cross-build oracle only; no reference detail or byte is used or published here.

### Exact sanitized evidence

| Check | Result |
|---|---:|
| Frames | **5** |
| Candidates / entries / parsed rows | **150 / 150 / 150** |
| Entries per frame | **30 / 30 / 30 / 30 / 30** |
| Stable identity triples | **13**, each present in all five frames |
| Known Zeke topology index hashes / sizes | **16 / 16** |
| Exact hash overlap / size overlap | **0 / 0** |
| Semantic labels / model export | **false / false** |

- [Sanitized deterministic aggregate](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-half-identity-aggregate.json): **2,712 bytes**, SHA-256 `da96a2c86277c42a8d669e48efdcde9ade2e1c1bd0e88b0ac6699f96670bcc28`
- [Metrics summary](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-half-identity-metrics-summary.txt): **367 bytes**, SHA-256 `2a1c1cd983f74ae1c257fe35677acf4f88c10c105bbb23bc9c5dc2ba6b62f24d`
- [Metrics CSV](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-half-identity-metrics.csv): **844 bytes**, SHA-256 `5efc27e59a9cda609424f3e837837ee4b825901c1151aa3a565cd8f5b5b1ba4d`

![Visible Zeke during the half-float identity census](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-half-identity-foreground.png)

Screenshot: **1,235,948 bytes**, SHA-256 `d017fc785c64a76b6fab7035a864d05ef0457d7b0051fdd6ae65bbe59cfa311d`. The 23 descriptive startup-and-scene samples measured **26.234 mean / 29.980 median FPS**, range **10.680–32.330**; **361.739% mean / 355.000% median CPU**; **1,554,499.304 KiB mean / 1,491,560 KiB median RSS**; **38.870% mean / 0% median coarse GPU busy**; and **15.461 W mean / 16.007 W median slowPPT**. Audio was active in stereo at **48 kHz**. These numbers describe diagnostic reachability only; they are not a performance comparison or speed improvement.

No private repository link, source history, raw log, guest address, local path, payload, game data, executable identity, or license material is published. At this checkpoint `xpp-tool` was **2.6.0**; version 2.7.0 now adds only the fail-closed diagnostic export described above. Parent issue #24 remains open, and decoded semantics, rigged export, injection, and payload serialization remain false.

## 2026-08-22 — xpp-tool 2.6.0 cross-build texture rebase

[Issue #32](https://github.com/deucebucket/infamous-xpp-textures/issues/32) is closed **COMPLETED** through merged [PR #33](https://github.com/deucebucket/infamous-xpp-textures/pull/33). The source commit is [`3b47f8a4d0f16b2e4b06380663cd194c896ad7d7`](https://github.com/deucebucket/infamous-xpp-textures/commit/3b47f8a4d0f16b2e4b06380663cd194c896ad7d7), merged as [`cde6fe486c015f72607d5831991a8e8f5c15e02a`](https://github.com/deucebucket/infamous-xpp-textures/commit/cde6fe486c015f72607d5831991a8e8f5c15e02a).

The success condition was to isolate one intended texture promotion from a source-build candidate, match it to the correct target-build texture without trusting descriptor position, apply it on top of the target package, and prove that every unselected target texture remained owned by the target. The offline result met that condition.

### RR — Really Readable rundown

#### What happened?

The source and target each contain **85 texture descriptors**. The source candidate initially described as a one-texture promotion actually has changed chain bytes in **85 / 85** records: **84 same-size re-encodes** plus **1 promoted texture**. Explicit one-record selection isolated the intended promotion. Exact retail chain bytes and complete texture shape mapped it to **one target record at a different ordinal**; same-ordinal mappings were **0**.

The target retained **84 / 84** unselected chains. The selected target chain grew by **16 bytes**, while padded-chain and package deltas stayed at **0 bytes**. One target record was promoted.

#### What does it mean?

**Proven:** one intended texture edit can be rebased onto the target build without importing the source package's other 84 changed encodings. The exact committed-source output byte-matches the payload audited in the complete offline profile.

**Unknown:** the artifact has not been installed or executed. Runtime loading, scene use, image quality, stability, memory behavior, and rollback in a live profile are not yet proven.

#### Why is ordinal position not enough?

A texture **descriptor** records a texture's dimensions, format, faces, mip layout, and payload location. Descriptor order can change between builds. The rebase therefore uses the exact retail texel chain together with its complete shape as the identity, then writes the edited chain into the matching target descriptor while retaining the target package as the base.

This distinction matters because a same-size re-encode still changes bytes. Without explicit one-record selection, the 84 source-side re-encodes could overwrite target-owned textures even though their sizes look unchanged.

#### What will the next test prove?

The next separate gate is a protected install with a verified rollback, followed by runtime evidence that the profile loads, reaches the intended scene, uses the rebased texture, and remains visually and structurally correct. This entry authorizes none of those claims by itself.

### Exact package-level proof

| Check | Result |
|---|---:|
| Source descriptors / target descriptors | **85 / 85** |
| Changed source chains | **85**: 84 same-size re-encodes + 1 promotion |
| Explicitly selected / mapped | **1 / 1** |
| Same-ordinal mappings | **0** |
| Target unchanged chains verified | **84 / 84** |
| Target promoted records | **1** |
| Target chain / padded-chain / package delta | **+16 / 0 / 0 bytes** |
| Structural status | **Pass** |
| Zero-change control | **Target-byte-identical** |
| Committed-source output | **Byte-matches the audited profile payload** |

### Complete offline profile proof

| Scope | Entries including manifest | Manifest payload entries | Replaced | Unchanged | Output status |
|---|---:|---:|---:|---:|---|
| `install1` | **494** | **493** | **1** | **492** | Rebuilt and audited |
| `install2` | **2,250** | **2,249** | **0** | **2,249** | Byte-identical |
| **Total** | **2,744** | **2,742** | **1** | **2,741** | Published atomically offline |

The protected reference's size and modification time were unchanged. No live install or runtime run was performed.

### Release and evidence boundary

- [Sanitized aggregate rebase proof](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-npua-cross-build-texture-rebase-summary.json): **1,754 bytes**, SHA-256 `e5f58cf82575acbc0816d942110377ed9ce69283bfb6fc296f66edf5c1ca5d98`
- Full test suite: **74 passed**
- Focused rebase suite: **11 passed**, including the final source-duplicate test
- Additional checks: `compileall`, diff-check, and publication-boundary scan passed
- Fresh wheel: **83,498 bytes**, SHA-256 `851758f136643b97296fab413b302dc3e14d2ef1d95666c2ea9dc50a824d618e`

The summary contains aggregate counts, deltas, slot results, and generic identity-method labels only. No package name, descriptor index value, payload, private path, license material, RAP, executable identity, source/output archive hash, or private identifier is published. No screenshot accompanies this offline proof because a picture cannot establish cross-build identity or audit completeness.

## 2026-08-22 — xpp-tool 2.5.0 slot-qualified NPUA80480 routing

> **Resolved next gate:** `xpp-tool` 2.6.0 now performs the target-preserving cross-build rebase proposed here. The 2.5.0 entry remains the routing and zero-change control.

[Issue #30](https://github.com/deucebucket/infamous-xpp-textures/issues/30) is closed **COMPLETED** through merged [PR #31](https://github.com/deucebucket/infamous-xpp-textures/pull/31). The source commit is [`b7977545503e1dbf51e36f27eb253f8f45fafd5e`](https://github.com/deucebucket/infamous-xpp-textures/commit/b7977545503e1dbf51e36f27eb253f8f45fafd5e), merged as [`746b7b80d3acdd27120f8b3692d84591426c2296`](https://github.com/deucebucket/infamous-xpp-textures/commit/746b7b80d3acdd27120f8b3692d84591426c2296).

The success condition was narrow: select one package without relying on an ambiguous basename, rebuild only its intended archive slot, audit the entire packed profile, preserve the other archive byte-for-byte, and leave the protected reference unchanged. The zero-change proof met that condition.

### RR — Really Readable rundown

#### What happened?

One replacement was routed explicitly to its archive slot and exact manifest-relative path. The selected slot rebuilt and passed structural validation; the unselected slot was byte-identical to its input. Across the full profile, **2,744 entries including manifests / 2,742 payload entries** were audited. Chain delta, padded-chain delta, and package delta were each **0 bytes**; **0 records** were promoted.

#### What does it mean?

**Proven:** the packed-profile pipeline can now address one NPUA80480 target unambiguously even when the same short basename exists elsewhere. The older flat replacement layout is still supported when a basename has exactly one owner across the complete profile.

**Unknown:** no modified content was installed or rendered. This checkpoint does not prove image quality, runtime acceptance, scene use, or a working NPUA80480 texture mod.

#### Why does explicit routing matter?

A **slot** is one of the two packed install archives, `install1` or `install2`. A **manifest-relative path** is the complete path stored inside that archive's manifest. The tool now resolves in this order:

1. An explicit archive slot selects the correct packed namespace.
2. An exact manifest-relative path distinguishes repeated basenames inside that slot.
3. A legacy flat basename is accepted only when it has one global owner.
4. A wrong-slot request, ambiguous match, or duplicate target fails before output publication.

This keeps convenient legacy profiles working while making duplicate-name profiles fail closed instead of guessing.

#### What will the next test prove?

A separately authorized NPUA80480-native content change must pass exact routing, strict package validation, whole-profile audit, and protected-reference checks. Only a later guarded install and runtime test can prove that the changed content loads and is used in a scene.

### Exact aggregate proof

| Check | Result |
|---|---:|
| Routed replacements | **1** |
| Entries audited, including manifests | **2,744 / 2,744** |
| Payload entries audited | **2,742 / 2,742** |
| Selected slot | Rebuilt; **1 replacement / 492 unchanged payloads** |
| Unselected slot | **Byte-identical; 2,249 unchanged payloads** |
| Chain / padded-chain / package deltas | **0 / 0 / 0 bytes** |
| Promoted records | **0** |
| Structural status | **Pass** |
| Protected reference size and modification time | **Exact before/after match** |
| Live install or emulator run | **Not performed** |

### Release and evidence boundary

- [Sanitized aggregate routing proof](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-npua-slot-qualified-routing-summary.json): **861 bytes**, SHA-256 `d0de5194255e1b42dee06425f494b729470112e4bd3f800c17bcbb02bef8705d`
- Full test suite: **63 passed**
- Focused pipeline/PSARC suite: **18 passed**
- Additional checks: `compileall` and diff-check passed
- Fresh wheel: **79,670 bytes**, SHA-256 `fc38c9aea2eb0245bd5ae770f9af7eba2419665a09a50675907e0d88cba3b2b4`

The published summary contains only archive-slot labels, aggregate counts, byte deltas, and pass/fail booleans. No package name, game payload, private path, license material, RAP, executable identity, source/output archive hash, or private identifier is published. The reference remained outside Git and the live emulator profile. No screenshot accompanies this structural checkpoint because an image cannot prove routing identity or whole-profile audit completeness.

## 2026-08-22 — xpp-tool 2.4.0 cross-build oracle

> **Resolved next gate:** `xpp-tool` 2.5.0 now provides the slot-qualified, fail-closed routing required by this oracle. The 2.4.0 result remains the reason direct cross-build payload transfer is unauthorized.

[Issue #28](https://github.com/deucebucket/infamous-xpp-textures/issues/28) is closed **COMPLETED** through merged [PR #29](https://github.com/deucebucket/infamous-xpp-textures/pull/29), merge [`cb0d6ec52b0d859e9adb887f0e789bc959deff10`](https://github.com/deucebucket/infamous-xpp-textures/commit/cb0d6ec52b0d859e9adb887f0e789bc959deff10). The feature commits are [`8bb80de2226df53e301c3bf782bb5af78d32f207`](https://github.com/deucebucket/infamous-xpp-textures/commit/8bb80de2226df53e301c3bf782bb5af78d32f207) and [`951118522195d4217e6df5d8c2bd67ca3225449c`](https://github.com/deucebucket/infamous-xpp-textures/commit/951118522195d4217e6df5d8c2bd67ca3225449c).

The new `profile-oracle` command compares two protected two-archive profiles by archive slot and case-insensitive full manifest name. It emits only aggregate format, count, byte-comparison, and routing results. It never authorizes direct cross-build replacement transfer.

### RR — Really Readable rundown

#### What happened?

The oracle read the two owned packed profiles under the same supported PSARC contract. BCUS contained **2,296** package entries and NPUA contained **2,742**. It paired **2,296** entries by archive slot and complete manifest name; all **2,296** had different bytes, although **2,034** kept the same uncompressed size.

#### What does it mean?

The releases share a recognizable package catalog and container shape, but their package payloads are not interchangeable. A same-size change can be a build-specific re-encode or content change; size equality does not prove semantic equality, mod compatibility, or permission to transfer bytes.

#### Why must routing include the archive slot?

A **PSARC** is the packed archive holding many XPP/XPPS packages. Its **manifest** is the ordered name list used to locate those entries. NPUA has **444 package basenames duplicated across `install1` and `install2`**, while BCUS has none. A basename-only rule can therefore point at more than one NPUA package. **Slot-qualified routing** uses the install slot plus the full manifest name, so ambiguous short names fail closed.

#### What will the next test prove?

A separate NPUA-native routing gate must take an owned replacement source, select the exact target slot and full manifest identity, rebuild it against the target profile, and pass target validation. Only after that structural proof should a protected install and runtime test be considered. This checkpoint does not authorize direct BCUS-to-NPUA payload copying.

### Exact aggregate comparison

Both archive pairs use the supported PSARC version **1.3** contract: zlib compression, **65,536-byte** blocks, **30-byte** entry records, and flags **3**.

| Scope | BCUS packages | NPUA packages | Shared and compared | Byte-identical | Changed | Same-size changed | NPUA extra |
|---|---:|---:|---:|---:|---:|---:|---:|
| `install1` | 492 | 493 | 492 | 0 | 492 | 453 | 1 |
| `install2` | 1,804 | 2,249 | 1,804 | 0 | 1,804 | 1,581 | 445 |
| **Combined** | **2,296** | **2,742** | **2,296** | **0** | **2,296** | **2,034** | **446** |

Pair-wide basename census: BCUS **0** duplicates; NPUA **444** duplicates. Slot-qualified full-name pairs were unambiguous, but flat basename routing is not. The oracle verdict is `routing-ambiguous`, and `direct_replacement_transfer_authorized` is `false`.

### Evidence and release boundary

- [Aggregate full-byte oracle](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-npua-cross-build-oracle.json): **3,647 bytes**, SHA-256 `23c8aa9856a91123f7fe7e3296851e14f2ced9ebb1f9f9230a176741decd8640`
- Focused oracle tests: **7 passed**
- Full test suite: **55 passed**
- Wheel: **78,381 bytes**, SHA-256 `ebd365f00fee019e2dc63e687537f3887582cfac94349bb74d25314b41b60e15`

The pre/post reference stat receipts matched exactly. They remain private and are not attached. No install, extraction, or live RPCS3 run was performed. The published JSON passed the path, package-name, license, executable, receipt, and archive-hash boundary scan: it contains aggregate counts and container parameters only. No game package, payload, per-package hash, local path, executable identity, archive hash, license material, or reference receipt is published.

No screenshot accompanies this result because an image cannot prove whole-profile byte identity or routing safety. This is a tooling and catalog result, not runtime, HD, model, or injection proof.

## 2026-08-22 — Parent issue #24: visible format inventory finds a half-float3 pool

This sanitized runtime checkpoint advances open [issue #24](https://github.com/deucebucket/infamous-xpp-textures/issues/24) without changing the public repository or `xpp-tool`. Its success condition was complete, bounded accounting of every active attribute-0 block rejected by the existing float32×3 identity gate while Zeke was visibly present.

The inventory completed exactly.

### RR — Really Readable rundown

#### What happened?

Five frames contained **8,565 bounded attribute-0 draws**. The existing path accepted **8,431 float32×3 identity candidates** and emitted five frame-local identities. The excluded-format path saw **134 candidates** and emitted all **134**. Independent replay found **zero exact-shape occurrence-ordinal mismatches**.

#### What does it mean?

Every excluded record was **half-float3**: three 16-bit floating-point components, zero frequency, and matching array/block strides of **6, 10, or 16 bytes**. The missing pool is no longer an undefined set of “other formats”; it is a small structural family.

#### Why is this not Zeke or position proof?

**Proven:** the half-float3 shapes were active in a screenshot-linked scene with visible Zeke. **Unknown:** which shape belongs to Zeke or any other object, and whether it stores positions, normals, skinning values, or another attribute. A 6-byte stride can hold three half-floats; 10 and 16 bytes can also contain another interleaved field or padding. Shape alone cannot name the data.

#### What will the next test prove?

Run a half-float3-specific read-only identity census that joins stable shape, bounded vertex/index data, and descriptor identity. Compare that exact evidence with the proven visible-Zeke topology draw. Only a scene-stable identity match may earn a one-record canary.

### Exact accepted evidence

Frame 1 was partial and contained **6** excluded occurrences. Full frames 2–5 each contained **32**. No per-frame or total cap truncated the inventory.

| Repeated occurrences | Exact shape |
|---:|---|
| **20** | half-float3, stride 6, range 0+366, location class 0 |
| **20** | half-float3, stride 16, range 0+376, location class 0 |
| **20** | half-float3, stride 10, range 0+216, location class 0 |
| **16** | half-float3, stride 10, range 0+685, location class 0 |
| **8** | half-float3, stride 6, range 0+518, location class 1 |
| **8** | half-float3, stride 10, range 0+235, location class 1 |

- [Exact shape counts](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-format-inventory-shapes.txt): **1,694 bytes**, SHA-256 `0edee719ec8036a2c27b28af9f7f2c20ecbd5cb0c3cf8ec3b4a0c51b8e8ea14f`
- [Per-frame stride counts](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-format-inventory-frame-strides.txt): **458 bytes**, SHA-256 `cbb4472b822d8bd12727200b22e00d5e6c151cc319965adca63afeacf13ae7e0`
- [Invariant replay](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-format-inventory-invariants.txt): **167 bytes**, SHA-256 `155144733d2e7dca2cc316f02f61a8ef7e9d31029744e0e67401f8132b10f9ba`

No excluded payload, content hash, guest address, register, program, or guest-memory byte is present. Guest memory was untouched. The public evidence records shapes and aggregate counts only.

### Foreground scene and descriptive metrics

![Accepted foreground inventory with normal visible Zeke](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-format-inventory-foreground.png)

Screenshot: **1,236,066 bytes**, SHA-256 `e66ea7e0dab1e7086b332901ded95ef8ac07bdc44304b907f5f2218316f2ee3e`. It proves scene coverage, not HD rendering, model ownership, or injection. Audio was active in stereo at **48 kHz**.

The 27 startup-and-scene samples measured **26.116 mean / 29.940 median FPS**, range **11.330–33.030**; **381.556% mean / 359.000% median CPU**; **1,505,346.815 KiB mean / 1,497,988 KiB median RSS**; **30.296% mean / 0% median coarse GPU busy**; and **14.965 W mean / 15.034 W median slowPPT**. These measurements describe diagnostic reachability, not a performance comparison.

- [Metrics CSV](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-format-inventory-metrics.csv): **983 bytes**, SHA-256 `53ba085d723f5527d8455a7aece3f95355822e61b169b83248e75017e711f3d0`
- [Metrics summary](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-format-inventory-metrics-summary.txt): **275 bytes**, SHA-256 `bbfea9c047ad023f2a56c7425fb87610ff1e253b617100c41aa154e868a2433c`
- [Sanitized aggregate summary](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-format-inventory-summary.txt): **3,162 bytes**, SHA-256 `50dcb543b6cb868e99645635cca9d24bf5e10d7787c0f3cb75e3ccc220b1002d`

### NPUA80480 cross-build profile boundary

An immutable owner-supplied **NPUA80480 v1.00** reference served the separate aggregate cross-build oracle above. It was not used by this runtime test and remains outside the live profile. Renderer-critical content is still packed in two PSARCs, with no loose XPP/XPPS files, so it is not automatic loose-file injection. BCUS98119 remains the primary native render authority; cross-release names, package identities, or addresses require explicit reviewed mapping.

No private repository link, private source or PR history, raw runtime log, local path, guest address, program data, payload, game/reference bytes, executable or archive identity, or license information is published here. At this checkpoint the tool release was **2.6.0**; version 2.7.0 now adds only the diagnostic export above. Parent issue #24 remains open, and decoded semantics, rigged export, injection, and payload serialization remain false.

## 2026-08-22 — Parent issue #24: context census rejects the later-context hypothesis

This sanitized runtime checkpoint advances open [issue #24](https://github.com/deucebucket/infamous-xpp-textures/issues/24) without changing the public repository or `xpp-tool`. It tests the leading explanation left by the occurrence counters: whether a later use of the stable 60-position identity has a different shader or transform context and could therefore be visible Zeke.

> **Resolved next gate:** the format inventory found exactly 134 half-float3 records in the accepted scene. The next gate is exact identity binding inside that family.

It did not.

### RR — Really Readable rundown

#### What happened?

Across five foreground frames, **8,756 eligible occurrences** emitted one frame-local context each: **1048/1, 1930/1, 1925/1, 1926/1, and 1927/1**. Every repeated use inside a frame shared the same base geometry identity, vertex-program identity, fragment-register identity, and transform-constant identity.

#### What does it mean?

The “visible Zeke is a later occurrence under a different tested shader or transform context” hypothesis is rejected for this 60-position identity. Program identities stayed stable across full frames 2–5. Transform identity changed between frames, as animated frame state can, but never split the roughly 1,925 uses inside a frame.

#### Why is the conclusion trustworthy but narrow?

**Proven:** every emitted context was occurrence 1, the **512-entry cap** never truncated a frame, all counter invariants passed, the screenshot visibly contains Zeke, and no mutation occurred. **Unknown:** which object or render pass owns this repeated upload. Hash equality does not identify a position stream, model, texture, normal, or any other semantic role.

#### What will the next test prove?

Stop canarying the 60-position identity. Build a bounded read-only inventory of attribute-0 blocks rejected before float32×3, especially their type, component count, stride, frequency, and range. A stable candidate in a visible-Zeke frame must be identified before any format-specific canary.

### Exact frame counts

| Frame | Eligible occurrences | Distinct contexts | First occurrence |
|---:|---:|---:|---:|
| 1, partial | **1,048** | **1** | **1** |
| 2 | **1,930** | **1** | **1** |
| 3 | **1,925** | **1** | **1** |
| 4 | **1,926** | **1** | **1** |
| 5 | **1,927** | **1** | **1** |
| **Total** | **8,756** | **5 frame-local entries** | — |

The complete sanitized counter chain was **8,922 persistent draws → 8,907 indexed/readable draws → 11,705 interleaved blocks → 11,675 bounded blocks → 8,907 attribute-0 blocks → 8,756 float32×3 / matching-stride / zero-frequency candidates → 8,756 eligible occurrences → five context entries**. Context hashes changed between frames but never within a frame. Payload logging was disabled, guest memory was untouched, and no raw program, register, constant, address, or game byte is published.

### Screenshot-linked scene proof and metrics

![Normal Zeke during the context census](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-context-census-foreground.png)

The five frames completed from internal **2:32.015 through 2:33.001**. Diagnostic hashing shifted the target later than the prior 2:28 capture, but the foreground screenshot still visibly covers Zeke. Screenshot: **1,230,330 bytes**, SHA-256 `70fa3520dc2ace11c7f019bcbcf4ba21911e2f9eb116354539ac5a1e1219ff32`. It proves scene coverage, not HD rendering or model identity.

The 26 startup-and-scene samples measured **22.795 mean / 25.130 median FPS** with a **9.320–31.350** range; **349.846% mean / 347.000% median CPU**; **1,606,943.231 KiB mean / 1,489,718 KiB median RSS**; **61.115% mean / 97.500% median coarse GPU busy**; and **14.483 W mean / 14.210 W median slowPPT**. PipeWire was active at **48 kHz stereo**. These measurements describe reachability and diagnostic overhead, not a performance improvement.

- [Metrics CSV](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-context-census-metrics.csv): **972 bytes**, SHA-256 `ee8a625c77205f474c0591fc50cad6da4e8a981c87adf970fbd490ea2fb2e87e`
- [Metrics summary](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-context-census-metrics-summary.txt): **330 bytes**, SHA-256 `ca59ca3c69f1a75023c941321b5b1b8536278655c2e131cd27534b4710ce747f`
- [Sanitized aggregate summary](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-context-census-summary.txt): **2,836 bytes**, SHA-256 `7d008162d2dd98da93303018371f367c5e9705b3458a6453da64346413946ff9`

No private repository link, source history, raw log, runtime address, program/register/constant bytes, payload, game data, or secret is published here. Clean teardown left no emulator process. `xpp-tool` remains **2.3.0**, parent issue #24 remains open, and decoded semantics, export, injection, and payload serialization remain false.

## 2026-08-22 — Parent issue #24: census dedup hid 9,546 later occurrences

This sanitized checkpoint advances open [issue #24](https://github.com/deucebucket/infamous-xpp-textures/issues/24) without changing the public repository or `xpp-tool`. Its question was whether the prior census emitted one identity per frame because format filters rejected the rest, or because repeated eligible uses collapsed under the deduplication key.

> **Correction from the context census:** all repeated 60-position uses inside a frame share the tested vertex-program, fragment-register, and transform-constant context. The later-different-context Zeke hypothesis is now rejected for this identity.

The counters prove deduplication was the blind spot.

### RR — Really Readable rundown

#### What happened?

Across five exact foreground frames, the existing filters accepted **9,551 float32×3 identity occurrences** but emitted only **five entries**—one per frame. The candidate/entry counts were **1910/1, 1910/1, 1910/1, 1909/1, and 1912/1**. Exact vertex, index, and descriptor identity collapsed **9,546 later occurrences**.

#### What does it mean?

The earlier one-candidate-per-frame result was a deduplication artifact, not a lack of compatible candidates. No position format or memory bound needs widening to explain the missing search space.

#### Why does this revise the earlier canary interpretation?

**Proven:** the canary changed the first matching occurrence per flip. **Inference:** a later occurrence sharing that geometry identity may be the visible Zeke use under a different transform, shader program, material, or render pass. **Unknown:** which occurrence, if any, owns Zeke. The first-use negatives remain valid, but they do not reject all later uses.

#### What will the next test prove?

Add bounded occurrence/context evidence—such as occurrence ordinal plus stable program or transform context—then select a small justified occurrence window. Mutating all ~1,910 uses at once would destroy attribution. Raising memory limits or widening formats does not address the proven blind spot.

### Exact coverage table

| Frame | Persistent draws | Eligible identity occurrences | Emitted identity entries |
|---:|---:|---:|---:|
| 1 | **1,943** | **1,910** | **1** |
| 2 | **1,943** | **1,910** | **1** |
| 3 | **1,943** | **1,910** | **1** |
| 4 | **1,942** | **1,909** | **1** |
| 5 | **1,945** | **1,912** | **1** |
| **Total** | **9,716** | **9,551** | **5** |

The full counter chain was **9,716 persistent draws → 9,701 indexed/readable draws → 12,891 interleaved blocks → 12,861 bounded blocks → 9,701 attribute-0 blocks → 9,551 float32×3 / matching-stride / zero-frequency candidates → 9,551 eligible occurrences → five emitted entries**. Every per-frame and total invariant passed. No filter was widened, no mutation occurred, payload logging remained off, and guest memory remained untouched.

### Screenshot-linked scene proof

![Normal Zeke during the exact occurrence-coverage census](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-census-coverage-foreground.png)

Five frames completed from internal **2:27.761 through 2:28.268**. Screenshot: **1,236,807 bytes**, SHA-256 `0b541ae967fcbe46940ba70969431b94d747dc109460624c2188f24ccc9f7470`. It proves scene and timing coverage, not occurrence ownership or HD rendering.

### Sanitized evidence and descriptive metrics

- [Coverage table](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-census-coverage.tsv): **551 bytes**, SHA-256 `111931a1d6b459046f88bc0d9bf3dc9c000d59b1f0d3a1327238099d7de133ab`
- [Metrics CSV](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-census-coverage-metrics.csv): **993 bytes**, SHA-256 `931091f77f4888830f12ad6d4d02f0595caf42058032eb0721b5f68da420558e`
- [Metrics summary](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-census-coverage-metrics-summary.txt): **329 bytes**, SHA-256 `b43ba29ccf914f9e70a3d511cd26f271e8d0ab311a203cf9b5aed94876b99273`
- [Sanitized aggregate summary](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-census-occurrence-summary.txt): **3,246 bytes**, SHA-256 `728b2f37ad492bbb5dd885b3966351f347ccc6907d944c073dca9d28f13e57fa`

The 27 startup-and-scene samples measured **24.902 mean / 26.770 median FPS**, **362.074% mean / 359.000% median process CPU**, **1,589,192.593 KiB mean / 1,485,208 KiB median RSS**, **42.889% mean / 0% median coarse GPU busy**, and **14.690 W mean / 15.064 W median slowPPT**. Instantaneous zero-GPU samples remain included. Audio was active at **48 kHz stereo**. These are descriptive reachability measurements, not an optimization comparison.

No raw log, guest address, private source detail, local path, payload byte, game data, or secret is published here. Clean teardown left no emulator process. `xpp-tool` remains **2.3.0**, parent issue #24 remains open, and decoded semantics, export, and injection remain false.

## 2026-08-22 — Parent issue #24: complete 325-slot canary rejects visible-Zeke identity

> **Correction from the occurrence counters:** the three partial windows cover all 325 slots of the **first matching occurrence**. Roughly 1,910 eligible occurrences share the identity in each frame. The first-use negative remains valid; later-use ownership is unresolved.

This sanitized checkpoint advances open [issue #24](https://github.com/deucebucket/infamous-xpp-textures/issues/24) without changing the public repository or `xpp-tool`. Its dual success condition was: keep every event within the established **512-byte safety ceiling**, and cover all 325 candidate Z slots while Zeke was visible.

The windowing tool passed. The visible-Zeke identity hypothesis failed.

### RR — Really Readable rundown

#### What happened?

The runtime diagnostic divided one exact 325-slot candidate into three windows: **0–127**, **128–255**, and **256–324**. Each window fired exactly three times. The first two changed **128 components / 512 bytes** per event; the final window changed **69 / 276**. The three screenshots show Zeke visible and visually normal.

#### What does it mean?

**Proven tool result:** a large exact candidate can be tested in bounded windows without raising the mutation ceiling. **Proven model result:** every one of the 325 Z slots was covered across separate accepted runs, yet Zeke did not visibly deform. This candidate is rejected as his visible position stream in this rooftop scene.

#### Why is the model conclusion scoped?

The buffer may still feed an off-screen, depth, shadow, collision, or another pass. Those are possible **inferences**. **Unknown:** the buffer's actual object or pass ownership. The result does not prove universal non-use.

#### What will the next test prove?

Stop spending canary runs on this target. Broaden the visible-consumer census beyond the first eligible draw per frame, then correlate the expanded candidates with known packed-input-to-GPU shapes and the exact rooftop time window. Exact evidence must select the next candidate before mutation.

### Complete coverage result

| Window | Changed per event | Exact events / completion | Replacement SHA-256 | Visible result |
|---|---:|---:|---|---|
| **0–127** | **128 components / 512 bytes** | **3 / 185 ms** | `9cd171fead9d079ee5c20123fb4eeb0ebb128b8af896af55cf1dc51d96af434a` | Zeke normal |
| **128–255** | **128 / 512** | **3 / 206 ms** | `cec09fed12dd0cd92c1eb13d057a8d9b2e3988a7349e1a73032d65e724a54999` | Zeke normal |
| **256–324** | **69 / 276** | **3 / 167 ms** | `752b48bb83869591d23cf0bebffa681f603b6d891c1baa355d32022ecc670784` | Zeke normal |

All windows matched vertex SHA-256 `9019c20f8b6f86d878b2f47b2fa893c64c9dcbc6f113921d4c7ed6dab135078f` (**3,900 bytes / 325 position-shaped slots**), descriptor `e22764573650cd1da094728a1232ac4169c342627b256cd18041600c15a849b8`, and index SHA-256 `dff2c1a64588fe661f66451e960ea378a6b5b393e89d3a95c709160ac67d0e31` (**3,090 bytes / 1,545 indices**). Selected Z values became `10000.0` only in temporary upload copies. Payload logging stayed off and guest memory remained untouched.

### Three foreground screenshots

Window 0–127:

![0–127 partial canary shows normal Zeke](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-partial-canary-0-127.png)

Window 128–255:

![128–255 partial canary shows normal Zeke](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-partial-canary-128-255.png)

Window 256–324:

![256–324 partial canary shows normal Zeke](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-partial-canary-256-324.png)

Screenshot identities: **1,236,103 bytes**, SHA-256 `39b369d4aa6bd6adda8b165d0cc13bc0d1cafa6e6c3b4b887e7d6d40c385c939`; **1,237,917 bytes**, `fd222f7abe419768b2ddbaefb0bd7f7c692869ecf10fee9cd5246aa3f88784ac`; and **1,236,766 bytes**, `fc2a9db7ba640b8761d4ac87889b6a0ce341facafa6251b0c2666dca90b092c5`.

The images prove scene coverage and an obvious-deformation negative. They are not HD or subtle per-pixel comparisons.

### Validation, provenance, and metrics

Legacy full-range input stayed compatible. Zero components, an over-range count, a **516-byte** request, and a start beyond the 325-slot range failed closed.

The provenance split is explicit. Early compatibility/invalid and accepted 0–127 evidence used a bounded-only build whose executable was later overwritten, so no binary hash is invented for it. Invalid-start and accepted 128–255 / 256–324 evidence used the later archived build. The first 128–255 attempt stalled before the observer armed and contributes **no model-identity evidence**.

| Window | Samples | FPS mean / median | CPU mean | RSS mean | GPU mean / median | PPT mean / median |
|---|---:|---:|---:|---:|---:|---:|
| 0–127 | 15 | **27.494 / 27.530** | **417.8%** | **1,761,837 KiB** | **86.533% / 100%** | **15.432 / 15.017 W** |
| 128–255 | 10 | **27.245 / 27.455** | **402.4%** | **1,774,720 KiB** | **90.000% / 100%** | **14.313 / 14.138 W** |
| 256–324 | 10 | **27.115 / 27.325** | **409.1%** | **1,778,384 KiB** | **70.400% / 100%** | **14.535 / 14.116 W** |

- [0–127 metrics](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-partial-canary-0-127-metrics.csv): **601 bytes**, SHA-256 `1f504fd2e7def6df8d966dce7d77063a8bdb281b565bed4ea83f483c32c1c1f5`
- [128–255 metrics](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-partial-canary-128-255-metrics.csv): **425 bytes**, SHA-256 `40077886702f2a2aab72ac9571367518241ab5a24d30d8cd929fbdda666b916d`
- [256–324 metrics](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-partial-canary-256-324-metrics.csv): **421 bytes**, SHA-256 `d535640433e22a791b06852acfe2ed4ab9d558ef799076f3578ce305f3ff322a`
- [Sanitized aggregate summary](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-partial-canary-summary.txt): **3,981 bytes**, SHA-256 `cae7215db7f0cf5b705606c21968a1a47ca8dfda8af61e2843b2cc9290295ad7`

These measurements describe reachability; sample counts and scenes differ, instantaneous zero-GPU samples remain included, and no performance improvement is claimed. Audio was active at **48 kHz stereo** in every accepted run. Clean teardown left no emulator process.

No raw log, guest address, private source detail, local path, payload byte, game data, or secret is published here. `xpp-tool` remains **2.3.0**, parent issue #24 remains open, and decoded semantics, export, and injection remain false.

## 2026-08-22 — Parent issue #24: stable 60-vertex canary visual negative

This sanitized checkpoint advances open [issue #24](https://github.com/deucebucket/infamous-xpp-textures/issues/24) without changing the public repository or `xpp-tool`. Its success condition was an attributable visible Zeke/model deformation after three exact, bounded mutations of the stable 60-vertex consumer inside the corrected 2:28 window.

The mechanical condition passed. The visual condition failed.

### RR — Really Readable rundown

#### What happened?

The exact consumer matched at internal **2:27.601, 2:27.660, and 2:27.738**. Every event changed all **60 Z components / 240 bytes** in one temporary upload copy, produced replacement SHA-256 `57d428e210be63ce176d45f5af07228b79ba0a512d63b2d1f89ad92ebeadb8eb`, and requested a screenshot. Event three completed the bounded window after **151 ms**.

Both inspected automatic screenshots show Zeke centered and visually normal. There is no obvious spike, stretch, displaced body part, or other model deformation.

#### What does it mean?

**Proven:** exact selection, upload-copy mutation, event bounds, screenshots, and teardown worked. **Scoped negative:** the 60-vertex / 114-index consumer is not an obvious visible-Zeke geometry target under this Z mutation in this scene.

#### Why is the conclusion narrow?

The consumer may draw an off-screen, occluded, tiny, depth-only, or visually insensitive object, or another attribute may control Zeke. Those remain possible **inferences**. The timing-aligned read-only reference is from a separate run. It confirms the scene/window, but character animation and draw timing make it unsuitable as a pixel-identical A/B control. Subtle pixel-level effects remain unmeasured.

#### What will the next test prove?

The frame-1 **325-vertex** candidate remains untested. A full Z change would touch **1,300 bytes**, above the existing **512-byte safety ceiling**. The next contract must still require the complete 325-vertex hash and layout but cap each event at **128 changed components / 512 bytes**. Positive, rejection, no-overwrite, and exact foreground tests must pass before the real canary.

### Exact canary contract and result

| Evidence | Exact result |
|---|---|
| Vertex | `ef8f92292629a4237f53c9e7d9914ac6178990399bc0c3d6f7bfbe1644ecd235`; **720 bytes / 60 vertices** |
| Descriptor | `e22764573650cd1da094728a1232ac4169c342627b256cd18041600c15a849b8` |
| Index | `fc4a52e7f751e563ea125d017054e85139587cb29dcd07f321909bd8eae2fab6`; **228 bytes / 114 indices** |
| Layout | Main-memory indexed triangles; one float32×3 attribute; stride 12 |
| Mutation | **60 components / 240 bytes per event**; three events; temporary upload copy only |
| Runtime safety | Payload logging off; guest memory untouched; clean exact-process teardown |

### Automatic screenshots and separate-run reference

Canary frame 1:

![First exact canary frame shows normal Zeke](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-zeke60-canary-frame1.png)

Canary frame 2:

![Second exact canary frame also shows normal Zeke](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-zeke60-canary-frame2.png)

Timing-aligned read-only reference from the separate census run:

![Separate-run read-only reference for the same scene and timing](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-zeke-window-census-foreground.png)

Frame 1: **1,237,210 bytes**, SHA-256 `b9b54b5b4a38cb460525dc203d0a5055417ac2e57680b47ac2ef5744c7fe46b1`. Frame 2: **1,236,767 bytes**, SHA-256 `1c84da619d3e53b41bbc8d5c7464205356108526d601ed61cb47fa0a686670a8`. Separate-run reference: **1,235,047 bytes**, SHA-256 `fc5d5f5ff22febec98c1051c314b7c89ccb5b86cae95ce8451bcf5034f8a964d`.

The two canary frames support the obvious-deformation negative. They do not support a subtle per-pixel comparison or universal visibility claim.

### Sanitized evidence

- [Aggregate summary](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-zeke60-canary-summary.txt): **3,324 bytes**, SHA-256 `a507cebb1139c873995e22bc37a07aff5844681ef820c7a3eea12e0e3ed50f54`
- [Metrics CSV](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-zeke60-canary-metrics.csv): **602 bytes**, SHA-256 `60350e092d4c31963bcf58b220165f9200bbe66dcaa98bc92c498ce2bc74d6d0`

Fifteen post-canary samples measured **27.707 mean / 27.750 median FPS**, **459.533% mean process CPU**, **1,776,344 KiB RSS**, **93% mean / 100% median coarse GPU busy**, and **15.058 W mean slowPPT**. One instantaneous **0% GPU-busy** sample is retained. Audio was active at **48 kHz, 16-bit stereo**. These metrics are descriptive, not a performance comparison or improvement claim.

No focused raw log, guest address, private source detail, local path, payload byte, game data, or secret is published here. Clean teardown left no emulator process. `xpp-tool` remains **2.3.0**, parent issue #24 remains open, and decoded semantics, export, and injection remain false.

## 2026-08-22 — Parent issue #24: active Zeke-window census narrows targets

This sanitized checkpoint advances open [issue #24](https://github.com/deucebucket/infamous-xpp-textures/issues/24) without changing the public repository or `xpp-tool`. Its success condition was five completed census frames inside the established Zeke timing window, a foreground screenshot visibly containing Zeke, and at least one active consumer in the previously observed structural family.

The gate passed. Identity remains unproved.

### RR — Really Readable rundown

#### What happened?

A read-only runtime census captured **five frames from internal 2:27.794 through 2:28.214**. Zeke is centered and visible in the requested foreground screenshot. Frame 1 recorded one **325-vertex / 1,545-index** pair. Frames 2–5 repeated one exact **60-vertex / 114-index** pair.

#### What does it mean?

The prior runtime canary sampled around **2:39**, roughly **11 seconds after** the established 2:28 Zeke processing window. Correcting that timing found a different, stable set of active main-memory indexed triangle consumers while Zeke was actually visible. This is strong narrowing.

#### Why is neither pair called Zeke yet?

**Proven:** the five frames completed, Zeke is visibly present, and both pairs use descriptor `e2276457…`, one float32×3 attribute, stride 12, unsigned-16 indices, and indexed triangles. **Inference:** one or both pairs may contribute to Zeke because timing and structural family align with prior observations. **Unknown:** which pair, if either, controls Zeke. Scene co-occurrence is not model identity.

#### What will the next test prove?

Run two separate exact, bounded canaries at the same 111-second gate: one for the 325-vertex frame-1 pair and one for the stable 60-vertex pair. A visible, attributable Zeke deformation is the acceptance signal. A clean frame rejects only that exact pair in that window.

### Exact aggregate result

| Frames | Vertex identity and shape | Index identity and shape | Shared draw contract |
|---|---|---|---|
| 1 | `9019c20f8b6f86d878b2f47b2fa893c64c9dcbc6f113921d4c7ed6dab135078f`; **3,900 bytes / 325 vertices** | `dff2c1a64588fe661f66451e960ea378a6b5b393e89d3a95c709160ac67d0e31`; **3,090 bytes / 1,545 indices** | Descriptor `e22764573650cd1da094728a1232ac4169c342627b256cd18041600c15a849b8`; main memory; indexed triangles; float32×3; stride 12 |
| 2–5 | `ef8f92292629a4237f53c9e7d9914ac6178990399bc0c3d6f7bfbe1644ecd235`; **720 bytes / 60 vertices** | `fc4a52e7f751e563ea125d017054e85139587cb29dcd07f321909bd8eae2fab6`; **228 bytes / 114 indices** | Same exact descriptor and draw contract across all four frames |

The result is **five entries / five frames / two exact consumer pairs**. Payload logging stayed off and guest memory remained untouched. The records are position-shaped candidates; neither semantic ownership nor model injection is established.

### Screenshot-linked foreground proof

![Zeke centered in the active-window census frame](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-zeke-window-census-foreground.png)

Screenshot: **1,235,047 bytes**, SHA-256 `fc5d5f5ff22febec98c1051c314b7c89ccb5b86cae95ce8451bcf5034f8a964d`. The image proves scene coverage and reachability. It is not HD proof and does not identify either consumer as Zeke.

### Sanitized evidence

- [Aggregate summary](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-zeke-window-census-summary.txt): **3,134 bytes**, SHA-256 `1f1c8d5a846b778c777b3197c2d00b93288569424dde37abd6102e50f35bc5af`
- [Runtime bounds](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-zeke-window-census-bounds.tsv): **106 bytes**, SHA-256 `b3ed92fb8b995d55861405840bbc63c5784cae1b30159f213d94047aa1e64778`
- [Metrics CSV](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-zeke-window-census-metrics.csv): **607 bytes**, SHA-256 `8c90d5512790ebcbf747150844bfd4d30cad25c8b5c7262d38037fb766c87d6d`

Fifteen post-census samples measured **26.539 mean / 27.290 median FPS**, **423.733% mean process CPU**, **1,789,094.4 KiB mean RSS**, **100% coarse GPU busy**, and **14.986 W mean slowPPT**. Audio was active at **48 kHz, 16-bit, stereo**. These metrics are descriptive, not a performance comparison or improvement claim.

The runtime diagnostic was private-fork-only, opt-in, and read-only. No focused raw log, guest address, path, private source detail, payload byte, game data, or secret is published here. Clean exact-process teardown left no emulator process. `xpp-tool` remains **2.3.0**, parent issue #24 remains open, and decoded semantics, export, and injection remain false.

## 2026-08-22 — Parent issue #24: repeated consumer passed mechanically, failed visually

This sanitized checkpoint advances open [issue #24](https://github.com/deucebucket/infamous-xpp-textures/issues/24) without changing the public repository or `xpp-tool`. The pass condition had two parts: exact bounded mutation of the repeated 128-vertex consumer, and an attributable visual change in the automatic screenshot window.

The mechanical condition passed. The visual condition failed.

### RR — Really Readable rundown

#### What happened?

The exact vertex, descriptor, and index identities matched on flips **3490, 3491, and 3492**. Each event changed all **128 Z components / 512 bytes** in one temporary upload copy. Three events completed in a **205 ms** active window and requested screenshots. Adjacent requests coalesced to one saved automatic canary frame.

#### What does it mean?

**Proven:** the hash-gated upload-copy mechanism worked under its component, byte, flip, time, screenshot, and guest-memory bounds. **Scoped negative:** the repeated 128-vertex consumer is not the visible Cole/Zeke character-position stream for this exact scene and time window.

#### Why is the target not declared universally invisible?

The canary frame, same-run post-canary control, and earlier same-timing census control show intact Cole, Zeke, couch, rug, televisions, fence, rooftop, and obvious props. Their differences are ordinary Cole idle animation and lighting. The candidate could still feed occluded/off-camera geometry, a depth-only or other non-color pass, or a shader path where attribute 0 is not final clip position. Those possibilities are **inferences**, not identified roles.

#### What will the next test prove?

The next bounded test can target the other census identity. If that is also silent, broaden the census to compressed and multi-attribute position formats plus evidence that a draw contributes to the color result. No stream receives a character or model label without an attributable screenshot change.

### Exact mechanical result

| Flip | Event age | Window offset | Changed components / bytes | Replacement SHA-256 |
|---:|---:|---:|---:|---|
| 3490 | **123,028 ms** | **28 ms** | **128 / 512** | `1be84caac37e287a91c56ef067f25a0c5d6d8c70a581dea923e9b278e835c056` |
| 3491 | **123,121 ms** | **121 ms** | **128 / 512** | Same exact identity |
| 3492 | **123,205 ms** | **205 ms** | **128 / 512** | Same exact identity; completed |

Candidate identities:

- Vertex: `ae8111c39d39ad6374e9dd1ec501aaa9863b03b32fdeed177a03b383eea7653d`
- Descriptor: `e22764573650cd1da094728a1232ac4169c342627b256cd18041600c15a849b8`
- Index: `e8d4f61335094f6c1c9174250c1511f72e811b647422fa2636f9d51913e5a538`

Across three temporary copies, the canary performed **1,536 transient byte writes**. Guest memory remained untouched.

### Visual comparison

Canary frame:

![Canary frame with intact visible scene](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-consumer-canary-frame.png)

Same-run post-canary control:

![Post-canary control with normal idle-animation and lighting differences](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-consumer-canary-control.png)

Canary frame: **1,692,051 bytes**, SHA-256 `5dfec68831dbc129f21bf80aeefe1f713043e31c3a1abc66fedfddbf6d3301b2`. Same-run control: **1,695,569 bytes**, SHA-256 `1fed3fa19abab84bfc389a1b1e84f220421c1a0a10e32b0d2591c4b1728cfb04`. Earlier same-timing census control: SHA-256 `19d3bbdd27bffb0003c4dbc87676a4b6e31a0fbe4175112f1320872dcbd4bf54`.

The visible evidence supports normal animation/lighting differences and no attributable missing, exploded, or displaced geometry.

### Sanitized evidence

- [Aggregate summary](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-consumer-canary-summary.txt): **2,458 bytes**, SHA-256 `8e4b4483f9ecd24157d72eceafadc91206f3c6cce8fbd881c281c845340e01b6`
- [Sanitized canary log](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-consumer-canary-sanitized.log): **1,698 bytes**, SHA-256 `985d3bf48b54c70d520c0682278a210e7b02388d34cc35d0dc2fecc4b829021a`
- [Metrics CSV](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-consumer-canary-metrics.csv): **641 bytes**, SHA-256 `23810f7cfa6d9547ad6da4393fbe8dd82cf86e1323926ea70727c55102281216`

Final ten samples: **28.358 mean / 29.205 median FPS**, **510.4% mean CPU**, **1,760,744.4 KiB mean RSS**, **99.8% mean coarse GPU busy**, and **15.183 W mean slowPPT**. Audio was active at **48 kHz, 16-bit, stereo**. These metrics are descriptive; no performance improvement is claimed.

The runtime canary is private-fork-only, default-off, and upload-copy-only. No upstream submission was made. No runtime address, private source detail, path, filename, raw trace, payload byte, manifest, game data, or guest-memory modification is published. Fatal/assert markers were zero, and exact teardown left no emulator process. `xpp-tool` remains **2.3.0**, parent issue #24 remains open, and decoded semantics, export, and injection remain false.

## 2026-08-22 — Parent issue #24: visible-frame census found two consumer identities

This sanitized checkpoint advances open [issue #24](https://github.com/deucebucket/infamous-xpp-textures/issues/24) without changing the public repository or `xpp-tool`. Its success condition was a bounded, screenshot-linked list of aggregate index/vertex identities from real visible gameplay, with no payload bytes or guest-memory changes.

The gate passed: three completed flips yielded three entries and two identities.

### RR — Really Readable rundown

#### What happened?

The default-off runtime census waited **123 seconds**, then recorded completed flip IDs **3641, 3642, and 3643** while Cole and Zeke were visible in controllable rooftop gameplay. A **flip** is a completed frame sent for display. The census requested three screenshots; adjacent requests coalesced at presentation, so two distinct PNGs were saved. Frame 1 contained one consumer identity. Frames 2 and 3 contained the same second identity byte-for-byte.

#### What does it mean?

The search has moved from upstream source lineage to consumers observed in the actual visible frames. Two exact candidate families replace the earlier millions-of-draw search space. The repeated **128-vertex** consumer is ranked first because its vertex, index, and descriptor identities remained stable across two consecutive frames.

#### Why is neither candidate called Cole or Zeke?

The screenshots prove that Cole and Zeke were visible when the census ran, but each frame contains many draws. Aggregate identity and repetition do not reveal which visible object a candidate renders. Semantic ownership remains unknown until a bounded mutation causes an attributable visual change.

#### What will the next test prove?

A strict temporary-upload-copy canary will select the repeated candidate by exact vertex, index, descriptor, size, format, and title gates. A short automatic-screenshot window can prove or reject its link to a visible object. If it is silent, the same bounded test moves to the frame-1 candidate.

### Exact aggregate identities

| Flip / frame | Vertex identity | Index identity | Descriptor | Status |
|---|---|---|---|---|
| 3641 / 1 | `ea1c624059e88598043b44e5436abcc534135b9623b4427cdb510bca0d4d3d96`; **1,472 bytes / 92 vertices / stride 16 / attr mask `0x0101` / main memory** | `20a6b9622523f9d95daf7956a88e7bcc3e65d98b4e8321731d2657efcbd67199`; **312 bytes / 156 indices** | `4d44aca66b3131afe144e653e22d33404566dc8cb47addb0df731b3cf4ba1ad2` | Unique candidate |
| 3642 / 2 | `ae8111c39d39ad6374e9dd1ec501aaa9863b03b32fdeed177a03b383eea7653d`; **1,536 bytes / 128 vertices / stride 12 / attr mask `0x0001` / local memory** | `e8d4f61335094f6c1c9174250c1511f72e811b647422fa2636f9d51913e5a538`; **420 bytes / 210 indices** | `e22764573650cd1da094728a1232ac4169c342627b256cd18041600c15a849b8` | Repeated candidate, first occurrence |
| 3643 / 3 | Same exact vertex identity | Same exact index identity | Same exact descriptor | Repeated candidate, second occurrence |

Both candidates are indexed float32×3 position-shaped consumers. That format does not identify object ownership or authorize model injection.

### Screenshot-linked foreground proof

![Census screenshot 1 shows controllable Cole/Zeke gameplay](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-consumer-census-frame1.png)

![Census screenshot 2 shows the adjacent visible gameplay frame](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-consumer-census-frame2.png)

Screenshot 1: **1,694,262 bytes**, SHA-256 `39b6e932cb427f652d556a00f03513e8943e0969008620e77c843b2ae33045b9`. Screenshot 2: **1,694,363 bytes**, SHA-256 `19d3bbdd27bffb0003c4dbc87676a4b6e31a0fbe4175112f1320872dcbd4bf54`. Both show Cole, Zeke, HUD, and tutorial text. They prove scene linkage and reachability, not which candidate draws which character.

### Sanitized evidence

- [Aggregate summary](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-consumer-census-summary.txt): **2,597 bytes**, SHA-256 `4dbada814f29e561875ffc56a8a00d3dd1e9a53e12966a3cf20a353a650ebd55`
- [Runtime bounds](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-consumer-census-bounds.tsv): **106 bytes**, SHA-256 `22b61250107db7ef8c4d5a34790155ec494a1756dfbf973f84dd73fdc142120f`
- [Sanitized census log](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-consumer-census-sanitized.log): **2,531 bytes**, SHA-256 `885d0c3bd7dac4bfa015e21eca5194373cae9f087c848623275b3ebf46384458`
- [Metrics CSV](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-consumer-census-metrics.csv): **729 bytes**, SHA-256 `144c58bee7eb5591b2c31339c06927586d560bfead4ae58241da265d88beb6e2`

Final ten gameplay samples: **26.838 mean / 27.215 median FPS**, **423.7% mean CPU**, **1,810,068.8 KiB mean RSS**, **80.0% mean coarse GPU busy**, and **14.626 W mean slowPPT**. Audio was active at **48 kHz, 16-bit, stereo**. These metrics are descriptive; no performance gain is claimed.

The runtime census was private-fork-only, default-off, and read-only. No upstream submission was made. No runtime address, private source detail, path, filename, raw trace, payload byte, game data, or guest-memory modification is published. Fatal/assert markers were zero, and exact teardown left no emulator process. `xpp-tool` remains **2.3.0**, parent issue #24 remains open, and decoded semantics, export, and injection remain false.

## 2026-08-22 — Parent issue #24: tracked 324-byte visible-position hypothesis rejected

This sanitized runtime checkpoint advances open [issue #24](https://github.com/deucebucket/infamous-xpp-textures/issues/24) without changing the public repository or `xpp-tool`. Its success condition was an attributable visible deformation after mutating the candidate position range in automatic frames that clearly contained the character.

That condition failed across one-float, 27-component, and bounded multi-draw tests.

### RR — Really Readable rundown

#### What happened?

Run 4 proved the temporary-copy mutation fired, but its automatic screenshot preceded visible Zeke. Run 5 added a 15-second gate and changed one candidate Z value with Zeke clearly visible; he remained normal. Run 6 changed all **27 Z components** across the tracked 324-byte range in one draw; visible Zeke again remained normal. Run 7 allowed at most **16 events**, required **50 ms** spacing, and stopped after **2 seconds**. It accepted **four** mutations over **1.535 seconds** and saved three consecutive normal Cole frames.

#### What does it mean?

**Proven:** the tracked 324-byte source range is not the position stream driving the visible character in these frames. **Proven:** the earlier screenshot-timing explanation is ruled out by the multi-draw, multi-frame result.

#### Why did source tracking point to the wrong range?

Byte lineage and memory reuse are not the same as draw identity. A range can descend from a known model-processing output and later overlap vertex uploads without being the index/vertex consumer that produces the visible character. The prior correlation was useful lineage evidence, but it was not a semantic label.

#### What will the next test prove?

A visible-frame consumer census will capture aggregate index-buffer and vertex-buffer hashes, descriptors, and screenshot linkage only. It will rank stable float32×3 consumers from the known visible frame. A new canary is allowed only after one consumer is tied to the character by affected-frame proof.

### Four-run result

| Run | Mutation and bound | Automatic-frame result | Descriptive mean / median FPS |
|---|---|---|---:|
| 4 | One component, one draw | Establishing shot before visible Zeke; timing unresolved | **13.997 / 13.965** |
| 5 | One component after 15-second age gate | Zeke visible and normal | **14.779 / 14.745** |
| 6 | 27 / 27 Z components, one draw | Zeke visible and normal | **14.407 / 14.375** |
| 7 | Four 27-component draws over 1.535 seconds | Three consecutive Cole frames, all normal | **14.380 / 14.670** |

The metrics describe different observer workloads and scene timing; they are not a performance comparison.

### Automatic visual evidence

Run 4 established the timing problem:

![Run 4 automatic frame precedes the visible character](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-position-run4-auto.png)

Run 5 and run 6 captured visible Zeke after their mutations:

![Run 5 one-component test contains normal Zeke](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-position-run5-auto.png)

![Run 6 27-component test contains normal Zeke](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-position-run6-auto.png)

Run 7 captured three consecutive normal Cole frames:

![Run 7 frame 1](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-position-run7-frame1.png)

![Run 7 frame 2](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-position-run7-frame2.png)

![Run 7 frame 3](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-position-run7-frame3.png)

Screenshot identities: run 4 **931,321 bytes**, SHA-256 `9d54725c3956e45daa205c535f121f07ca4c982d6c8d08aebd59dd1272f17453`; run 5 **1,241,856 bytes**, `05d6276ea61f1f68934a7e7ee1e9404977a059f32ffc8c8d5565acbc264dba15`; run 6 **1,241,386 bytes**, `c9329a09169ba67d728567e3fb7917636424afc4ac4e1b1d4f1a58392a851a9f`; run 7 frames **928,770 / 930,096 / 937,940 bytes**, SHA-256 `75f1636fe29037caf9ee05102f676d1cb771d6039ef9b2752bcf2157d6deb966`, `b3fcb9857dd217327494588472bdddb500bb747b146943e1bf6372010bf64277`, and `526b2a9cbeeeb911b315036ac134713e286e142226dbce85c1bdada25857124b`.

### Sanitized evidence

- [Aggregate summary](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-visible-position-range-summary.txt): **2,434 bytes**, SHA-256 `eae1ed7e01cf61c41d030fe513ce3ff912227354c058a6000c2546b1732524d7`
- [Run 4 metrics](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-position-run4-metrics.csv): **731 bytes**, SHA-256 `080d2f347ab82dfa52fbdeda618c957b0caf75a1c3dd2be94981bdcb09a4683d`
- [Run 5 metrics](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-position-run5-metrics.csv): **726 bytes**, SHA-256 `66434438f029f1f3c7c71634c010210157b57f11603d4d0cfccafffcc4f1ac86`
- [Run 6 metrics](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-position-run6-metrics.csv): **727 bytes**, SHA-256 `d75c103bf028b02011c58aff26748e79db5254fa974a7023ea835849eb4eb3d8`
- [Run 7 metrics](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-position-run7-metrics.csv): **733 bytes**, SHA-256 `08ca562352198e1987dc6d8d9ed2545383612772d2fb989ddeebc324efa55968`

No focused trace, runtime address, private source link, manifest, candidate blob, captured payload, raw buffer, game data, or proprietary payload is published. The screenshots prove the visible negative result, not HD rendering or model injection. `xpp-tool` remains **2.3.0**, parent issue #24 remains open, and decoded semantics, export, and injection remain false.

## 2026-08-22 — Parent issue #24: SPU arrays are transformed before final RSX upload

This sanitized runtime checkpoint advances open [issue #24](https://github.com/deucebucket/infamous-xpp-textures/issues/24) without changing the source repository or `xpp-tool`. It follows the known SPU output into later GPU vertex-upload overlap and measures how many source bytes survive.

### RR — Really Readable rundown

#### What happened?

Three bounded tests tightened the relationship one step at a time. A cross-run search found **0 / 5** exact final arrays in later uploads. Live tracking then retained **6 / 6** current-run SPU output ranges and captured **64** later RSX overlaps, again with zero full exact matches. The final test compared the current-run source bytes directly: the two 324-byte instances retained at most **111** and **109** bytes, while companion arrays retained at most **3** and **1** bytes.

#### What does it mean?

The SPU output is an earlier model-processing stage, not the final vertex data consumed by the GPU. The game transforms or overwrites these bind-pose arrays before the final RSX upload. **RSX** is the PS3 GPU.

#### Why does this explain the unchanged strong canary?

The earlier replacement hash proved the SPU copy changed exactly, but the later pipeline then changed or replaced those bytes before rendering. The negative screenshot was therefore a stage-placement result. It was not evidence of a PS3 memory cap, a malformed XPP container, or a failed same-size copy.

#### What will the next test prove?

A separately gated, disabled-by-default one-float change in the private final upload copy can test the actual visible boundary without modifying guest memory. A bounded visible deformation would prove that final upload is the correct model-injection gate; no deformation would reject the remaining draw/attribute assumption.

### Exact aggregate boundary

| Run | Exact observation | Descriptive mean / median FPS |
|---|---|---:|
| Cross-run target search | **5 targets / 1,280 bytes; 0 exact upload matches** | **22.664 / 22.705** |
| Current-run live ranges | **6 / 6 ranges; 64 overlaps; 0 full exact matches** | **12.901 / 13.195** |
| Current-run byte survival | **6 exact SPU outputs; 64 overlaps; 0 full exact matches** | **14.764 / 15.045** |

The byte-survival overlaps were `attr0`, float32×3, stride 12, main-memory triangle draws. This is an exact observed format and draw shape, not authorization to label the source array `POSITION`.

### Foreground proof

Run 1, exact-target search:

![Run 1 reached foreground rooftop gameplay](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-rsx-survival-run1-gameplay.png)

Run 2, current-run live-range bridge:

![Run 2 reached the foreground Zeke scene](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-rsx-survival-run2-gameplay.png)

Run 3, current-run byte-survival observer:

![Run 3 reached the foreground Zeke scene](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-rsx-survival-run3-gameplay.png)

Screenshot identities: run 1 **1,691,553 bytes**, SHA-256 `cf4741915ecf63a6ab2c9c5e4ae76f7dc9d852d0e1a9d36c0c03e8af5bd73d32`; run 2 **930,495 bytes**, SHA-256 `387e56877e04a4735dfa439a61e9f875326890942bce634247b0113bdc7a88de`; run 3 **1,258,572 bytes**, SHA-256 `3e26dfb42cd7f986cca27a2d31f82973fcf1f399610a5f10ffc794bd934bf4a5`. They prove scene reachability and stable execution, not HD rendering, semantic identity, or injection.

- [Sanitized aggregate summary](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-rsx-byte-survival-summary.txt): **2,118 bytes**, SHA-256 `8a0578cc8fdce884e976c89dabad539e9ace8c634b230ddc2b8708d4e412cf7d`
- [Run 1 metrics](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-rsx-survival-run1-metrics.csv): **729 bytes**, SHA-256 `6a334bfa317ea00914487a789dd7301af227874b50691f3b4d6081d56da58f45`
- [Run 2 metrics](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-rsx-survival-run2-metrics.csv): **721 bytes**, SHA-256 `a9b3719b7cb2d49dc3ba138ff7c82564706a7bf13327be710d306c90764b3b57`
- [Run 3 metrics](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-rsx-survival-run3-metrics.csv): **731 bytes**, SHA-256 `0514e805cd1c2e6cd6b6549827e82f7eee5247caad4ba99f15736dbc648720b9`

All runs recorded zero fatal/assert events and completed exact teardown. Metrics are descriptive only because observer workload and scene timing differ. No focused trace, runtime address, target blob, candidate payload, game data, proprietary payload, private implementation detail, or private repository link is published. `xpp-tool` remains **2.3.0**, parent issue #24 remains open, and decoded semantics, export, and injection remain false.

## 2026-08-22 — Parent issue #24 same-size output canary: transport pass, visual binding negative

This sanitized runtime checkpoint advances open [issue #24](https://github.com/deucebucket/infamous-xpp-textures/issues/24) without changing `xpp-tool`. The pass condition for **transport** was exact replacement of the same-size 324-byte subrange in both bounded 560-byte transfers. The separate **visual** pass condition was a repeatable deformation after a deliberately strong one-float change.

Transport passed. The visual condition did not.

### RR — Really Readable rundown

#### What happened?

Run 1 replaced the first matching sequence-3 output. A second otherwise identical output arrived at sequence 4 and correctly failed the original single-sequence gate. The corrected explicit sequence set `3,4`—not a wildcard—then replaced both +50 outputs in run 2. Run 3 changed the same single float from `2400.073486328125` to `10000.0` and again replaced both outputs.

#### What does it mean?

**Proven:** the exact same-size 324-byte subrange can be inserted into both live 560-byte copies while preserving the other 236 bytes. The replacement-transfer hash repeated for both +50 events and repeated again for both strong-canary events. All runs reached foreground gameplay without a crash or assertion and shut down cleanly.

#### Why do retail-looking screenshots matter?

The screenshots are the negative visual result. Zeke is visible, yet neither +50 nor the strong one-float change creates an obvious spike or displacement. Because the modified hashes prove transport occurred, the unchanged picture points the next investigation downstream rather than back to the copy hook.

It does **not** prove which explanation is correct: the buffer may be copied, transformed, overwritten, unused by this draw, or belong to another object or mesh part. It also does not authorize `POSITION` semantics, arbitrary-size replacement, or model injection.

#### What will the next test prove?

Trace the written range through later reads, copies, transforms, and the selected RSX draw. The canary should move only to the first downstream boundary with exact destination-to-consumer proof.

### Exact three-run truth

| Run | Transport result | Visual result | Correct conclusion |
|---|---|---|---|
| 1 | Sequence 3 replaced; sequence 4 rejected by the initial exact gate | No repeatable deformation | Sequence scalar is scheduling-sensitive; use only the explicit observed set |
| 2 | Two +50 one-float replacements; both full transfers SHA-256 `6b2f1e9f82b1234be503486e0e63f1b14f84c542cfe8717d7ff91e6c2c8b5079` | Looks retail | Same-size transport proved; visual draw binding unproved |
| 3 | Two replacements after `2400.073486328125` → `10000.0`; both full transfers SHA-256 `4d57e829d8034844d0f0187917e11c8752c03cd9bbb9acbe5e26ed0336246729` | Looks retail | A stronger value does not produce the expected deformation; do not assign `POSITION` |

The original full-transfer SHA-256 remains `037553b543866e268a9b183047557d50f5560ebc101f5b420ad0125cf0acf7be`. The 324-byte source array remains `30b2bec0d2991e04a7e9b62bd178fda808e301d615bc8ea56d55bbd7e5289baf`.

### Foreground visual evidence

Run 2 after both +50 replacements:

![Run 2 gameplay looks retail after two exact +50 replacements](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-output-canary-run2-gameplay.png)

Screenshot: **1,692,281 bytes**, SHA-256 `7260bb9298b1d2863486150a77966a34330eafe1545b36e2111a29f8fd93c2df`.

Run 3 after both strong one-float replacements:

![Run 3 gameplay looks retail after two exact strong replacements](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-output-canary-run3-gameplay.png)

Screenshot: **1,692,128 bytes**, SHA-256 `3e0c591b8fb893aad5a10258b9c142784500fa00456cccdc8105ada5784b3299`.

Both screenshots prove foreground reachability and the absence of the expected visual deformation in these frames. They are not HD before/after images and do not prove a visible model replacement.

### Sanitized evidence

| Run | Summary | Descriptive metrics |
|---|---|---|
| 1 | [1,396 bytes](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-output-canary-run1-summary.txt), SHA-256 `dd8eab0b7b1a85c2a30f65054d416aee317626b8a67cae2808031fef2b42c393` | Not published; no performance conclusion |
| 2 | [1,647 bytes](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-output-canary-run2-summary.txt), SHA-256 `cc3cd8f2086cabfee17a302e873a2dee5b12c2f9cbb785b7188d72fed2ad7f2a` | [691 bytes](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-output-canary-run2-metrics.csv), SHA-256 `9d29a6ef716e98317b50db2fe8949917bc4d905cf0ce26754038fdf1e74fb5db`; **14.221 / 14.205 mean / median FPS** |
| 3 | [1,802 bytes](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-output-canary-run3-summary.txt), SHA-256 `850e6ea2054335dec65f5bbce5dde67194f2e0e6a414cc7b7fc9ed2c573b8e1b` | [699 bytes](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-output-canary-run3-metrics.csv), SHA-256 `b094c6a67a8078c3cd4c3b56570e79f09e0e9228857d8a532e1bbe50eaf663e4`; **14.015 / 13.990 mean / median FPS** |

Metrics describe the diagnostic runs only and are not controlled comparisons. No runtime address, raw or focused log, manifest, candidate blob, captured output payload, game data, proprietary payload, or private repository link is published. `xpp-tool` remains **2.3.0** with **5 / 5** numeric round trips; decoded semantics, export, and injection remain false.

## 2026-08-22 — Parent issue #24 intact stream-zero SPU DMA hypothesis rejected

This runtime-only checkpoint advances open [issue #24](https://github.com/deucebucket/infamous-xpp-textures/issues/24) without changing the repository or `xpp-tool`. The exact contiguous **260-byte** stream-zero block was searched across approximately four minutes in the same controllable rooftop scene. The observer loaded the two missing final-array targets totaling **532 bytes**, but saw no matching input and therefore armed no output window.

### RR — Really Readable rundown

#### What happened?

The full stream-zero block produced **zero exact input matches, zero armed windows, zero captured outputs, and zero output-target matches**. The foreground game remained controllable in the same scene and shut down cleanly.

#### What does it mean?

**Proven:** stream zero is not consumed as one intact matching SPU DMA block through this observer boundary in this scene. The two missing final arrays therefore do not follow the same complete-block path as packed streams 1–3.

This cleanly separates two facts: stream zero still reconstructs the two final interleaved arrays exactly, while its runtime transport differs from the positive 560-byte packed-stream output path.

#### Why does this not reveal the actual transport or semantics?

The observer only tested one exact contiguous-block hypothesis. Smaller SPU fragments, a larger containing read, PPU or RSX copying, or data already resident in another allocation remain possible. Exact transport also would not by itself identify position, normal, tangent, UV, joint, or weight roles. Injection remains false.

#### What will the next test prove?

A fragment-level search can test whether the 260 bytes are divided or gathered by SPU reads. Separately observing PPU/RSX memory-copy boundaries can test non-SPU transport. The next accepted mapping must be exact and repeatable without publishing guest addresses.

### Aggregate result

| Evidence | Result |
|---|---|
| Input hypothesis | One exact contiguous **260-byte** stream-zero block |
| Missing output targets | **264 + 268 = 532 bytes** |
| Foreground duration | Approximately **4 minutes** |
| Input matches | **0** |
| Armed output windows | **0** |
| Captured outputs | **0** |
| Output-target matches | **0** |
| Runtime boundary | Same controllable rooftop scene; clean exact teardown; no remaining emulator process |

### Current truth

| Class | Claim |
|---|---|
| **Proven** | The intact 260-byte stream-zero block did not enter the observed exact-match SPU DMA path in this scene. |
| **Proven** | Prior exact stream-zero-to-RSX byte reconstruction remains valid. |
| **Inference** | Unchanged stream zero uses a different transport shape or boundary from packed streams 1–3. |
| **Unknown** | Smaller fragments, larger containing transfer, PPU/RSX copying, or already-resident bytes. |
| **False** | Decoded semantics, export, replacement authorization, and injection. |

### Foreground reachability and descriptive metrics

![Controllable rooftop gameplay during the stream-zero transport checkpoint](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-stream0-gameplay.png)

Screenshot: **1,692,957 bytes**, SHA-256 `999f710e9c043d1896c879d1c13656dd364e6e0419804ef4d5d9028242e03090`. It proves the diagnostic reached the matching rooftop scene with Cole, Zeke, HUD, minimap, and tutorial prompt. It is reachability evidence, not an HD or replacement comparison.

| Metric | Ten-sample descriptive result |
|---|---:|
| Mean / median FPS | **28.964 / 29.170** |
| FPS range | **27.12–30.04** |
| Mean process CPU | **448.7%** |
| Mean RSS | **1,783,986.4 KiB** |
| Mean slowPPT | **15.035 W** |
| Mean coarse GPU busy | **99.1%** |

These values are not comparable to the prior three-target run because matcher count, target lengths, and match frequency differ. No performance conclusion is allowed.

- [Descriptive metrics CSV](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-stream0-metrics.csv): **700 bytes**, SHA-256 `230e1cce996c21d546846639f64356710976e1de75f1e4392381f0322983fc4e`

Only the screenshot and metrics CSV are published for this checkpoint. No focused trace, transfer destination, local target blob, captured output payload, game data, or private source link is present. `xpp-tool` remains **2.3.0** with **5 / 5** numeric round trips, and parent issue #24 remains open.

## 2026-08-22 — Parent issue #24 direct packed-input-to-final-byte checkpoint

This runtime research checkpoint advances open [issue #24](https://github.com/deucebucket/infamous-xpp-textures/issues/24). Two independent bounded output arms produced the same 560-byte result. Three final RSX array hashes already documented by the public tooling report appeared inside both copies at the same offsets. Private implementation history, focused traces, transfer destinations, and payloads are intentionally not linked or published here.

### RR — Really Readable rundown

#### What happened?

After the three packed inputs reached the bounded processing path, the same **560-byte** sequence-3 output appeared in two independent arms. The same three known final RSX arrays were contained at offsets **0**, **336**, and **340** in both outputs, producing **six exact match records**.

#### What does it mean?

This is the first direct byte-exact bridge from the packed-input boundary to **3 / 5** final arrays from the selected live draw. The two 212-byte views overlap by four bytes, matching their already proved stride-8 interleaved layout. Repetition across independent arms shows that this is a stable layout rather than a one-run coincidence.

#### Why is this not an HD, semantic, or injection result?

The 264-byte and 268-byte final arrays were not found intact. The run also did not independently prove that the observed output destination was later consumed by the selected draw. Exact bytes still do not assign position, normal, tangent, UV, joint, or weight meanings. Replacement and injection remain false.

#### What will the next test prove?

A separately bounded search will look for the two missing arrays. Range and timing correlation in the same run can then test whether the stable output reaches the selected draw, without publishing transfer destinations. Semantic labels remain null until the relationship is unique and repeatable.

### Exact public byte bridge

| Result | Bytes | Offset | SHA-256 |
|---|---:|---:|---|
| Stable full output | **560** | — | `037553b543866e268a9b183047557d50f5560ebc101f5b420ad0125cf0acf7be` |
| Contained final array 1 | **324** | **0** | `30b2bec0d2991e04a7e9b62bd178fda808e301d615bc8ea56d55bbd7e5289baf` |
| Contained final array 2 | **212** | **336** | `364d51ec28c50069380cfa206e72f18ac7b566d524a422bedea8da75d6da5bee` |
| Contained final array 3 | **212** | **340** | `be8f55005ccf8cf43051c77e4260a174e4681c6066802c204f74a78b039a14b1` |

The offset-336 and offset-340 arrays overlap by design. Both independent copies contained all three targets at these exact offsets.

### Current truth

| Class | Claim |
|---|---|
| **Proven** | Three known final RSX arrays sit intact inside the same stable 560-byte output after the packed-input boundary. |
| **Proven** | Full-output hash, internal offsets, and all three contained hashes repeated in two independent arms. |
| **Missing** | The 264-byte and 268-byte final arrays. |
| **Unproved** | Same-run output-to-draw consumption and all attribute semantics. |
| **False** | Export, replacement authorization, and injection. |

### Foreground reachability and descriptive metrics

![Controllable rooftop gameplay during the exact-output checkpoint](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-spu-output-gameplay.png)

Screenshot: **1,692,562 bytes**, SHA-256 `3584f3138c11e798b91fabe0c6c5ae7fbabe380570d4a3a28bb400f48d401161`. It proves foreground rooftop gameplay with Cole, Zeke, HUD, minimap, and tutorial prompt. It is reachability evidence, not an HD or replacement comparison.

| Metric | Ten-sample descriptive result |
|---|---:|
| Mean / median FPS | **13.373 / 13.440** |
| FPS range | **11.67–14.37** |
| Mean process CPU | **444.7%** |
| Mean RSS | **1,768,785.6 KiB** |
| Mean slowPPT | **14.689 W** |
| Mean coarse GPU busy | **70.0%**; three instantaneous 0% samples |

These values describe one diagnostic run. They are not a controlled performance comparison, speed improvement, or reliable GPU-occupancy average. The run shut down cleanly and left no emulator process.

- [Sanitized aggregate summary](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-spu-output-summary.txt): **2,485 bytes**, SHA-256 `f29f85dda916824a252b1fc081d300d0e403ef475917ce8f9a75ec578d965a8f`
- [Descriptive metrics CSV](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-spu-output-metrics.csv): **695 bytes**, SHA-256 `b4cccedf3e1c7b8feb1d3b6f12a59713bd006ef631ff88e1fca072da41ee2148`

No focused trace, transfer destination, local target blob, captured output payload, game data, or private source link is published. `xpp-tool` remains **2.3.0** with **5 / 5** numeric round trips; decoded semantics, export, and injection remain false.

## 2026-08-22 — xpp-tool 2.3.0 complete numeric vertex coverage

[Issue #26](https://github.com/deucebucket/infamous-xpp-textures/issues/26) is closed as completed through merged [PR #27](https://github.com/deucebucket/infamous-xpp-textures/pull/27). The feature commit is [`de1ab6c1df06c43f142079f360cf0855199bde66`](https://github.com/deucebucket/infamous-xpp-textures/commit/de1ab6c1df06c43f142079f360cf0855199bde66), and the merge is [`883add96623f408c7927a9e431274b417dcdd53d`](https://github.com/deucebucket/infamous-xpp-textures/commit/883add96623f408c7927a9e431274b417dcdd53d). The PR's [self-review](https://github.com/deucebucket/infamous-xpp-textures/pull/27#pullrequestreview-4999623502) found no blocking issue; the [completed-result comment](https://github.com/deucebucket/infamous-xpp-textures/issues/26#issuecomment-5379210712) records the local evidence. Parent issue #24 remains **open** for stream correlation and semantics.

### RR — Really Readable rundown

#### What happened?

The final two vertex tabs store three signed values inside one 32-bit `cmp32` word: 11 bits for X, 11 for Y, and 10 for Z. The tool now extracts and normalizes those values, derives W as 1, then reverses the process and proves the original word is recovered exactly for all 26 elements in both arrays.

#### What does it mean?

All five arrays used by this captured draw are now numerically readable and byte-rebuildable. Think of that as knowing how to open and reseal every numbered tab without changing its contents. It does not tell us whether a tab is a normal, tangent, position, texture coordinate, joint, or weight.

#### Why is the decoder trustworthy?

The bit positions, sign extension, scale, and derived W behavior are pinned to the maintained [RPCS3 RSX vertex-fetch implementation](https://github.com/RPCS3/rpcs3/blob/8fd2ae954d80d867fd2d58795848c77d1954574b/rpcs3/Emu/RSX/Program/GLSLSnippets/RSXProg/RSXVertexFetch.glsl). Re-encoding starts from the decoded floating-point values and must reproduce the exact original bytes and SHA-256. Malformed declared layouts fail closed.

#### What will the next test prove?

Parent issue #24 will compare the three compressed XPP streams with these complete live arrays while accounting for decompression, blend shapes, skinning, compression, and output. A numeric resemblance alone cannot skip those stages or authorize a semantic label.

### Current truth

| Class | Claim | Evidence |
|---|---|---|
| **Proven** | All five bound RSX arrays have exact numeric round trips; no numeric array is unsupported. | Five source/reconstruction checks, 48 tests, and two byte-identical schema-version-6 reports |
| **Proven** | Stream-zero binding remains exact. | SHA-256 `944f0eac05297fc4a7b1aa98d1a7fe82f6f70959d001e2c0c4890f5596badc97` |
| **Unknown** | Position, normal, tangent, UV, joint, and weight meanings, plus the three compressed-stream relationships. | Decoded semantics, export, and injection remain false; parent issue #24 remains open |

### Exact `cmp32` round trips

| Attribute | Elements | Component minima | Component maxima | Source/reconstruction SHA-256 |
|---|---:|---|---|---|
| `attr2` | 26 | `[-0.7890865810113834, -0.5273598437452315, -0.4433729056672872, 1]` | `[-0.6718955046235542, 0.5498214667195654, 0.5371257667775506, 1]` | `364d51ec28c50069380cfa206e72f18ac7b566d524a422bedea8da75d6da5bee` |
| `attr10` | 26 | `[-0.6338084047975097, -0.620136112552263, 0.3086031678212836, 1]` | `[0.727561265907773, -0.09375286111026337, 0.8515884884182257, 1]` | `be8f55005ccf8cf43051c77e4260a174e4681c6066802c204f74a78b039a14b1` |

`cmp32` is an RSX packed numeric format, often described here as `X11G11Z10`: the stored descriptor has one four-byte component, while decoding yields X, Y, Z, and derived W values. Numeric normalization is a storage rule; it is not evidence that either array is a surface normal.

### Local report and input boundary

The owned inputs are unchanged: retail `male_base_Zeke.xpp` SHA-256 `c8820fc932d637fb651f8f06c54bc5fa3ae77bfe06346f17fd2b97b1b54d190c`; visible-draw capture **90,269,201 bytes**, SHA-256 `6f250c7665ed1c351c3ad5315f732e6a0bb53a709b2f0d6201363628dcd74191`.

Two local schema-version-6 reports are each **24,794 bytes**, SHA-256 `f785908e727146e2430b79f3a20c432ced4fd60cbd434a5336183f983f9c7696`, and byte-identical. Numeric round trips: **5**; unsupported numeric arrays: **0**; complete numeric coverage: `true`.

The report still records stream-zero reconstruction `true` with SHA-256 `944f0eac05297fc4a7b1aa98d1a7fe82f6f70959d001e2c0c4890f5596badc97`; decoded semantics `false`; export `false`; injection `false`; serialized payload bytes `false`. XPP data, capture bytes, raw words, per-vertex values, and generated reports remain outside Git.

No screenshot is added. A rendered image cannot prove numeric decoding or exact word reconstruction; hashes and reproducible reports are the relevant evidence.

### Release checks and decision

- Package: `xpp-tool` **2.3.0**; report schema **version 6**
- Verification: **48 tests passed**, including signed 11/11/10 boundary reconstruction and malformed-layout rejection
- Additional checks: `compileall` and diff-check passed
- Repository automation: no CI workflow is configured, so no CI run is claimed
- Decision: accept complete numeric format coverage, keep semantic/export/injection gates false, and leave parent issue #24 open

## 2026-08-22 — xpp-tool 2.2.0 stream-zero checkpoint

[PR #25](https://github.com/deucebucket/infamous-xpp-textures/pull/25) is merged at [`c7f6ebe5308096e824ab663a80b2a2684922412e`](https://github.com/deucebucket/infamous-xpp-textures/commit/c7f6ebe5308096e824ab663a80b2a2684922412e). The feature commit is [`eb3d9e952da77c3408ae00b0aef6310b0aed8f2d`](https://github.com/deucebucket/infamous-xpp-textures/commit/eb3d9e952da77c3408ae00b0aef6310b0aed8f2d), followed by hardening commit [`dc8ea4e9b0e444fce04a640f17523abd25ee36d9`](https://github.com/deucebucket/infamous-xpp-textures/commit/dc8ea4e9b0e444fce04a640f17523abd25ee36d9). The PR's [self-review](https://github.com/deucebucket/infamous-xpp-textures/pull/25#pullrequestreview-4999594529) found no blocking issue. [Issue #24](https://github.com/deucebucket/infamous-xpp-textures/issues/24) remains **open** because only stream zero is bound; the [checkpoint comment](https://github.com/deucebucket/infamous-xpp-textures/issues/24#issuecomment-5379165730) preserves that boundary.

### RR — Really Readable rundown

#### What happened?

The tool tested two structurally possible ways to join supported RSX arrays into the retail XPP record. Exactly one worked: take four bytes from `attr3`, then six bytes from `attr9`, and repeat that ten-byte splice for all 26 vertices. The result matches the full retail stream byte-for-byte.

#### What does it mean?

We now know how one packed XPP page reaches the GPU arrays for this draw. A **stream** is a repeated per-vertex byte record inside the XPP; an RSX **attribute** is one GPU-facing view of part of that record. The connection is exact, but the bytes still have no proven artistic or skeletal names.

#### Why is this proof strong but incomplete?

The accepted layout covers the whole 260-byte stream without gaps or overlaps, stays inside the matched geometry heap, and is the only exact candidate. All 26 records are distinct and the source uses 43 distinct byte values, so a constant or low-information coincidence cannot satisfy the gate. The two `cmp32` arrays and the remaining compressed XPP streams are still unsolved.

#### What will the next test prove?

An exact `cmp32` decoder for the observed `X11G11Z10` packing can reconstruct the remaining arrays without guessing. After that, a stage-aware comparison can test how the other packed streams relate to post-processing RSX output while keeping every semantic field null until it is uniquely proved.

### Current truth

| Class | Claim | Evidence |
|---|---|---|
| **Proven** | XPP stream zero is reconstructed exactly from `attr3` and `attr9` for this captured draw. | One unique exact layout, complete 26-record coverage, matching source/reconstruction SHA-256 |
| **Inference** | The other three compressed streams may not byte-match the post-skin RSX arrays directly because the documented pipeline can transform vertex data before output. | The official Edge stage order includes vertex decompression, blend shapes, skinning, compression, and output; the specific inFAMOUS mapping is not yet proved |
| **Unknown** | Position, normal, UV, joint, and weight meanings; the two `cmp32` arrays; and the remaining stream correlations. | Semantic gates remain false and issue #24 stays open |

### Exact stream-zero evidence

| Property | Result |
|---|---|
| XPP stream | Index **0**, offset **875,632** |
| Record shape | **26 records**, stride **10**, **260 compared bytes** |
| Structural search | **2 candidate layouts**, **1 exact match** |
| Discrimination | **26 distinct records**, **43 distinct byte values** |
| Bytes 0–3 | `attr3`, `unorm8 × 4`, four bytes |
| Bytes 4–9 | `attr9`, `float16 × 3`, six bytes |
| XPP SHA-256 | `944f0eac05297fc4a7b1aa98d1a7fe82f6f70959d001e2c0c4890f5596badc97` |
| Reconstruction SHA-256 | `944f0eac05297fc4a7b1aa98d1a7fe82f6f70959d001e2c0c4890f5596badc97` |

The report gates are: stream-zero byte binding `true`; stream-zero numeric reconstruction `true`; semantic `null`; decoded semantics `false`; export `false`; injection `false`; serialized payload bytes `false`.

### Local report and input boundary

The owned inputs are the same exact pair used for the 2.1.0 checkpoint: retail `male_base_Zeke.xpp` SHA-256 `c8820fc932d637fb651f8f06c54bc5fa3ae77bfe06346f17fd2b97b1b54d190c`; visible-draw capture **90,269,201 bytes**, SHA-256 `6f250c7665ed1c351c3ad5315f732e6a0bb53a709b2f0d6201363628dcd74191`.

Two local schema-version-5 reports are each **23,194 bytes**, SHA-256 `bf258396705d0c8c674968fdea72b2d28f5391cb883b9ca4a4c7cb05a95c1f29`, and byte-identical. The XPP, capture, payload bytes, per-vertex values, and generated reports remain outside Git.

No screenshot is added for this checkpoint. A rendered image cannot prove byte identity; the exact source/reconstruction hashes are the relevant evidence.

### Why direct compressed-stream equality is not required

The official [PLAYSTATION Edge GDC presentation](https://www.jonolick.com/uploads/7/9/2/1/7921194/gdc_edge_07_final.pdf) documents an SPU geometry pipeline with vertex decompression, blend shapes, skinning, triangle culling, compression, and output. **Inference:** because those stages can transform vertex values, the three compressed XPP streams do not necessarily byte-match the later RSX arrays. This reference supports a stage-aware test design; it does not prove the specific inFAMOUS mapping.

### Release checks and decision

- Package: `xpp-tool` **2.2.0**; report schema **version 5**
- Verification: **47 tests passed**, including unique-positive, low-information rejection, and ambiguous-layout rejection
- Additional checks: `compileall` and diff-check passed
- Repository automation: no CI workflow is configured, so no CI run is claimed
- Decision: merge the fail-closed stream-zero checkpoint, keep issue #24 open, and retain all semantic/export/injection gates

## 2026-08-22 — xpp-tool 2.1.0 numeric vertex round trips

[Issue #22](https://github.com/deucebucket/infamous-xpp-textures/issues/22) is closed as completed through merged [PR #23](https://github.com/deucebucket/infamous-xpp-textures/pull/23). The feature source is [`77426966444f5c0cc907fc5e7443e4ead2fbbb1a`](https://github.com/deucebucket/infamous-xpp-textures/commit/77426966444f5c0cc907fc5e7443e4ead2fbbb1a) and the merge is [`3d589cc361ab293b2363f4e7f86f915a0b0a6541`](https://github.com/deucebucket/infamous-xpp-textures/commit/3d589cc361ab293b2363f4e7f86f915a0b0a6541). The PR was [self-reviewed](https://github.com/deucebucket/infamous-xpp-textures/pull/23#pullrequestreview-4999528746) before merge; the [completed-result comment](https://github.com/deucebucket/infamous-xpp-textures/issues/22#issuecomment-5379095348) records the same evidence boundary.

### RR — Really Readable rundown

#### What happened?

The tool read three known numeric formats from the exact raw vertex-array regions attached to the visible Zeke draw. It then wrote those values back into their original layouts and proved the selected bytes were unchanged. Running the report twice produced byte-identical output.

#### What does it mean?

The `float32`, `float16`, and `unorm8` readers understand their numeric storage correctly for this evidence. A **round trip** means bytes were decoded to numbers and then encoded back to exactly the same bytes. It does not identify the artistic or skeletal role of those numbers.

#### Why is the result still partial?

An RSX **descriptor** says how the GPU reads components, strides, and locations; it does not say “position,” “normal,” “UV,” or “weight.” Two remaining arrays use `cmp32`, whose packed meaning has not been proved. Those formats stop with an explicit unsupported result instead of producing guessed values.

#### What will the next test prove?

The next gate compares the decoded arrays mathematically with the three packed vertex streams inside the retail XPP. A strong correlation would connect a live RSX array to its package source. `attr0` is the first candidate, but `semantic` remains null until that evidence exists.

### Exact supported round trips

| Attribute | Numeric layout | Elements | Decoded range | Selected-byte SHA-256 | Result |
|---|---|---:|---|---|---|
| `attr0` | `float32 × 3`, stride 12 | 26 | min `[-14675.84765625, -6462.14111328125, 2394.948486328125]`; max `[-14666.8564453125, -6451.21826171875, 2426.977294921875]` | `30b2bec0d2991e04a7e9b62bd178fda808e301d615bc8ea56d55bbd7e5289baf` | Exact numeric round trip |
| `attr3` | `unorm8 × 4`, stride 10 | 26 | all four components have min and max `1.0` | `789fe6c7b4c9fddc6c67ae9a59fbe5cdaa67b1b25099ff57f6509b5b677180b6` | Exact numeric round trip |
| `attr9` | `float16 × 3`, stride 10 | 26 | min `[0.217041015625, 0.01409912109375, -1.0]`; max `[0.98974609375, 0.619140625, -1.0]` | `1de411455ee5dd3952020209beb5ee5a391eeee2433e18cd8ca5bb4e78ee252f` | Exact numeric round trip |
| `attr2` | `cmp32 × 1`, stride 8 | 26 | Not decoded | — | Unsupported; fail closed |
| `attr10` | `cmp32 × 1`, stride 8 | 26 | Not decoded | — | Unsupported; fail closed |

These hashes identify the exact selected source bytes. A matching round trip proves that the supported reader and writer preserve those bytes; it does **not** assign a model semantic to the array.

### Local evidence and report boundary

| Evidence | Exact result |
|---|---|
| Retail `male_base_Zeke.xpp` | SHA-256 `c8820fc932d637fb651f8f06c54bc5fa3ae77bfe06346f17fd2b97b1b54d190c` |
| Visible-draw capture | **90,269,201 bytes**; SHA-256 `6f250c7665ed1c351c3ad5315f732e6a0bb53a709b2f0d6201363628dcd74191` |
| First local report | **21,588 bytes**; SHA-256 `bb9cf4664f61cd33917914ca8d3f43158349118ea84180cbecbbb0885b5d6de5` |
| Second local report | **21,588 bytes**; same SHA-256; byte-identical to the first report |

The report flags are: partial numeric proof `true`; complete numeric proof `false`; decoded semantics `false`; export `false`; injection `false`; serialized payload bytes `false`. The capture, reports, and game data remain outside Git.

No screenshot is added for this milestone. A rendered frame cannot prove a byte-exact numeric reader; the preceding rooftop screenshot documents the earlier visible-draw positive control only.

### Release checks and decision

- Package: `xpp-tool` **2.1.0**
- Automated tests: **45 passed**
- Additional checks: `compileall` and diff-check passed
- Repository automation: no CI workflow is configured, so no CI run is claimed
- Decision: retain the supported numeric readers and exact round-trip checks; keep `cmp32`, semantic labels, export, and injection fail-closed

## 2026-08-21 — Visible Zeke draw and raw RSX vertex bindings

### RR — Really Readable rundown

#### What happened?

`xpp-tool` 1.9.0 found Zeke's exact retail triangle list in a manual capture and tied it to replay command **47,555**, the draw boundary that consumed it. Version 2.0.0 replayed the relevant RSX register state and matched all five active raw vertex attributes to captured memory blocks by format, address, stride, and exact extent.

#### What does it mean?

The report now proves “this known retail topology was attached to this visible frame's draw” and “these five raw buffers supplied that draw.” It still says `decoded_vertex_semantics_proved: false`; no buffer is labeled as position, normal, UV, joint, or weight data.

#### Why are the automatic and manual captures different?

The automatic trigger fires after the host texture replacement is selected and uploaded, not after Zeke becomes visible. Its frame contained no exact Zeke topology match. The manual positive control was captured with Zeke visibly seated beside Cole and did contain the match. This is why load/upload is evidence of availability, not evidence of a visible draw.

#### What will the next test prove?

Decode each bound attribute's numeric values, compare its range and structure against the known 26-vertex retail record, and prove a decode/encode round trip. Only that can assign model semantics safely.

### Negative and positive controls

| Capture | Visible state | Exact Zeke topology matches | Supported conclusion |
|---|---|---:|---|
| One-shot automatic capture after replacement | Zeke not visible in captured frame | **0** | Replacement loaded/uploaded and a normal frame capture completed; no visible-Zeke draw proved |
| Manual rooftop capture | Zeke visibly seated beside Cole | **1** | Exact retail topology, consuming draw, and five raw vertex bindings proved for the visible frame |

![Positive control: Zeke visibly seated beside Cole](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260821-zeke-visible-rsx-draw.png)

Screenshot: **1,695,520 bytes**, SHA-256 `96c02d98a71dbf7d2c3d57e7386c5fa439e06165bafaf376dcd6318d9439fa4e`. It proves the scene composition used for the positive control; the capture reports provide the exact structural bindings.

### xpp-tool 1.9.0 — exact topology-to-draw binding

[PR #19](https://github.com/deucebucket/infamous-xpp-textures/pull/19) merged at [`6d7c1464dd0648714d35941f59afe9cff68838ea`](https://github.com/deucebucket/infamous-xpp-textures/commit/6d7c1464dd0648714d35941f59afe9cff68838ea), closing [issue #18](https://github.com/deucebucket/infamous-xpp-textures/issues/18).

- XPP topology record offset: `0x82fa8`
- Topology: **24 triangles**, **26 descriptor-local vertices**
- Exact index block: location **0**, live offset `0x00850400`, **144 bytes**
- Index SHA-256: `d175b90f5f9eaf53fb68f52ba7159f3dbe1f671cfaa3cb11ecacb29b91f20e4f`
- Consuming replay command: **47,555**
- Method word: `0x00041808`; method offset `0x1808` / `NV4097_SET_BEGIN_END`; value `0`
- Bound draw memory: one exact-index block plus **13 unclassified siblings**
- Report status: `exact-index-draw-binding`; payload bytes serialized: `false`
- Verification: targeted Ruff format/lint, `compileall`, **42 tests**, and diff-check passed

The local 11,721-byte report has SHA-256 `73403d0ea79fa85d78d1808c69293dd49271f90e21043b1b92fc6a6bc420dd7d`. The report is summarized here but not published.

### xpp-tool 2.0.0 — structural RSX vertex descriptors

[PR #21](https://github.com/deucebucket/infamous-xpp-textures/pull/21) merged at [`6c57a38228d2d9cd870aeb8bf3775b78b52f2ae4`](https://github.com/deucebucket/infamous-xpp-textures/commit/6c57a38228d2d9cd870aeb8bf3775b78b52f2ae4), closing [issue #20](https://github.com/deucebucket/infamous-xpp-textures/issues/20).

| Raw attribute | Captured descriptor | Location / live offset | Exact extent |
|---|---|---|---:|
| `attr0` | `float32 × 3`, stride 12 | loc0 / `0x00850490` | 324 bytes |
| `attr2` | `cmp32 × 1`, stride 8 | loc0 / `0x008505e0` | 212 bytes |
| `attr3` | `unorm8 × 4`, stride 10 | loc1 / `0x06c96070` | 264 bytes |
| `attr9` | `float16 × 3`, stride 10 | loc1 / `0x06c96074` | 268 bytes |
| `attr10` | `cmp32 × 1`, stride 8 | loc0 / `0x008505e4` | 212 bytes |

The draw used primitive value `5`, **72 u16 indices**, and index span `0..25`; all five structural bindings are complete. The 17,731-byte local report has SHA-256 `f0e5cecb0d9a4073b5d7ae7a86bbb2be79fdd4e58146a5cadb89ea131130b2a6`. Targeted Ruff, `compileall`, **43 tests**, real-capture reproduction, and diff-check passed.

These are raw RSX descriptors, not semantic labels. The report intentionally keeps every `semantic` value null and states `decoded_vertex_semantics_proved: false`.

### Evidence boundary

No RRC capture, captured memory payload, game archive, model file, or raw report is published. The reports serialize sizes, hashes, register-derived descriptors, and bindings only; the screenshot is the sole new public asset.

## One-record Zeke host replacement — live acceptance

- Date: 2026-08-21
- Selected descriptor: `male_base_Zeke.xpp` index **1**
- Runtime source SHA-256: `3fb4415a866040c3ae3c7141aae6bd0efdfb13567e23d6d69486b0e16f23a42d`
- Live RSX address: `0xce6c9300`
- Source runtime shape: **256×256 BC1, 7 mips, 43,688 bytes**
- Candidate SHA-256: `053faf659a4495397146254c5feec6a3078c408f226e6c3e7aa47fe00593a430`
- Candidate runtime shape: **512×512 BC1, 8 mips, 174,760 bytes, 1,024-byte pitch**
- Result: Zeke rendered; scene advanced; pause/unpause passed; Cole movement passed

![Zeke live during the accepted host replacement](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260821-host-replacement-zeke-live.jpg)

Zeke screenshot: **106,977 bytes**, SHA-256 `22fa6d4beef5a47bd0426a87a1ca551f7a16cee2680625013f5e8535513ede96`

![Accepted host replacement in rooftop gameplay](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260821-host-replacement-gameplay.jpg)

Gameplay screenshot: **138,532 bytes**, SHA-256 `a45615e973fcf0cd84195f423278ab36caba5d25931917befdaf6c99d087fd36`

![Controlled Cole movement after the accepted replacement](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260821-host-replacement-controlled-gameplay.jpg)

Controlled-gameplay screenshot: **109,421 bytes**, SHA-256 `827c8f0e28f9290e24a7697c2423a292b4d82010343fb2c4c0ef676071516dcd`

The screenshots prove Zeke rendering, scene reachability, and interaction. The exact log proves the source-to-candidate mapping. A single changed descriptor may not create a dramatic screenshot difference, so these are not subjective before/after quality claims.

### Six-sample accepted-run metrics

| Metric | Result |
|---|---:|
| FPS samples | `26.95, 26.74, 26.30, 27.46, 26.60, 26.04` |
| Mean FPS | **26.682** |
| Median FPS | **26.670** |
| RSS | **1,797,856–1,797,900 KiB** |
| GPU busy | **96–100%**, coarse sysfs samples |
| Audio | RPCS3 PipeWire active, 48 kHz stereo |

- [Metrics CSV](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260821-host-replacement-metrics.csv): **344 bytes**, SHA-256 `fcb3c660fa2bc4d1bda2b8d56b7ea3d9a98eb20df349a389ec75c7bdb406f6f3`
- [Accepted focused RPCS3 log](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260821-host-replacement-accepted.log.gz): **352,281 bytes**, SHA-256 `679e3aad88085871ba3462d2ef1d73bf84a2695460c458b45d8e7a5645d7c595`

The GPU values are coarse sysfs samples, not precision utilization telemetry. These short numbers are diagnostic evidence for the accepted run, not a retail performance comparison.

The first host upload attempt matched this source and created the 512×512 image, but a host pointer was incorrectly sent through a PS3-mapped zero-copy path and froze the RSX thread at emulator time 2:18. The corrected runtime explicitly stages host-resident bytes through the Vulkan upload heap. The implementation history is preserved in the private fork; no failed raw log or game payload is published here.

Proof checkpoints: [issue #11 completion comment](https://github.com/deucebucket/infamous-xpp-textures/issues/11#issuecomment-5369235109) and [issue #12 runtime-bundle comment](https://github.com/deucebucket/infamous-xpp-textures/issues/12#issuecomment-5369234942).

### RR — Really Readable rundown

- **What happened:** the exact candidate payload appeared at the exact retail upload point, then Zeke and the controllable scene continued rendering.
- **What it means:** this descriptor is both structurally valid and runtime-proven in the target scene.
- **Why:** the log carries the exact source/candidate hashes and shapes; screenshots and input proof establish that the surrounding game remained alive.
- **What the next test proves:** adding a few more scene-proven records will reveal whether the one-record success scales and which visible surfaces each descriptor changes.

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

## Merged xpp-tool 1.6.0 host-replacement bundles

[Issue #12](https://github.com/deucebucket/infamous-xpp-textures/issues/12) is closed through merged [PR #13](https://github.com/deucebucket/infamous-xpp-textures/pull/13), merge commit [`6cf0129e7cb7a0c804c357fbcd6b5799d4d7f6ca`](https://github.com/deucebucket/infamous-xpp-textures/commit/6cf0129e7cb7a0c804c357fbcd6b5799d4d7f6ca). The source commit is [`dffbe108b228e99a5ab9cc13872976ccd81f1344`](https://github.com/deucebucket/infamous-xpp-textures/commit/dffbe108b228e99a5ab9cc13872976ccd81f1344).

### RR — Really Readable rundown

- **What happened:** `runtime-bundle` now compares a retail XPP with a candidate XPP, selects explicit descriptor indices, derives each GPU-visible BCn mip prefix, and atomically emits a TSV manifest with basename payload files.
- **What it means:** every runtime record binds one exact retail upload to one exact candidate. The emulator does not need to guess which package record or file is intended.
- **Why:** strict source/candidate comparison verifies descriptor compatibility; each row records source and candidate dimensions, runtime mips, bytes, format, pitch, full SHA-256, and payload basename. Duplicate runtime identities are refused, every payload is hashed, and staging prevents half-published bundles.
- **What the next test proves:** a controlled multi-record bundle can reuse these guarantees while testing runtime scale and identifying the visible texture content associated with each descriptor.

Example one-record bundle:

```console
xpp-tool runtime-bundle \
  --retail ./retail/male_base_Zeke.xpp \
  --candidate ./candidates/male_base_Zeke.xpp \
  --index 1 \
  --outdir ./host-replacements/zeke-index1
```

The post-merge `.venv` suite passes **30 / 30 game-data-free tests**. The local accepted bundle has these exact fingerprints:

| Artifact | SHA-256 |
|---|---|
| TSV replacement manifest | `cbe824d8564df398fa3387b99aec485a03b8091697187c2d31cead41eabf71a3` |
| `bundle.json` | `7a7c0d7bd0eca56e743f92a3ce59f10edb03e46be043ddd25d3fdb5c1d550a69` |
| Descriptor-1 candidate payload | `053faf659a4495397146254c5feec6a3078c408f226e6c3e7aa47fe00593a430` |

The bundle remains local. No game archive, transformed texture, generated manifest, `bundle.json`, or payload is committed or distributed. Runtime acceptance is recorded in [issue #12 comment `5369234942`](https://github.com/deucebucket/infamous-xpp-textures/issues/12#issuecomment-5369234942).

## Zeke commonality and completed runtime-proven canary

- Retail `male_base_Zeke.xpp`: **31 descriptors**
- Focused rooftop trace: **30 unique exact retail-Zeke matches**
- Enhanced 1×: structurally valid; changes encoded payloads for the same **22 / 31 descriptors**
- True 2×: structurally valid; changes the same **22 / 31 descriptors** and adds **7,806,976 texture-chain bytes**
- Old 4× file: rejected; descriptor 1 has **11 explicit mips versus 9 embedded mips**
- Completed gate: [issue #11 and live proof comment](https://github.com/deucebucket/infamous-xpp-textures/issues/11#issuecomment-5369235109)

The invalid old 4× file demonstrates the validator's benefit: a stale embedded mip count is caught before the package reaches a PSARC or runtime test.

### RR — Really Readable rundown

- **What happened:** Zeke supplied 30 exact rooftop identities; descriptor 1 was bundled, matched, replaced, and accepted in controlled gameplay. Both valid enhancement families change the same 22 descriptor payloads. The old 4× artifact fails metadata consistency before launch.
- **What it means:** the bounded one-record canary is complete. Zeke proved the full chain from strict package validation through exact candidate upload and a live scene.
- **Why:** a **descriptor** is the texture's instruction record. Its two mip-count fields, dimensions, format, heap range, and encoded bytes must agree. Runtime matching then answers the separate question of whether the scene actually reached those bytes.
- **What the next test proves:** controlled multi-record widening shows whether the same strict mapping remains stable at scale and helps identify each descriptor's visible content.

## 2026-08-21 — xpp-tool 1.7.0 rigged-character compatibility reports merged

[Issue #14](https://github.com/deucebucket/infamous-xpp-textures/issues/14) is closed through merged [PR #15](https://github.com/deucebucket/infamous-xpp-textures/pull/15), merge commit [`381bf07e0c868600b5275c95a53d911c97a09e32`](https://github.com/deucebucket/infamous-xpp-textures/commit/381bf07e0c868600b5275c95a53d911c97a09e32). The source commit is [`a41b7b70e6533a4cea2ac13f83d323afd294f1b6`](https://github.com/deucebucket/infamous-xpp-textures/commit/a41b7b70e6533a4cea2ac13f83d323afd294f1b6). This completes the bounded report phase of [issue #9](https://github.com/deucebucket/infamous-xpp-textures/issues/9#issuecomment-5369466475); issue #9 remains open for decoded semantics, conversion, round-trip proof, and controlled runtime validation.

### RR — Really Readable rundown

- **What happened:** `character-report` can inventory the proven topology of a retail inFAMOUS skinned XPP and validate the container, shapes, skin instances, and bone references of an owned Fallout 4/76 NIF. It produces the same sorted JSON report for the same inputs.
- **What it means:** there is now a reproducible checklist showing what both model formats prove and what still blocks conversion. The command deliberately returns `injection_authorized=false`; it does not build an injectable character.
- **Why:** **NIF** is Bethesda's model container, **glTF** is the neutral interchange format planned between source and target, and the retail **XPP template** owns inFAMOUS-specific pointers, streams, materials, skeleton bindings, wrappers, and fixups. A safe importer must translate meaning across all three, not merely copy triangles.
- **What the next test proves:** stage-aware correlation can extend the proven stream-zero relationship to the three compressed streams without assuming pre-skin bytes equal post-skin output.

### Real owner-corpus evidence — hashes and counts only

No owner asset, generated report, or report fragment is committed or attached to this wiki.

| Local input or result | Evidence |
|---|---|
| Retail `male_base_Zeke.xpp` | SHA-256 `c8820fc932d637fb651f8f06c54bc5fa3ae77bfe06346f17fd2b97b1b54d190c`; **16/16 topology contracts**, **10,143 triangles**, **7,453 descriptor-local vertices**, **48 packed streams** |
| Owned Fallout 76 Wanamingo NIF | SHA-256 `cf9e3dc4d31f176ed6669fa9f5c4ae7ea675ef00a8bf5ff050158bc6670fbffa`; **97 blocks**, **2 shapes / skin instances**, **84 unique referenced bones** |
| Deterministic compatibility report | **49,584 bytes**; SHA-256 `11c12d7d49985a9b83f8fc093ae89af8649764b79e449e93407e0343de804720`; two independent runs byte-identical |

A **topology contract** connects a recognized geometry record to validated triangle indices, descriptor-local vertex counts, and the byte extents of its packed streams. It proves those structures are internally consistent; it does not yet name the numeric meaning of every stream.

### Six blockers kept fail-closed

The real comparison contains exactly these unresolved gates:

1. Target stream-zero numeric reconstruction is not proved.
2. Target packed-stream position, normal, UV, and weight semantics are not proved.
3. Target mesh-local joint palette and per-vertex skin weights are not proved.
4. Target hierarchy binding and inverse-bind direction are not revalidated here.
5. Target material, wrapper, LOD, and runtime-visibility ownership are not proved.
6. No deterministic external-bone-to-target-joint mapping is proved.

Because animation-critical meaning is still missing, the report status is `blocked-unproved-target-semantics` and `injection_authorized=false`. This is an enforced safety boundary, not a packaging error.

### Intended conversion chain

1. Validate the owned external NIF.
2. Normalize the rig and mesh as skinned glTF 2.0.
3. Map the normalized data onto a preserved retail inFAMOUS character XPP template.
4. Rebuild target streams, pointers, chunks, fixups, materials, and wrapper ownership.
5. Prove a strict semantic export/import round trip.
6. Validate animation, visibility, and bounds in a controlled runtime scene.

The immediate next gate is narrower than conversion: correlate the three compressed streams with the now-complete RSX numeric arrays while accounting for the documented decompression, blend-shape, skinning, compression, and output stages. Every semantic label remains null. Palette, weight, hierarchy, and material mapping remain later gates.

### Tool release proof

- Package: `xpp-tool` **1.7.0**
- Automated suite: **36 passing tests**
- Additional checks: targeted Ruff, `compileall`, and diff-check all pass
- Tracking: [issue #9 phase comment](https://github.com/deucebucket/infamous-xpp-textures/issues/9#issuecomment-5369466475), [closed issue #14](https://github.com/deucebucket/infamous-xpp-textures/issues/14), [merged PR #15](https://github.com/deucebucket/infamous-xpp-textures/pull/15)
- Data policy: no game data, owned NIF, or generated compatibility report is committed

## Tooling proof

Current package version: `2.6.0`; cross-build-rebase merge: [`cde6fe486c015f72607d5831991a8e8f5c15e02a`](https://github.com/deucebucket/infamous-xpp-textures/commit/cde6fe486c015f72607d5831991a8e8f5c15e02a)

| Check | Result |
|---|---:|
| Automated tests | **74 passed**; focused rebase suite **11 passed** |
| Current rebase checks | **edited and zero-change proofs, full-profile audit, compileall, diff-check, boundary scan, and fresh wheel build passed** |
| Visible topology draw binding | **1 exact record / 1 draw / 5 raw attributes structurally bound** |
| Supported numeric round trips | **5 / 5 raw attributes exact**; unsupported numeric arrays **0**; coverage complete `true` |
| Packed-stream binding | **Stream zero: 26 / 26 records, 260 / 260 bytes, one unique exact layout** |
| Retail source packages processed | **204** |
| Retained derived outputs checked | **408** (204 1× + 204 2×) |
| Retained derived outputs byte-identical | **408 / 408** |
| Decompressed entries in a real rebuilt install PSARC | **493 / 493 byte-identical** to the retained comparison archive |
| Zero-replacement runtime control | Opening comic reached |
| Safe enhanced-1× runtime control | Controllable rooftop gameplay reached |

[PR #2](https://github.com/deucebucket/infamous-xpp-textures/pull/2) merged the payload-relative writer correction, lossless scale derivation, selective profile controls, PSARC rebuilding, and tests. [Issue #1](https://github.com/deucebucket/infamous-xpp-textures/issues/1) closed the structural tool contract. [PR #5](https://github.com/deucebucket/infamous-xpp-textures/pull/5) then merged the audited two-archive profile workflow and closed [issue #4](https://github.com/deucebucket/infamous-xpp-textures/issues/4). [PR #7](https://github.com/deucebucket/infamous-xpp-textures/pull/7) merged strict preflight, JSON reporting, and observed startup-bound policy, closing [issue #6](https://github.com/deucebucket/infamous-xpp-textures/issues/6). [PR #10](https://github.com/deucebucket/infamous-xpp-textures/pull/10) merged deterministic runtime identities and BCn mip-prefix allowlists, closing [issue #8](https://github.com/deucebucket/infamous-xpp-textures/issues/8). [PR #13](https://github.com/deucebucket/infamous-xpp-textures/pull/13) merged strict atomic host-replacement bundles, closing [issue #12](https://github.com/deucebucket/infamous-xpp-textures/issues/12). [PR #15](https://github.com/deucebucket/infamous-xpp-textures/pull/15) merged deterministic fail-closed character compatibility reports, closing [issue #14](https://github.com/deucebucket/infamous-xpp-textures/issues/14) and advancing [issue #9](https://github.com/deucebucket/infamous-xpp-textures/issues/9). [PR #19](https://github.com/deucebucket/infamous-xpp-textures/pull/19) bound exact retail topology to a captured draw, closing [issue #18](https://github.com/deucebucket/infamous-xpp-textures/issues/18). [PR #21](https://github.com/deucebucket/infamous-xpp-textures/pull/21) bound raw RSX vertex descriptors to that draw, closing [issue #20](https://github.com/deucebucket/infamous-xpp-textures/issues/20). [PR #23](https://github.com/deucebucket/infamous-xpp-textures/pull/23) merged exact numeric round trips for the three initially supported descriptor formats, closing [issue #22](https://github.com/deucebucket/infamous-xpp-textures/issues/22). [PR #25](https://github.com/deucebucket/infamous-xpp-textures/pull/25) merged the unique stream-zero reconstruction checkpoint. [PR #27](https://github.com/deucebucket/infamous-xpp-textures/pull/27) completed numeric coverage by adding exact `cmp32` round trips, closing [issue #26](https://github.com/deucebucket/infamous-xpp-textures/issues/26); [issue #24](https://github.com/deucebucket/infamous-xpp-textures/issues/24) remains open for stage-aware correlation and semantics. [PR #29](https://github.com/deucebucket/infamous-xpp-textures/pull/29) added the fail-closed two-profile oracle and closed [issue #28](https://github.com/deucebucket/infamous-xpp-textures/issues/28); direct cross-build package transfer remains unauthorized. The format findings were also merged into the separate decomp documentation through [PR #597](https://github.com/deucebucket/infamous-decomp/pull/597), closing [issue #576](https://github.com/deucebucket/infamous-decomp/issues/576).

### RR — Really Readable rundown

- **What happened:** automated tests, archive audits, runtime identities, capture controls, topology binding, descriptor binding, all five numeric round trips, and one complete XPP stream reconstruction now cover distinct layers from package bytes to GPU arrays.
- **What it means:** every live array is readable and one source-to-runtime byte layout is proved, but “decoded exactly” and “identified as a model semantic” remain separate claims.
- **Why:** exact hashes close the storage-format questions. The documented pipeline stages show why the remaining compressed inputs need transformation-aware comparison rather than simple byte equality.
- **What the next test proves:** stage-aware correlation can extend the byte mapping while keeping conversion unauthorized until semantics are uniquely supported.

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
| Packed Zeke 2× | 305,465,051 | 687,134,369 | Enlarged guest package stalls after opening | Rejected guest-resident profile |
| **Host Zeke descriptor 1 true 2×** | **Retail guest archives** | **Retail guest archives** | **Exact 256×256 source mapped to 512×512 host image; controllable gameplay** | **Accepted one-record host canary** |
| Global 2× corpus | package set retained | package set retained | Exceeds practical resident budget | Research artifact only |

Archive byte size is not a direct measure of resident texture memory because compression differs. Runtime boundary tests determine whether a profile is accepted.

### RR — Really Readable rundown

- **What happened:** the matrix now separates guest-packed profiles from the accepted host replacement. Enlarging Zeke inside the guest archive stalled; keeping the guest retail-sized and replacing one exact host upload passed.
- **What it means:** safe 1× remains the packed control, A21 results remain startup-scoped, and Zeke descriptor 1 is now genuinely scene-proven through the host path.
- **Why:** compressed PSARC size, guest-resident memory, runtime source identity, and host candidate allocation are different layers. The host path changes only the last layer.
- **What the next test proves:** a small host bundle tests whether the accepted one-record result scales without reintroducing guest allocation pressure.

### Revised true-2× conclusion

The controlled sequence—retail, zero repack, packed Zeke 2×, previous hybrid, safe 1×, Genesis2x, `a21one2x`, A21x42, A21x21, the focused observer run, and the host Zeke canary—separates format acceptance, guest startup allocation/load behavior, exact scene use, and host substitution. Packed true 2× can still exceed guest constraints. The accepted host canary avoids that specific pressure by keeping retail guest dimensions while allocating the larger image on the host. Promoted A21 descriptor 19 remains unobserved in the focused rooftop trace.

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

- **What happened:** Zeke descriptor 1 passed strict bundle generation, exact live replacement, rendering, pause/unpause, and controlled movement.
- **What it means:** the one-record gate is complete. The next work is controlled widening and identifying what each descriptor visibly controls.
- **Why:** small batches isolate lookup, upload, host-memory, cache-lifetime, and content failures while preserving a known-good fallback.
- **What the next test proves:** candidate hits for several scene-proven records plus longer traversal show whether the host path remains stable at the first useful scale.

1. Preserve `safe` as the known-good enhanced-1× profile and keep the separate retail launcher protected.
2. Pause count-only A21 bisection as recorded in [issue #3](https://github.com/deucebucket/infamous-xpp-textures/issues/3#issuecomment-5368928300).
3. Keep [issue #11](https://github.com/deucebucket/infamous-xpp-textures/issues/11#issuecomment-5369235109) closed as the proven one-record control.
4. Identify descriptor 1's visible content and select a few additional changed Zeke descriptors whose retail mip-prefix hashes are already observed on the rooftop.
5. Generate a strict multi-record bundle with `runtime-bundle`; do not commit or distribute its game-derived manifest, metadata, or payloads.
6. Require exact candidate log matches, foreground screenshots, longer traversal, pause/unpause, controlled movement, focused metrics, and a clean fallback to the one-record bundle.
7. Stop at the first load failure, visual defect, missing candidate identity, or memory regression; widen only in controlled batches.
8. Keep rigged-model work in [issue #9](https://github.com/deucebucket/infamous-xpp-textures/issues/9#issuecomment-5369466475) fail-closed: record 533752 now closes the first runtime-complete component chain as Zeke's hair, but UVs, retail material, weights, joints, skeleton, full-character assembly, rigging, 4× textures, and injection remain unproved. Publish component progress immediately at quick normal resolution; publish the first 3840×2160 image once textured head, hair, body/skin, clothes, and gear form one full Zeke, then add the later display modes progressively.
9. Publish safe counts, hashes, logs, summaries, screenshots, and renders progressively as each artifact passes its own checks; no render may gate unrelated wiki evidence.

## Dev-log update standard

Each material profile or host-bundle test should add its date, exact selection, manifest/metadata/payload hashes, archive state, foreground screenshot, runtime boundary reached, short matched performance sample, exact source-to-candidate identity result, and keep/reject decision. Structural validity, startup compatibility, proven scene use, and subjective image quality are separate claims and must be reported separately. Game-derived indexes, allowlists, bundle manifests, and payloads remain local evidence, not distributed artifacts.

Every new major result must also include an `RR — Really Readable rundown` answering what happened, what it means, why, and what the next test proves before the exact technical evidence.
