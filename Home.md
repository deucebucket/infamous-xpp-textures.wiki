# inFAMOUS 1 XPP texture research

Last updated: **2026-08-23, 4:55 PM CDT (America/Chicago)**

This wiki is the evidence-first development log for `deucebucket/infamous-xpp-textures`. It covers only the inFAMOUS 1 XPP/PSARC texture and model-tooling workflow.

Every major result includes an **RR — Really Readable rundown** followed by exact structural checks, runtime evidence, measurements, and tracking links.

Starting with the 2.20 entry, every new devlog update records the exact date and time in **12-hour America/Chicago format**. Older date-only entries stay unchanged rather than receiving invented times.



## Live progress — 2.42.0 wheel reproduces the five-component export

**RR:** a clean install of `infamous_xpp_textures` **2.42.0** rebuilt the page-two five-component Zeke assembly: **5 components / 1434 vertices / 2026 triangles**. Strict and preview GLBs were written from that installed tool. This does not add new observed materials and does not change the 290/294 hair proof.

- Wheel: `infamous_xpp_textures-2.42.0-py3-none-any.whl`
- Scope: title `infamous-1`, build `bcus98119-v0100`
- Strict/preview outputs live under the Deck model-lab `xpp-tool-2.42.0-release-final-20260823/installed/` tree (outside git)
- Next: byte-for-byte compare of installed-tool strict vs preview vs the already-published wiki images

## Live progress — five exact Zeke components now share one editable GLB

![Five-component Zeke assembly with only the two tiny hair gap regions selectively preview-filled](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-page2-five-component-hair-preview-unlit-neg58.png)

![Reverse clean-hair preview angle](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-page2-five-component-hair-preview-unlit-035.png)

![Opposite clean-hair preview angle](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-page2-five-component-hair-preview-unlit-145.png)

**Hair follow-up:** the two flesh-colored hair spots the user identified are gone in this new three-angle set. The in-progress assembler's selective preview redirects only the four unresolved triangles in exact hair record **533752** to that component's one admitted `Zeke_Hair` display material. The strict 290/294 proof and images remain below as the audit control: this cleaner presentation is explicitly labeled an extrapolation, not four newly observed runtime assignments. Other peach head/clothing faces stay visible and unresolved.

![Five exact page-two Zeke components with proved retail base color and peach unresolved faces](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-page2-five-component-strict-unlit-neg58.png)

![Reverse angle of the same five-component strict assembly](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-page2-five-component-strict-unlit-035.png)

![Opposite side of the same five-component strict assembly](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-page2-five-component-strict-unlit-145.png)

**RR — Really Readable rundown:** this is the first relative assembly of the current hair, jacket, packs, head, and small jacket-detail records. The pieces visibly meet in one recognizable Zeke pose because the in-progress permanent assembler reverses only the recenter translation recorded by each checksum-pinned material export. The clean-hair pictures answer the immediate visual defect without corrupting the paper trail; the strict pictures still show exactly where runtime proof ends.

The deterministic A/B result is **five components / 1,434 vertices / 2,026 triangle occurrences** in a **2,081,256-byte** editable GLB, SHA-256 `afb6eb3221367bc95275a812d6fa52cd6741f3efb78462a1a808c6151f248c1a`. Across those components, **1,147** face occurrences have exact material evidence and **879** remain diagnostic. This is useful placement progress, not full Zeke, original object-space proof, retail normals/tangents, rigging, 4×, authored PBR, or mod round trip. Public [issue #106](https://github.com/deucebucket/infamous-xpp-textures/issues/106) remains the active source gate; no PR or release is claimed yet.

[Read the exact first-render receipt and open limits.](XPP-PSARC-Research-and-Dev-Log#live-progress--first-strict-five-component-zeke-assembly)

## Released xpp-tool 2.41.0 — both Zeke head poses now belong to one source component

![Approved matte and evenly lit Zeke hair: 290 proved faces and four orange unresolved faces](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-hair-material-290-strict-unlit-neg58.png)

![Current five-page Zeke head material audit: 212 proved faces and 192 unresolved faces](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-head-material-212-strict-unlit-neg58.png)

**RR — Really Readable rundown:** these are still separate editable Zeke components, not a finished character. The important repair is the checklist underneath them. Page one and page two showed the same exact retail head record in different poses. The old ledger would either count that as two heads or discard one pose. Version 2.41 stores **one head source component with both pose observations**, so the canonical inventory remains **five components** while retaining **six material observations and eight published render receipts**.

The approved hair image above is now the protected canonical visual: matte brown, even lighting, no plastic shine, patchiness, or half-light/half-dark split. Its technical state remains **290 / 294**, with four tiny orange material-unproved faces. The head remains **212 / 404**. No new render was created by this bookkeeping release, so the existing truthful images are reused immediately rather than delaying the release or pretending the remaining work is done.

Public [issue #104](https://github.com/deucebucket/infamous-xpp-textures/issues/104) is closed completed through reviewed, merged [PR #105](https://github.com/deucebucket/infamous-xpp-textures/pull/105). The permanent v2 mode requires exact source XPP, record, topology/index, and UV identity; it preserves page-specific pose hashes and rejects unknown render pages. The default v1 ledger remains byte-for-byte compatible.

[Read the exact grouping contract, wheel proof, source hashes, review, and remaining assembly/mod gates.](XPP-PSARC-Research-and-Dev-Log#released-xpp-tool-2410--cross-page-poses-stay-one-source-component)

## Released xpp-tool 2.40.0 — Zeke head reaches 212/404

![Strict five-page Zeke head material audit with 212 proved and 192 unresolved faces](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-head-material-212-strict-unlit-neg58.png)

**RR — Really Readable rundown:** this is Zeke's separate head/skin component, rendered the moment its new five-page union became available. The face, eyebrow, and scalp pixels are exact retail `Zeke_Head_C/N` evidence on **212 of 404** triangles. The peach region is the other **192** complete mesh faces whose material assignment is not proved yet; it is not missing geometry. Hair, eyes, teeth, glasses, clothing, and body are separate components and are not being hidden inside this image.

The permanent exporter exposed a real four-map-anchor validation bug. Public [issue #102](https://github.com/deucebucket/infamous-xpp-textures/issues/102) is now closed completed through reviewed, merged [PR #103](https://github.com/deucebucket/infamous-xpp-textures/pull/103). `xpp-tool` 2.40.0 reproduces the exact 212/404 GLB and report from a fresh isolated wheel install. The image was published before the release and remains the truthful component receipt.

[Read the exact five-page gains, release proof, review finding, asset hashes, and limitation boundary.](XPP-PSARC-Research-and-Dev-Log#released-xpp-tool-2400--five-page-zeke-head-union-reaches-212404)

## Released xpp-tool 2.39.0 — opening animation advances Zeke hair to 290/294

![Approved matte Zeke hair with 290 proved triangles and four orange unresolved triangles](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-hair-material-290-strict-unlit-neg58.png)

![Foreground page-five opening-animation capture with Zeke visible](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-page5-foreground.png)

**RR — Really Readable rundown:** the opening reading/book animation finally issued a useful different Zeke hair pass. It is still the same complete **184-vertex / 294-triangle** retail hair mesh and the same exact `Zeke_Hair_C/N` display pixels, but this draw covers **two** faces none of the first four pages proved. Strict editable material coverage therefore advances from **288 / 294** to **290 / 294**. The four peach/orange faces are the only remaining unproved assignments; the approved matte, evenly brown, no-shine/no-patchiness/no-split-light look remains locked.

The permanent gap locator has now rechecked that exact 290-face release twice. The last four faces are **two embedded patches containing 3 faces and 1 face**, not missing geometry, a flat side, or a detached hair piece. All **8** vertices are shared with surrounding proved hair; the four faces total only **0.584%** of diagnostic surface area and **0.250%** of UV triangle area. No new render was created by this measurement, so the approved image above remains the immediate truthful release.

Public [issue #100](https://github.com/deucebucket/infamous-xpp-textures/issues/100) is complete through reviewed, merged [PR #101](https://github.com/deucebucket/infamous-xpp-textures/pull/101). `xpp-tool` 2.39.0 now safely accepts this four-map full-range pass because its exact display-assigned `C/N` identities match the anchor. `A/S` stay explicitly unassigned instead of being guessed as PBR roles. All **279 tests** pass; installed-wheel A/B exports and reverse observation order reproduce the exact 290/294 result; the topic branch is pruned.

[Read the foreground capture, strict validator, release receipts, both immediate renders, and four-face next gate.](XPP-PSARC-Research-and-Dev-Log#released-xpp-tool-2390--opening-animation-advances-zeke-hair-to-290294)

## Released xpp-tool 2.38.0 — the last six hair faces are two tiny embedded patches

![Accepted matte Zeke hair baseline: 288 proved triangles and 6 orange unresolved triangles](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-hair-partial-material-288-strict-unlit-neg58.png)

**RR — Really Readable rundown:** [issue #98](https://github.com/deucebucket/infamous-xpp-textures/issues/98) is complete through self-reviewed, merged [PR #99](https://github.com/deucebucket/infamous-xpp-textures/pull/99). The new permanent gap locator proves that the six orange Zeke hair faces are **two clusters of three triangles**, not a missing hair clump, missing side, or flat one-angle model. All **10** vertices used by those faces already belong to the surrounding proved hair, and every unresolved face shares an edge with proved hair. Together they are only **1.263%** of the diagnostic surface area and **0.917%** of UV triangle area.

That narrows the search: rotating the camera may help us see the spots, but it cannot make the game issue a different material draw by itself. The next runtime gate must target a different Zeke animation, material pass, state, or LOD. The approved matte, evenly brown, no-shine/no-patchiness/no-split-light appearance remains locked. This offline gate created no new render, so the accepted image is reused instead of delaying the evidence.

[Read the exact two-patch proof, release receipts, and next-state decision.](XPP-PSARC-Research-and-Dev-Log#released-xpp-tool-2380--the-six-hair-faces-are-two-embedded-patches)

## Foreground page four — correct hair record, zero new hair faces

![Zeke visible in the foreground rooftop scene before page-four capture](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-page4-foreground-rooftop.jpg)

![RPCS3 foreground frame after the bounded page-four capture completed](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-page4-rpcs3-capture-complete.png)

**RR — Really Readable rundown:** private runtime [issue #49](https://github.com/deucebucket/rpcs3-infamous-dev/issues/49) completed a fourth foreground capture after excluding the first **48** exact GPU draw identities. The new page bound two draws to Zeke's correct retail hair record—**184 vertices / 294 triangles**, index SHA-256 `231100e4…a6ab`—but both selected only faces already present in the accepted union. Hair therefore remains **288 proved / 6 unresolved**, and the approved matte, evenly brown, no-shine/no-patchiness/no-split-light render remains the truthful baseline.

This is useful negative evidence, not a failed tool. Across all four pages the permanent validators reconcile **64 draws / 60 unique exact XPP bindings / 0 ambiguous / 0 rejected index subsets**. Page four adds coverage to seven other Zeke records, including **+30** triangle occurrences on record 536072 and **+8** on head record 536280. A deterministic **64-key** exclusion is ready for a genuinely different view, pose, or LOD; repeating the seated rooftop state is not justified.

[Read the complete page-four proof, metrics, and next-state boundary.](XPP-PSARC-Research-and-Dev-Log#foreground-page-four--correct-hair-source-zero-new-hair-faces)

## Released xpp-tool 2.37.0 — NPUA has the same six unresolved Zeke hair faces

![Accepted matte Zeke hair baseline: 288 proved triangles and 6 orange unresolved triangles](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-hair-partial-material-288-strict-unlit-neg58.png)

**RR — Really Readable rundown:** [issue #96](https://github.com/deucebucket/infamous-xpp-textures/issues/96) is complete through self-reviewed, merged [PR #97](https://github.com/deucebucket/infamous-xpp-textures/pull/97). The new permanent material-gap oracle proves that BCUS and NPUA use the identical **294-triangle / 882-index** Zeke hair topology stream. The same exact **six** faces left unresolved by the BCUS 288/294 material union exist in NPUA too. In plain terms: the digital build did not hide six extra hair faces or a more complete hair mesh. It may still become a useful deployment profile later, but it supplies no new material-binding evidence by itself. The approved matte/even-brown render remains locked and unchanged.

[Read the exact cross-build proof, limits, and next gate.](XPP-PSARC-Research-and-Dev-Log#released-xpp-tool-2370--the-six-face-zeke-hair-gap-is-identical-across-builds)

## Released xpp-tool 2.36.0 — 288/294 hair triangles now carry strict material proof

![Strict unlit Zeke hair audit after the page-one partial-range material bridge](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-hair-partial-material-288-strict-unlit-neg58.png)

**RR — Really Readable rundown:** [issue #94](https://github.com/deucebucket/infamous-xpp-textures/issues/94) is complete through self-reviewed, merged [PR #95](https://github.com/deucebucket/infamous-xpp-textures/pull/95). Page one's safe partial draw now passes strict source-range, runtime-index, UV, shader, and all-four-`Zeke_Hair_A/C/N/S` identity checks. The three-page union textures **288 / 294** retail triangles instead of 282. The approved matte/even-brown look is unchanged; only the orange unresolved audit area shrank from 12 triangles to **6**. Two installed-wheel exports and two pinned-epoch wheels reproduce byte-identically; all **252 tests** pass. The canonical five-component ledger now records the 288/6 receipt and this approved strict image. The last six faces remain unassigned instead of being guessed.

[Read the release, render, ledger, and exact boundary.](XPP-PSARC-Research-and-Dev-Log#released-xpp-tool-2360--partial-range-hair-material-bridge-reaches-288294)

## An older safe draw cuts the hair topology gap in half

**RR — Really Readable rundown:** the approved matte, evenly brown Zeke hair still looks right and stays locked. The new gain is underneath that picture. Public [`xpp-tool` 2.35.0](https://github.com/deucebucket/infamous-xpp-textures/pull/93) rechecked the older page-one draw that the strict material exporter had correctly skipped because it captured 183 of 184 source vertices. Every one of its **276** triangles is an exact member of the retail hair record, and its highest index is **182**, so it never asks for the uncaptured last vertex. Across all three pages, three distinct index payloads now prove **288 / 294** retail hair topology occurrences and leave **6** unobserved.

That does **not** silently repaint the Blender asset. The canonical textured GLB remains **282 / 294** with **12** material-unresolved faces until page one's UV, shader, and named hair-texture lineage receives its own strict bridge. No render was created or withheld by this offline gate, and the accepted no-shine/no-patchiness/no-split-light baseline is unchanged.

[Read the exact partial-range validation and six-face topology receipt.](XPP-PSARC-Research-and-Dev-Log#partial-range-hair-draw-proves-a-288294-topology-union)

## Zeke hair passes are now classified and preserved

**RR — Really Readable rundown:** Zeke hair has three proved shader/material pass signatures but only two distinct face selections. The four-map `A/C/N/S` page-three pass and the `C/N` page-three pass are different material layers over the exact same 275 triangles; they are not another missing hair piece. Page two versus page three adds seven unique faces per side, so the complete known union remains **282 / 294** with **12** unobserved. [`xpp-tool` 2.33.0](https://github.com/deucebucket/infamous-xpp-textures/pull/89) proves that relationship, and [2.34.0](https://github.com/deucebucket/infamous-xpp-textures/pull/91) stores all three signatures in the canonical Zeke ledger without merging poses or duplicating geometry. The ledger remains five components and one accepted matte baseline. No render was created or withheld by these offline gates.

[Read the exact pass census and ledger receipts.](XPP-PSARC-Research-and-Dev-Log#exact-hair-pass-census-and-canonical-ledger-preservation)

## First exact combined-coverage Zeke hair GLB

![Strict unlit Zeke hair union at -58 degrees](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-hair-union-strict-unlit-neg58.png)

**RR — Really Readable rundown:** the approved matte hair look stays locked. Released [`xpp-tool` 2.32.0](https://github.com/deucebucket/infamous-xpp-textures/pull/87), through completed [issue #86](https://github.com/deucebucket/infamous-xpp-textures/issues/86), changes the evidence underneath it: two checksum-pinned runtime observations now produce one deterministic editable GLB with **282 / 294** triangles carrying the exact retail hair material. The **12 orange faces** are the remaining unproved material assignments, not missing geometry and not a lighting defect. Two fresh final-code exports are byte-identical at **179,204 bytes**, SHA-256 `e4199e6e…34879`; this 1600×1200 unlit audit is **1,206,359 bytes**, SHA-256 `fb297acd…01fe4`. All **240 tests** pass. Two pinned-epoch wheels are byte-identical at **219,696 bytes**, SHA-256 `f1bc0800…fa1c`. Source `18012dbf` merged as [`8c0e369a`](https://github.com/deucebucket/infamous-xpp-textures/commit/8c0e369a185cd778ff3f69edb8f938c1dcf6c141) at **2026-08-23, 7:11:19 AM CDT**; the topic branch is pruned. The canonical five-component Zeke ledger was then regenerated twice at **29,905 bytes**, SHA-256 `32dd7917…8cc5`, and now records hair as 282 proved / 12 unresolved while preserving the accepted baseline. This is a released strict hair-component tool—not a full-hair/full-Zeke, rig, 4×/PBR, RPCS3 round-trip, or native-import claim.

## Runtime page three — Zeke hair and head coverage move forward

![Foreground page-three capture with Zeke visible in rooftop gameplay](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-page3-foreground.png)

![Strict unlit page-three Zeke hair audit at -58 degrees](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-hair-page3-strict-unlit-neg58.png)

**RR — Really Readable rundown:** the third bounded foreground RPCS3 capture found genuinely new Zeke surface evidence. The exact three-page union raises hair from **275 to 282 / 294** and head from **185 to 200 / 404**. Jacket stays **493 / 1,002**, packs stay **170 / 302**, and the small jacket-detail record stays complete at **24 / 24**. The orange strict render is deliberately page-three-only: its 19 orange faces are not “bad hair”; they are faces this one draw cannot authorize. Seven are independently proved by the compatible earlier hair pass, so the combined remaining hair gap is now **12**.

The accepted clean matte/unlit appearance remains the visual baseline: no fake shine, no patchiness, and no split-tone lighting. This new strict picture is an audit overlay, not its replacement. The runtime bundle completed with **16 draws / 128 files / zero write failures**, 15 of 16 page-three events bound uniquely to retail records, and RPCS3 was stopped cleanly. This advances material coverage, not full-character assembly, feet, original normals/tangents, bones/weights, authored PBR, 4× textures, reverse packing, or a working replacement mod.

## xpp-tool 2.31.0 — repeated views no longer fool the material checklist

[`xpp-tool` 2.31.0](https://github.com/deucebucket/infamous-xpp-textures/pull/85) completes [issue #84](https://github.com/deucebucket/infamous-xpp-textures/issues/84), under parent [issue #37](https://github.com/deucebucket/infamous-xpp-textures/issues/37), with the permanent `character-material-coverage-union` command. It verifies repeated strict material observations against the same retail XPP record and computes their exact triangle-multiset union without counting duplicate faces twice.

**RR — Really Readable rundown:** the current Zeke render looks right, and that exact matte/unlit appearance stays locked as the visual baseline. The missing-work problem is underneath the picture: page two mostly asks the GPU to draw faces page one already showed. Main jacket moves from **492** to **493 / 1,002**, head reaches **185 / 404**, and packs stay **170 / 302**. The small jacket-detail record remains the complete **24 / 24** control. More ordinary screenshots of the same pose would waste time; the next useful capture must expose a genuinely different pose, state, angle, or occluded surface.

Two runs per component are byte-identical: jacket `be2bd569…dde4`, head `ae86a31d…1d0`, packs `e5f48730…ccf6`, and detail `f7d0d39a…bd64a`. Reversing the jacket observations produces the same bytes. All **234 tests** pass. Two builds with pinned `SOURCE_DATE_EPOCH=1787482208` reproduce the same **214,881-byte** wheel, SHA-256 `4ce849b9f0528ba7404d056de93a20ee11f24fa23d5f77f87e5ddf28e09d94a0`.

Source `03884f03` plus reproducible-build correction `cd7ada4d` merged as [`ee944e5f`](https://github.com/deucebucket/infamous-xpp-textures/commit/ee944e5f8b6d135e7bbaf12289dcdfce968cca6c). [Self-review](https://github.com/deucebucket/infamous-xpp-textures/pull/85#issuecomment-5385612696) caught and rejected an unpinned wheel timestamp before merge; the [corrected receipt](https://github.com/deucebucket/infamous-xpp-textures/pull/85#issuecomment-5385615940) is the only accepted build identity. The topic branch is pruned. No new render was generated or withheld by this metadata gate.

## xpp-tool 2.30.0 — Zeke now has a canonical parts ledger

[`xpp-tool` 2.30.0](https://github.com/deucebucket/infamous-xpp-textures/pull/83) completes [issue #82](https://github.com/deucebucket/infamous-xpp-textures/issues/82), under parent [issue #37](https://github.com/deucebucket/infamous-xpp-textures/issues/37), with the permanent `character-component-ledger` command. It reconciles exact material exports and published-image receipts by title, build, character, runtime page, and source record offset—not by a friendly filename alone.

**RR — Really Readable rundown:** this is Zeke's honest parts checklist. It now knows we already have five different editable material components: hair record **533752**, main jacket record **534628**, packs record **535048**, head record **536280**, and jacket-detail record **536488**. It will not waste time exporting those exact records again. It also refuses to call them a finished character: feet, remaining body/clothing/accessory pieces, exact assembly, original normals/tangents, bones, weights, 4× maps, authored PBR, RPCS3 repack/gameplay, and native import are still separate work.

The approved matte/unlit hair appearance is now a protected visual baseline. Its receipt says future review must preserve **no fake shine, no patchiness, and no split-tone lighting**. That approval changes appearance policy only; it does not hide the hair draw's **275 proved / 19 unresolved** material split.

The exact ledger contains **5 components / 5 material observations / 5 published-image receipts / 1 accepted visual baseline**. Jacket detail is the one fully material-covered record at **24 / 24 triangles**. The next exact material gaps are hair **19**, main jacket **510**, packs **135**, and head **230** unresolved faces. Full character, rig/skin, 4×, authored PBR, RPCS3 round trip, and native import all remain false.

Three final-code runs are byte-identical at **28,843 bytes**, SHA-256 `755fb441c735671697953141074e92bce357049addb1bb831388cfccb76e6046`; an occupied-output retry exited 1 and preserved that hash. All **230 tests** pass. The 2.30.0 wheel is **209,114 bytes**, SHA-256 `685e5f2fe633f0c53419727e8b980d0d154b692b93a03cd72fde34c15b17b215`. Source `58d4fbf8` merged as [`c69d4306`](https://github.com/deucebucket/infamous-xpp-textures/commit/c69d430617eafb8f45752b361cd98ef5fa6f6822) at **2026-08-23, 5:27:16 AM CDT**; PR self-review is recorded [here](https://github.com/deucebucket/infamous-xpp-textures/pull/83#issuecomment-5385522426), and the topic branch is pruned.

## xpp-tool 2.29.0 — the candidate list is now a permanent census

[`xpp-tool` 2.29.0](https://github.com/deucebucket/infamous-xpp-textures/pull/81) completes [issue #80](https://github.com/deucebucket/infamous-xpp-textures/issues/80) with a durable `character-material-candidate-census` command. It asks the checksum-pinned source evidence for every full-range candidate on a page, subtracts only exact completed event/record identities, and gives every remaining candidate an accepted or rejected lineage receipt.

**RR — Really Readable rundown:** the manual list said “test these three.” The permanent census found the complete truth: page two has **six** eligible full-range events. Three are already-finished work—jacket detail event 5 and two hair events—so exact exclusions protect them from being redone. The other three independently pass as jacket record **534628**, head record **536280**, and packs record **535048**. That explains why the renders below are evidence-backed components and also prevents us from accidentally skipping or duplicating candidates next time.

Final A/B reports are byte-identical at **5,901 bytes**, SHA-256 `6a5b5c88924aa81103ad3c87f259e75d4d43f94ce80150efaf9e1b719b87692b`; an occupied-output retry exits 1 and preserves the original bytes. All **226 tests** pass. The 2.29.0 wheel is **201,139 bytes**, SHA-256 `64a8047958200f10c35f90859771071669a45520f36ebc6f756e814a138faf9f`. Source `d135a761` merged as [`4a2b19a1`](https://github.com/deucebucket/infamous-xpp-textures/commit/4a2b19a1a169903cc4832a28d343f20ad8b13dee); the topic branch is pruned.

## Completed issue #80 — Zeke's packs resolve into a textured pouch assembly

![Unlit preview of Zeke packs-family record 535048 at -58 degrees](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-packs-record-535048-unlit-preview-neg58.png)

![Unlit preview of Zeke packs-family record 535048 at 35 degrees](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-packs-record-535048-unlit-preview-035.png)

![Unlit preview of Zeke packs-family record 535048 at 145 degrees](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-packs-record-535048-unlit-preview-145.png)

![Strict unlit material audit for Zeke packs-family record 535048](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-packs-record-535048-strict-unlit-neg58.png)

**RR — Really Readable rundown:** record **535048** is now an exact editable **286-vertex / 302-triangle** component using `Zeke_Packs_N/A/S/C`. All three clean views read as a linked utility-pouch or pack assembly rather than random scraps. Runtime evidence proves the material on **167 triangles**; preview mode extrapolates it onto the other **135**, so placement and complete material coverage are still open. The strict fourth image shows that boundary honestly: textured faces are proved, while peach/orange faces are unresolved. The first image published immediately at **2026-08-23, 4:35:09 AM CDT**; 35° and 145° followed at **4:38:18 AM** and **4:38:24 AM**; the strict audit followed at **4:46:08 AM**. It is one accessory component, not a complete belt/loadout, 4×/PBR asset, rigged object, or game-ready mod.

## Completed issue #80 — a substantial jacket-and-arms component appears

![Unlit preview of Zeke jacket-family record 534628 at -58 degrees](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-jacket-record-534628-unlit-preview-neg58.png)

![Unlit preview of Zeke jacket-family record 534628 at 35 degrees](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-jacket-record-534628-unlit-preview-035.png)

![Unlit preview of Zeke jacket-family record 534628 at 145 degrees](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-jacket-record-534628-unlit-preview-145.png)

![Strict unlit material audit for Zeke jacket-family record 534628](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-jacket-record-534628-strict-unlit-neg58.png)

**RR — Really Readable rundown:** this is no longer a tiny jacket detail. Exact record **534628** has **661 vertices / 1002 triangles** and visibly carries the jacket torso, lapels, star patch, sleeves, elbow patches, and hand-end geometry. The exact runtime draw proves `Zeke_Jacket_N/A/S/C` on **492 triangles**; these clean previews extrapolate it over **510** still-unobserved triangles, so the pictures are assembly clues rather than final material-completeness proof. The first view published at **2026-08-23, 4:33:43 AM CDT**; 35° and 145° followed at **4:36:36 AM** and **4:36:42 AM**. Strict coverage, placement, missing adjoining pieces, rigging, 4×/PBR, and mod round trip remain open.

**Strict audit:** the fourth image was published at **4:44:23 AM CDT** from the in-progress permanent mixed-material renderer repair ([private decomp issue #624](https://github.com/deucebucket/infamous-decomp/issues/624)). Textured faces are the exact 492-triangle runtime subset; peach/orange faces are the 510 not proved by this draw. It is intentionally uglier and more truthful than the clean preview.

## Completed issue #80 — the first exact Zeke head-family render

![Unlit preview of Zeke head-family record 536280 at -58 degrees](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-head-record-536280-unlit-preview-neg58.png)

![Unlit preview of Zeke head-family record 536280 at 35 degrees](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-head-record-536280-unlit-preview-035.png)

![Unlit preview of Zeke head-family record 536280 at 145 degrees](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-head-record-536280-unlit-preview-145.png)

![Strict unlit material audit for Zeke head-family record 536280](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-head-record-536280-strict-unlit-neg58.png)

**RR — Really Readable rundown:** this is the first exact source-to-UV-to-`Zeke_Head` render. Record **536280** contains **277 vertices / 404 triangles** and samples the exact retail `N/A/S/C` family. The recognizable face, hairline, neck, and skin coloring are real progress. The clean views are still previews: the runtime draw proves this material on **174 triangles** and extrapolates it over the other **230** for inspection. The strict fourth image exposes that split directly with textured proved faces and peach/orange unresolved faces. The side/rear angles also make the missing passes and large open regions impossible to hide. It is not a complete head, corrected seam, rig, 4×/PBR result, or mod round trip. The first view was published immediately at **2026-08-23, 4:30:27 AM CDT**; 35° and 145° followed at **4:32:20 AM** and **4:32:26 AM**; the strict audit followed at **4:46:02 AM**.

## Current material result — the second exact Zeke component carries all four shader maps

[`xpp-tool` 2.28.0](https://github.com/deucebucket/infamous-xpp-textures/pull/79), completed through [issue #78](https://github.com/deucebucket/infamous-xpp-textures/issues/78), turns the merged 2.27 lineage into a deterministic Blender GLB. Zeke record **536488** remains one complete **26-vertex / 24-triangle** component with all four exact `Zeke_Jacket_N`, `A`, `S`, and `C` images embedded in shader-sampler order.

### RR — Really Readable rundown

- **What happened:** the permanent exporter now accepts one bounded two-to-eight-image shader family, embeds every exact runtime-matched retail image, and writes only the already-supported name-derived `C` base-color and `N` normal display links. `A` and `S` stay embedded but explicitly unassigned.
- **What it means:** the tool now preserves another real Zeke piece from retail triangles, through shader-selected half3 UV input 9 and fragment `TEX0`, into an editable GLB with the complete observed four-map source set. It does not pretend the extra letters prove modern PBR roles.
- **Why this still is not a full jacket or full Zeke:** the evidence proves which texture family this draw samples, but not whether the 24-triangle piece is a collar, clasp, jacket detail, or another sub-piece. Zeke remains a multipart assembly whose mesh ownership, orientation, rigging, and completeness must reconcile across all records.
- **What happens next:** keep this completed component in the canonical Zeke inventory, prove what `A` and `S` mean from shader/material state, and repeat the same source-to-UV-to-texture export chain over the remaining pieces before assembly.

The current GLB repeated byte-for-byte at **513,796 bytes**, SHA-256 `bd364627c4bd2e57cb7088320859d1839e5b67fa4d3d91acd487646ea83e3c47`; its payload-free report repeated at **5,818 bytes**, SHA-256 `a208e1335c10ea5fb27585ede1499af26f075ddce57bc491d91ab9ce5815f09e`. All **223 tests** pass. [PR #79](https://github.com/deucebucket/infamous-xpp-textures/pull/79) merged as [`0dc3d880fb659209e656ae88962b9d72496e4099`](https://github.com/deucebucket/infamous-xpp-textures/commit/0dc3d880fb659209e656ae88962b9d72496e4099), and its topic branch is pruned locally and remotely.

### Completed 2.28 render — exact jacket-family detail islands

![Unlit record-536488 jacket-family component at -58 degrees](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-jacket-event5-unlit-angle-neg58.png)

![Unlit record-536488 jacket-family component at 35 degrees](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-jacket-event5-unlit-angle-035.png)

![Unlit record-536488 jacket-family component at 145 degrees](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-jacket-event5-unlit-angle-145.png)

**RR — Really Readable rundown:** the first four-map export renders as two small, widely separated textured islands. That is useful evidence, not a disappointing failure: all **24/24 triangles** use the exact shader-proved `Zeke_Jacket` UV/material chain, and the visible writing/color variation shows that the recovered UVs address real retail content. It also proves why this record must not be called “the jacket.” It is one jacket-family detail/pass whose exact human-readable part name and placement in the whole character remain open.

The first image was published immediately from [issue #78](https://github.com/deucebucket/infamous-xpp-textures/issues/78) at **2026-08-23, 4:06:47 AM CDT**; the 35° and 145° checks followed at **4:10:02 AM** and **4:10:08 AM**. All are 1600×1200 unlit base-color diagnostics. They are not full Zeke, full jacket geometry, PBR, 4×, or a mod round trip. The accepted unlit hair views below remain the separate no-fake-shine baseline.

## Current material result — shine isolated; the real texture seam remains

[`xpp-tool` 2.26.0](https://github.com/deucebucket/infamous-xpp-textures/pull/75), completed through [issue #74](https://github.com/deucebucket/infamous-xpp-textures/issues/74), adds the permanent `character-material-export` command on top of the 2.25 lineage. It writes deterministic strict and clean-preview GLBs while preserving the exact material-coverage boundary.

![Unlit Zeke hair base-color diagnostic at -58 degrees](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-hair-unlit-basecolor-angle-neg58.png)

![Unlit Zeke hair base-color diagnostic at 35 degrees](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-hair-unlit-basecolor-angle-035.png)

![Unlit Zeke hair base-color diagnostic at 145 degrees](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260823-zeke-hair-unlit-basecolor-angle-145.png)

**Current visual:** these are deliberately unlit base-color diagnostics. They keep the
imported color texture and exact UV graph while bypassing lights, generated normals,
the normal map, alpha, metallic, roughness, and specular response. The ugly white shine
and half-light split disappear, proving those parts came from review presentation. The
hard seam and mismatched strand directions survive, proving UV/material coverage is a
separate defect. They remain **provisional on 19 faces**: one runtime event proves the
material on 275 of 294 triangles and preview mode extrapolates the other 19.

**RR — Really Readable rundown:** we fixed what the lamp was doing to the evidence;
we did not fix the hair yet. This is still one partial hair component, not Zeke's whole
hair set, whole character, authored PBR, 4× textures, or a mod-ready asset. The older
lit views remain as historical receipts but are no longer showcased.

**12:55:02 AM CDT audit correction:** the earlier three views used the maintained rigid-model review renderer's historical metallic override. That made hair look shiny and discarded imported normal-map wiring. The strict audit export keeps all **294** retail triangles but assigns the proved `Zeke_Hair_C/N` material only to the exact **275-triangle** runtime subset. Its remaining **19 triangles** are orange diagnostic clay because this draw does not prove their material. The current preview above preserves the same imported graph but intentionally extrapolates it for readability.

**Merged 2.26 result:** source `2dc3306` merged through PR #75 as `0d878c0f`; **219 tests pass**. The corrected deterministic material GLB imports as **184 vertices / 294 triangles / one UV layer / two embedded retail images**, partitioned into **275 material-observed + 19 material-unobserved triangles**. This is the hair component only—not full Zeke, authored PBR, 4× texture work, or a delivery proof.

**Accepted review-tool result:** private decomp issue #622 closed through merged
PR #623, source `4340daa0`, merge `8ff9f061`; exact-head CI run `32623320990`
and approving review pass. The public PNGs were published at creation time and now
have the accepted source identity recorded without delaying either deliverable.

### RR — Really Readable rundown

- **What happened:** Zeke hair record **533752** contains **184 vertices** in an exact 8-byte stream. The only finite complete layout places half-float UV input 9 at byte 4. Its X/Y components feed vertex output 7, RPCS3 maps that output to fragment `TEX0`, and both target `TXB` instructions sample that same coordinate.
- **What it means:** this is the first proved wire between one editable Zeke geometry piece and its named retail material family: `Zeke_Hair_C.psd` and `Zeke_Hair_N.psd`. The A/B report is **9,668 bytes**, byte-identical, SHA-256 `281c6f4947d8793e86817c9725f477ba9f285601baa4fef7f9e27bb2fbfcd962`.
- **What is still not proved:** the old capture did not serialize descriptor byte offsets. Byte 4 is a unique finite complete-tiling reconstruction, not a directly logged value. `C` and `N` are names, not proof of native PBR semantics. One hair piece is not full Zeke, and no render, 4× material, retail round trip, or native import was created by this evidence-only gate.
- **Why native mods should become easier later:** RPCS3 still needs the original XPP/PSARC contract. A native decomp can read the same canonical mesh/UV/material record through an importer we control. That importer and renderer are a larger up-front engine gate; after they exist, individual native assets should require less format archaeology.
- **What happens next:** export these proved half-float rows as `TEXCOORD_0`, attach the exact retail color/normal family, and publish the first correctly textured hair progress render immediately. Then widen the same permanent proof across every Zeke piece before calling anything a complete character.

No image was produced by 2.25.0 itself. The first downstream material render above was published immediately at **2026-08-23, 12:35:18 AM CDT**; every later angle and turntable will follow the same no-wait rule.

## Current inventory result — finished work is protected without pretending it is a finished mod

[`xpp-tool` 2.24.0](https://github.com/deucebucket/infamous-xpp-textures/pull/71), completed through [issue #70](https://github.com/deucebucket/infamous-xpp-textures/issues/70), adds the permanent `asset-completion-inventory` command. The exact first run reconciles **57 retail static GLB exports**, **19 unique 8K asset renders**, **1 gameplay screenshot**, **1 duplicate gallery file entry**, **15,437 corrected texture records**, and **0 character renders**.

### RR — Really Readable rundown

- **What happened:** the earlier “20 finished 8K renders” count was a 20-file gallery total. The exact tree is **19 asset renders + 1 gameplay screenshot**. One `swat-rifle` entry is duplicated. Nine render names join one static GLB under a narrow exact-normalized rule; ten stay unresolved instead of being guessed.
- **What it means:** we will not re-export the 57 proved retail GLBs or recreate the 19 existing pictures. But a GLB skips only that static export, and a PNG skips only that picture. Neither is promoted to correctly aligned, fully textured, repackable, RPCS3-ready, or native-ready.
- **Why the native lane should later be easier:** RPCS3 must obey the original XPP/PSARC loader. A native decomp can consume the same canonical mesh/material/skeleton manifest through a loader we control. Building that native runtime is the longer prerequisite; once it exists, each individual native mod should require less retail-format detective work.
- **What happens next:** the inventory selects Zeke from the checksum-pinned BCUS/NPUA census as the first unfinished batch. The near-term exit is a complete editable Blender asset and harmless retail RPCS3 round trip. The native import remains a separate later gate and never delays that emulator proof.

The inventory contains **68 records: 0 complete / 58 partial / 10 unknown**. That zero is intentional honesty: there are many completed work products, but no known asset yet passes the whole editable-model, correctness, retail round-trip, and delivery definition. The real report repeated byte-for-byte at **139,615 bytes**, SHA-256 `4fa987496ecd55ff7ae402fa5719152151192849f7e6648eb0d6dff67db8740a`. It contains no model/texture payload, Drive identifier, local contact path, or render bytes.

No render was created by this metadata-only gate, so no image was withheld. Every honest future component render, complete render, close-up, angle, or turntable still publishes as soon as it exists; media never gates unrelated evidence and partial work is never labeled complete.

## Current asset result — Zeke is multipart, but his substantial textures are self-contained

[`xpp-tool` 2.23.0](https://github.com/deucebucket/infamous-xpp-textures/pull/69), completed through [issue #68](https://github.com/deucebucket/infamous-xpp-textures/issues/68), adds the permanent `character-asset-census` command. The first owned run checksum-verified every XPP in the BCUS and NPUA profiles: **5,038 packages / 3,769,944,736 bytes / 31,557 texture descriptors**.

### RR — Really Readable rundown

- **What happened:** both `male_base_Zeke.xpp` builds contain **31 named texture descriptors** and **16 packed geometry contracts**. The package directly references multipart names including head, jacket, hair, shoes, glasses, straps, clasps, firearm, and comic book. All **31 / 31** texture identities match uniquely across builds even though all 31 descriptor positions changed.
- **What it means:** Zeke is not one mesh or one texture. He is a collection of object pieces and surface families. However, the full scan found no substantial Zeke texel payload hiding in another package; the only exact external reuse is an **8-byte 1×1 utility texture**. Other XPPs may still control visibility, clothing state, LOD, animation, or flavor selection.
- **Why a full Blender character is still hard:** names, 16 anonymous packed geometry records, and 31 named texture descriptors are three separate lists. We still must prove which name owns each mesh and which material/UV binding selects each texture family. Guessing would create missing, duplicated, or mistextured pieces.
- **What happens next:** [issue #70](https://github.com/deucebucket/infamous-xpp-textures/issues/70) is now complete through 2.24. Work resumes in the evidence-selected Zeke batch: bind each packed geometry record to its named piece and then prove material/UV selection before complete Blender export or reverse packing.

The native path should ultimately be cleaner because our decomp can define a stable asset loader instead of reproducing every retail XPP/PSARC quirk. It is still the longer dependency chain because enough of the renderer and asset runtime must exist first. Native import therefore never gates the near-term RPCS3 mod path.

No render was created by this payload-free census, so no image was withheld. Partial renders still publish immediately; they remain explicitly partial until every piece, orientation, UV, material, skeleton, and completeness gate passes.

## Decoder result — proper similarity favors stream 1 without selecting semantics

[`xpp-tool` 2.22.0](https://github.com/deucebucket/infamous-xpp-textures/pull/67), completed through [issue #66](https://github.com/deucebucket/infamous-xpp-textures/issues/66), adds a proper-rotation plus translation plus one-uniform-scale discriminator. Hair remains an effectively exact stream-1 match (**R² 0.9999999971**); the visible fragment remains strong (**R² 0.9912978824**). The command still refuses to call stream 1 a final position decoder because scale/offset family identity, UVs, materials, and rig semantics remain unproved.

## Earlier decoder result — packed stream 1 survives a two-record test

[`xpp-tool` 2.21.0](https://github.com/deucebucket/infamous-xpp-textures/pull/65), completed through [issue #64](https://github.com/deucebucket/infamous-xpp-textures/issues/64), adds the permanent `character-source-runtime-correlate` command. It binds an exact retail topology to a hash-pinned runtime `float32x3` array and ranks every eligible packed stream without publishing vertex values or inventing semantics.

### RR — Really Readable rundown

- **What happened:** two independent owned records uniquely rank packed stream 1 first. The proved 184-vertex hair record is an effectively exact affine match (**R² 0.9999999972**); the 26-vertex visible fragment is a strong match (**R² 0.9943533660**). Both source streams vary on all three axes.
- **What it means:** the XPP contains genuine three-axis source geometry. The almost-flat side image came from a thin, already camera-projected GPU draw—not from a one-dimensional Zeke model. This is a reusable bridge toward editable object-space positions.
- **Why it is not a full model yet:** an unconstrained affine fit cannot select among numeric families that differ only by scale and offset. It also does not prove component ownership, UVs, materials, normals/tangents, bones, weights, a skeleton, full-body assembly, PBR, or reverse import.
- **What happens next:** constrain the canonical scale/offset and coordinate space for stream 1, then use separate evidence to identify the UV and rig streams across the proved records.

No render was created by this payload-free arithmetic gate, so no image was withheld. The existing normal-resolution progress renders remain immediately available below; the promised full-character 4K, 4×-texture, closeup, turntable, and PBR stages still wait only for an actual complete assembled model.

## Current source-space diagnostic — a permanent tool renders one exact packed record

[`xpp-tool` 2.20.0](https://github.com/deucebucket/infamous-xpp-textures/pull/63), completed through [issue #62](https://github.com/deucebucket/infamous-xpp-textures/issues/62), adds the maintained `character-source-diagnostic-export` command. It selects one exact proved XPP character record and packed stream, applies one explicitly named numeric hypothesis, preserves the retail triangle list, and writes a deterministic Blender GLB without pretending the hypothesis is proved.

![Record 536488 packed-source diagnostic, angle 000](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-xpp-tool-220-record-536488-source-angle-000.png)

![Record 536488 packed-source diagnostic, angle 090](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-xpp-tool-220-record-536488-source-angle-090.png)

![Record 536488 packed-source diagnostic, angle 210](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-xpp-tool-220-record-536488-source-angle-210.png)

### RR — Really Readable rundown

- **What happened:** retail record **536488 / `0x82fa8`** exported as **26 vertices / 24 triangles** from exact packed stream 1. Three final runs produced byte-identical GLB and JSON files; Blender 5.2.0 rendered the same geometry from three angles. The command, its operator card, and its hashes now live in the permanent repository tool inventory.
- **What it means:** the two disconnected islands are now reproducible from the editable XPP source instead of only from a post-transform GPU capture. This is a real source-side bridge for one record.
- **Why the older side view is flat:** the 14-record assembly uses screenshot/NDC coordinates with spans of roughly **0.240 × 0.390 × 0.00781**. It is essentially the captured camera projection, so a side rotation becomes a thin card. The new one-record source diagnostic has substantial variation on all three axes and does not collapse the same way.
- **What remains unknown:** the endpoint formula is still a hypothesis. All three candidate numeric families are affine-related, so a recognizable silhouette alone cannot select the real decoder. Position meaning, component name, UVs, textures, normals, tangents, bones, weights, skeleton, complete body, PBR, and reverse injection remain open.

The three normal-resolution renders publish immediately as progress. This is not full Zeke and therefore does not trigger the promised full-character 4K, 4×-texture, closeup, PBR, or turntable stages.

[Exact payload-free evidence receipt](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-xpp-tool-220-source-diagnostic-summary.txt). A prior date-only entry transcribed this record as `0x830e8`; the proved decimal offset **536488** is `0x82fa8`, and that typo is corrected in this wiki update.

## Current source bridge — 30 runtime draws bind to 14 editable XPP records

[`xpp-tool` 2.19.0](https://github.com/deucebucket/infamous-xpp-textures/pull/61), completed through [issue #60](https://github.com/deucebucket/infamous-xpp-textures/issues/60), compares the exact captured vertex windows with the bounded stream-zero data in the retail character XPP. It uniquely binds **30 / 32 runtime draws** to **14 / 16 XPP records**, with **zero ambiguous matches**.

![Front view of the 14 exact source-record diagnostic assembly](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-xpp-source-bound-14-records-front.png)

![Isometric view of the 14 exact source-record diagnostic assembly](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-xpp-source-bound-14-records-isometric.png)

![Side view showing the screenshot-space assembly collapsing edge-on](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-xpp-source-bound-14-records-side-edge-on.png)

### RR — Really Readable rundown

- **What happened:** the tool found one unique exact XPP source slice for 15 of 16 draws on each page. Those 30 draw events reduce to 14 distinct source records. One record preserves its observed **8-byte** layout; the other 13 use **10-byte** layouts. One record also has exact full index-list identity.
- **What it means:** this is the first broad bridge from the GPU capture back to records in the editable package. We are no longer saying only “these triangles look related”; we can say which XPP record supplied their exact captured bytes.
- **Why it is still not a full model:** the front and isometric views look like a mostly assembled seated figure, but the side view is almost a line. The current coordinates are GPU screenshot/NDC output, not Zeke's original 3D object space. Human part names, UVs, retail materials, bones, weights, skeleton, complete feet, PBR, and reverse import remain open.
- **What happens next:** recover original-space position and attribute semantics for these 14 proved records, classify the two unseen records, and capture a lower-body-visible pose instead of another seated page.

The front image is pixel-identical to the earlier page-two diagnostic; the improvement is **source provenance**, not a new visual shape. All three new views are published immediately so the attractive angles and the edge-on limitation remain equally visible.

## Current family census — 15 of page two's 16 draws are repeats or weak relatives

[`xpp-tool` 2.18.0](https://github.com/deucebucket/infamous-xpp-textures/pull/59), completed through [issue #58](https://github.com/deucebucket/infamous-xpp-textures/issues/58), compares the exact 32-draw chain without assuming that a changed capture key is a new body part. Page two contains **9 strong persistent-family candidates**, **6 weak target-texture/vertex-program-only states**, and only **1 novel observed target-texture/vertex-program signature**.

![Foreground rooftop proof with seated Zeke visible](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-page2-foreground-zeke.png)

![Page-two screenshot-space replay](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-page2-screen-space-seated-cluster.png)

![Checked page-one plus page-two overlay](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-pages1-2-screen-space-overlay.png)

### RR — Really Readable rundown

- **What happened:** all **256 cross-page pairs** were checked. Nine one-to-one pairs have strong structural evidence: **1 exact geometry repeat**, **3 exact ordered vertex-stream repeats**, and **5 stable-layout partial-stream candidates**. Six more page-two draws share only weaker target-texture/vertex-program evidence with prior draws.
- **What it means:** the v4 pager worked, but a new capture key mostly meant a different animation, triangle selection, or render state—not a new missing chunk of Zeke. The fuller overlay is still two seated moments layered together.
- **What is inference:** the aggregate strongly supports “same scene, mostly repeated families.” It does **not** prove that any family is Zeke, that the lone novel signature is new geometry, or that two related draws share one source XPP component.
- **What the next test proves:** do not spend page three on the same seated view. Deliberately capture a camera, animation, or LOD where Zeke's lower legs and feet are visible, while separately correlating strong runtime families back to editable XPP topology.

No new render was created by the offline census; the foreground, page-two, and overlay images above remain the immediate visual evidence. This result is diagnostic only. It is not world-space reconstruction, retail texturing, PBR, rigging, skinning, a complete body, or a mod-ready Zeke.

## Current merged diagnostic — screenshot-space replay reveals a seated character-shaped cluster

[Issue #54](https://github.com/deucebucket/infamous-xpp-textures/issues/54) is closed **COMPLETED** through merged [PR #55](https://github.com/deucebucket/infamous-xpp-textures/pull/55), merge [`ec0cc42f85435ac85955c66ae455dd034061898f`](https://github.com/deucebucket/infamous-xpp-textures/commit/ec0cc42f85435ac85955c66ae455dd034061898f). `xpp-tool` 2.16 aligns all **16 exact v3 draws** in screenshot space—screen-normalized GPU coordinates corresponding to the captured image, not the game's 3D world space.

![Release-colored screenshot-space replay of all 16 v3 draws](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-v3-release-screen-space-seated-cluster.png)

### RR — Really Readable rundown

- **What happened:** the report contains **6,312 captured positions / 4,261 triangles**; Blender references **3,926 vertices**. Every draw statically references a target sampler. The deterministic release replay assigns a unique diagnostic color to each of events 1–16 and aligns the captured pieces to their screenshot positions.
- **What it means:** the neutral-color render forms a coherent seated character-shaped cluster with head/face placeholder geometry, layered jacket and shirt, arms and hands, pants and legs, and the held book or newspaper. This is the strongest assembled visual checkpoint so far.
- **Why the claim is bounded:** that description is visual inference, not ownership proof. The capture may omit occluded, culled, or other-pass pieces. It is not a complete body, complete character, world-space model, textured model, PBR result, UV/material binding, rig, skinning result, or mod-ready asset.
- **What the next test proves:** connect the merged screenshot-space evidence to owned geometry, missing passes, attributes, materials, and transforms without treating the diagnostic placement as an editable world-space character.

The neutral corrected pass and first-pass view are preserved in the full devlog. The earlier edge-on view was an axis-view setup mistake and is not presented as negative model evidence.

## Current tooling result — fragment sampler proof is wired; screenshot-space analysis is merged

[`xpp-tool` 2.15.0](https://github.com/deucebucket/infamous-xpp-textures/pull/53) independently decodes the captured fragment program and reconciles the samplers it statically references with the target-bound texture slots. The new `runtime-fragment-sampler-census` command can reject the enabled-but-unused texture-slot class before a draw reaches assembly.

### RR — Really Readable rundown

- **What happened:** [issue #52](https://github.com/deucebucket/infamous-xpp-textures/issues/52) closed **COMPLETED** through merged [PR #53](https://github.com/deucebucket/infamous-xpp-textures/pull/53), merge [`1cdb8aa806af07f6798c7e35d904a76b1abc0ebc`](https://github.com/deucebucket/infamous-xpp-textures/commit/1cdb8aa806af07f6798c7e35d904a76b1abc0ebc). Verification passed **152 tests plus `compileall`**.
- **What it means:** a target texture merely sitting in an enabled slot is no longer enough. The fragment program must also contain a static reference to that sampler before the tool counts it as referenced.
- **Why the claim is bounded:** the corrected 2.14 visual scope is **glasses plus the book being read**—partial prop recovery, not Zeke body geometry. Static sampler reference can remove enabled-but-unused bindings, but it cannot by itself prove ownership or visible-pixel contribution. The later v3 capture is covered by merged 2.16 analysis above.
- **What the next test proves:** reconcile the screenshot-space cluster with owned geometry, missing passes, attributes, and materials.

The wheel is **118,830 bytes**, SHA-256 `b6e38174f612a464d424c308f7ce11249e80ef69b07b679c9ffe651669a84881`. No fragment payload, capture bundle, texture, model artifact, or private path is published.

## Current model-lane result — affine replay produces the first coherent assembled render

[`xpp-tool` 2.14.0](https://github.com/deucebucket/infamous-xpp-textures/pull/51) replays only a strictly bounded affine position path from captured RSX vertex inputs. The tight event 1 + 3 assembly is **glasses**. The broad event 2 geometry is the **book being read**. This is the first coherent multi-draw **prop** recovery evidence in this lane, not character-body recovery.

![Tight position-replay assembly, isometric view](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-position-replay-tight-iso.png)

![Tight position-replay assembly, front view](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-position-replay-tight-front.png)

### RR — Really Readable rundown

- **What happened:** [issue #50](https://github.com/deucebucket/infamous-xpp-textures/issues/50) closed **COMPLETED** through merged [PR #51](https://github.com/deucebucket/infamous-xpp-textures/pull/51), merge [`09727fd02e4007b473a722e58381325b3fc2371b`](https://github.com/deucebucket/infamous-xpp-textures/commit/09727fd02e4007b473a722e58381325b3fc2371b). Events 4–16 decomposed with exact residual **0**, and the selected projection matrix from event 4 validated.
- **What it means:** the captured programs and constants can place multiple bounded draws into one coherent shape. The tight assembly contains **254 captured vertices / 155 triangles**, with **173 vertices referenced by Blender**.
- **Why the conclusion is bounded:** the renders recover recognizable glasses and book props, but the technical capture still does not prove their source-package ownership or materials. They provide no Zeke body, clothes, skin, rig, or skeleton evidence.
- **What the next test proves:** exact fragment-program and sampler analysis must show which bound texture a draw actually samples. That will filter unrelated draws and allow only proved materials to be attached.

![Broad events 1–3 assembly showing the glasses beside the book being read](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-position-replay-broad-progress.png)

All five normal-resolution progress views are published in the full devlog. No GLB, JSON report, vertex program, constant bank, captured payload, or texture is published.

The character-model goal remains an **editable and texturable Zeke**: complete body, clothes, and hair; UVs, normals, and tangents; material slots; skeleton and weights; inverse transforms; GLB/Blender editing; and a validated reverse import and repack path. The recovered glasses and book do not close any of those body-model gates.

## Current tooling result — the real 16-event census narrows the transform hypothesis

[`xpp-tool` 2.13.0](https://github.com/deucebucket/infamous-xpp-textures/pull/49) deterministically analyzes the vertex instructions and constant references captured with all 16 real draws. It reports what each program actually reads without assigning unproved meanings to those inputs.

### RR — Really Readable rundown

- **What happened:** [issue #48](https://github.com/deucebucket/infamous-xpp-textures/issues/48) closed **COMPLETED** through merged [PR #49](https://github.com/deucebucket/infamous-xpp-textures/pull/49), merge [`e979da188e9bcd68979c7431c416f799e90273e3`](https://github.com/deucebucket/infamous-xpp-textures/commit/e979da188e9bcd68979c7431c416f799e90273e3). Two analysis passes over the 16-event census were byte-identical.
- **What it means:** every captured program explicitly reads vertex attribute 0. Event 1 reads attributes 0, 2, and 9; event 3 reads 0, 2, 3, 9, and 10. Other program groups also read attributes 8, 9, or 10. No event used indexed constant addressing, read attribute 1 as a weight input, or contained an observed `TXL` texture-lookup instruction.
- **Why the result is bounded:** shared program families use some constant rows that vary by draw and others that stay fixed. That is compatible with fixed per-draw placement and possibly geometry already posed or skinned by the CPU, but it does **not** prove either explanation. Bone palettes, skinning, ownership, assembly, and a recognizable render remain unproved.
- **What the next test proves:** bounded vertex arithmetic replay will execute only the relevant captured math against known inputs. A reproduced position relationship would turn the current compatibility clues into exact transform evidence.

Verification passed **133 tests**. The wheel is **108,858 bytes**, SHA-256 `367350efbdcbcfb0fcc25e332ad59ea20b19b81ccfd36b76684aa87a38203e56`. The two local 16-event reports share SHA-256 `ce16bce9ef11967e0534272476279fe456574a37bd8445342f73a38a42609c85`; the reports, vertex programs, constant banks, GLBs, captured payloads, textures, and private paths remain unpublished.

## Current tooling result — transform inputs now survive the strict bundle gate

[`xpp-tool` 2.12.0](https://github.com/deucebucket/infamous-xpp-textures/pull/47) validates the new runtime-bundle v2 contract. Each draw can now carry its fixed **8,708-byte vertex program plus entry data** and **8,192-byte transform-constant bank** through the same immutable, deterministic checks as its topology payloads. The v1 contract remains supported.

### RR — Really Readable rundown

- **What happened:** [issue #46](https://github.com/deucebucket/infamous-xpp-textures/issues/46) closed **COMPLETED** through merged [PR #47](https://github.com/deucebucket/infamous-xpp-textures/pull/47), merge [`8fd5e36f7bd42c9cbbd8ba2835500b4b7ebdee1a`](https://github.com/deucebucket/infamous-xpp-textures/commit/8fd5e36f7bd42c9cbbd8ba2835500b4b7ebdee1a). Verification passed **32 focused / 127 full tests**.
- **What it means:** a captured draw can now be studied with the exact vertex instructions and constant bank that accompanied it, not just a guessed translation applied after capture.
- **Why this is still bounded:** shared program families and differing constant banks provide the inputs needed for transform analysis. They do **not** identify bone matrices, prove shader sampling or ownership, establish a rig, or assemble full Zeke.
- **What the next test proves:** correlate repeated program families with their changing constant banks and resulting geometry. That can test which values place or skin each draw before any candidate is promoted into character assembly.

The release wheel is **103,793 bytes**, SHA-256 `75575c2a26ffaef9a62665238f487a4ebb659aa4986a46b922c94dcc534fb0ca`. No captured payload, GLB, transform bank, vertex program, private path, or runtime log is published here.

## Current gameplay-timed result — 16 captured draws remain unowned candidates

Run 5 moved the existing 501-identity census into a later gameplay window without changing emulator source. It captured the configured maximum of **16 draws** across five frames. Every draw validated deterministically. Events 3–16 mostly bind real Zeke material identities, but the contact sheet and failed combined render still do not establish a recognizable full character.

![Foreground proof for the gameplay-timed capture](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-gameplay-capture-foreground.png)

![Contact sheet for all 16 unowned gameplay candidates](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-gameplay-candidates-contact-sheet.png)

![Failed source-center assembly for events 3–16](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-gameplay-events-03-16-failed-assembly.png)

### RR — Really Readable rundown

- **What happened:** the existing census used `min_age_ms=250000`, five frames, and the unchanged **501-hash** allowlist. It reached **16 / 16 draws**, publishing **48 payload files / 40,512 bytes** after **31,032 observed uploads** and **28 target uploads / bound addresses**.
- **What it means:** later gameplay timing exposes a broader pool than the earlier one-draw capture. All sixteen exports were byte-identical across two validation passes and use an explicit attribute-0 float32×3 position hypothesis.
- **Why this is not a model:** the candidates range from **4–476 vertices** and **2–272 triangles**. Events 3–16 mostly bind Zeke's color, grayscale/spec, or strap/belt-mask descriptors, but `shader_reference_proven=0`; binding does not prove sampling or object ownership. UVs, rigging, and character assembly remain unproved.
- **What the next test proves:** recorded source-center translation produced combined bounds of roughly **17,835×7,807×2,666** and was dominated by outliers. Per-draw shader and bone transforms—not another simple translation—are the next assembly gate.

The 16 normal-resolution renders and contact sheet are published immediately below in the full devlog. They are progress evidence, not a 4K render, full body, or full-character gate.

## Current model-lane result — full texture identities capture a draw, but it is still not Zeke

[`xpp-tool` 2.11.0](https://github.com/deucebucket/infamous-xpp-textures/pull/45) expands the cross-build texture oracle into a bounded runtime allowlist. The first full-identity capture found one draw through two real surface-sized texture identities, but its Blender views remain disconnected flat panels. This is progress for the capture pipeline, **not Zeke, a full character, or a recognizable body part**.

![Foreground proof for the completed full-identity capture](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-full-identity-foreground.png)

### RR — Really Readable rundown

- **What happened:** run 3 used **28 whole-descriptor hashes** and completed with exactly **10,275 observed uploads / 0 target uploads / 0 draws**, even though Zeke was visible. Run 4 used the complete **501-identity** allowlist and captured **one draw** from **28 target uploads / 28 bound addresses**.
- **What it means:** whole-descriptor hashes do not match the runtime upload identity used by this scene, while the expanded exact identities do. The resulting draw has **60 vertices, 114 indices, and 38 nondegenerate triangles**, but its shape is not recognizable character geometry.
- **Why ownership remains unknown:** two enabled texture slots matched, but `shader_reference_proven=0`. Cross-build identity proves the same texture payload, never the same runtime address, descriptor meaning, draw owner, XPP owner, or Zeke owner.
- **What the next test proves:** exclude broad/shared surface identities and require a more discriminating texture-to-draw relationship—ideally sampled-texture or independent ownership evidence—before another captured draw can enter character assembly.

![Full-identity draw angle 1: disconnected flat panels](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-full-identity-draw-angle-01.png)

![Full-identity draw angle 2: disconnected flat panels](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-full-identity-draw-angle-02.png)

![Full-identity draw angle 3: disconnected flat panels](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-full-identity-draw-angle-03.png)

The two enabled identities were:

- SHA-256 `ef53635f49d24db7e3375d7a1f4b0f477b6659f43cfc29b73ce692b06d889257`: BCUS descriptor **19** / NPUA descriptor **7**, **512×512**, format `0x88`, **349,520-byte** runtime mip prefix.
- SHA-256 `c25654855cf871f1acb3cf1838b8eeb8e5c7c01a94169602c67de40c4b4b5529`: BCUS descriptor **28** / NPUA descriptor **8**, **128×128**, format `0x86`, **10,920-byte** runtime mip prefix.

The validator produced two byte-identical **4,176-byte** GLBs, SHA-256 `0022bfc6b77f885931c37e00fb1ce995c74bdc3ab49ea8cfc1ab83e19a145d08`, and two byte-identical **2,024-byte** JSON reports, SHA-256 `9c10e7ec8be776550e010ee30faebb84cd67f109ce936d1c58e202b4c6242c85`. Those artifacts remain unpublished.

### Tool release and publication boundary

[Issue #44](https://github.com/deucebucket/infamous-xpp-textures/issues/44) is closed **COMPLETED** through merged [PR #45](https://github.com/deucebucket/infamous-xpp-textures/pull/45), merge [`87f0dc060bd0dd5dce6993b2f9b018c32e01c901`](https://github.com/deucebucket/infamous-xpp-textures/commit/87f0dc060bd0dd5dce6993b2f9b018c32e01c901). The release passed **119 tests**. Its wheel is **102,726 bytes**, SHA-256 `8a424234f3a2801c4cfb12c6d22669fe37d635d7e558d63343193bd24ea79118`.

The deterministic allowlist is **501 lines / 32,565 bytes**, SHA-256 `d5aa557786472068f197d84b003a59c1cb8b69bcd54e4c785d97b5090663400d`. Runtime input is fail-closed at **512 entries / 40 KiB**. Neither the allowlist, GLBs, JSON reports, captured payloads, nor private paths are published.

The four public images are progress evidence at normal resolution. They do not trigger or replace the full-Zeke 4K gate.

## Current model-lane negative — texture-bound capture selected a dummy texture

The first completed texture-bound topology capture carried one runtime draw through the strict exporter and into Blender, but it did **not** identify Zeke or any recognizable character component. The selected texture was a shared-looking **1×1, 8-byte, format `0x86`** identity, so enabled-slot matching produced a false positive.

![Foreground proof that the texture-bound capture completed in the intended game scene](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-texture-bound-capture-foreground.png)

### RR — Really Readable rundown

- **What happened:** event 1 used a 31-target texture allowlist and selected one draw with **66 unsigned 16-bit indices**, **3 interleaved blocks / 5 attributes**, and **133 captured vertices**. After normalizing its nonzero `range_first=7` into the local captured slice, the strict exporter accepted **22 / 22 nondegenerate triangles**.
- **What it means:** the runtime-capture-to-export-to-Blender pipeline works end to end for the selected draw. The three quick renders below show disconnected, unrecognizable triangles; they are **not Zeke, a full character, or a proved body part**.
- **Why it was a false positive:** the bound texture SHA-256 `6e1395fcd6729a616dfded8fd8f67e5553c9889b77bd47f177796536213cc118` is BCUS descriptor **22** and NPUA descriptor **25**. Its tiny identical payload looks like a dummy or shared utility texture. Shader sampling and object ownership were already unproved, so an enabled texture slot was not enough to establish character identity.
- **What the next test proves:** remove tiny and dummy-like identities from the allowlist, then repeat the bounded visible-scene capture. A new candidate must have a meaningful texture identity and recognizable topology before it can advance the Zeke assembly lane.

![Quick Blender angle 1: disconnected false-positive triangles](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-texture-bound-false-positive-angle-01.png)

![Quick Blender angle 2: disconnected false-positive triangles](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-texture-bound-false-positive-angle-02.png)

![Quick Blender angle 3: disconnected false-positive triangles](/deucebucket/infamous-xpp-textures/wiki/assets/20260822-texture-bound-false-positive-angle-03.png)

The exporter produced two byte-identical **4,820-byte** GLBs, SHA-256 `8173ecffba7be750f2c0f443468653d97914bbeaa98f69d35fdd38a8cfe40124`, and two byte-identical **1,950-byte** JSON reports, SHA-256 `bd0c52cea82cf5df882846807ab83f3325c4ae1bc98f2d199bdf608d733b8428`. Those local geometry artifacts remain unpublished.

The Blender tool state moved **present-unwired → reused Flatpak Blender → returned-with-evidence**. An initial `EEVEE_NEXT` engine-enum invocation was a narrow setup failure; using Blender 5.2's accepted `BLENDER_EEVEE` enum completed the three quick renders. This does not change the render policy: partials publish immediately at quick normal resolution, while the first new-policy 4K render remains reserved for fully assembled, textured Zeke—head, hair, body/skin, clothes, and gear together.

Published image receipts:

- Foreground: **1,514,569 bytes**, SHA-256 `b78a361c652cf5f3237f7c7aa77ac82397603bbeebe3ee10c2d6695b197b4a60`
- Angle 1: **851,566 bytes**, SHA-256 `4a8094b09cb2e3b8ca5245e7a7477fa3a524da2683387a0d37ff55cfa7c4a1b6`
- Angle 2: **859,298 bytes**, SHA-256 `e8bedd614e368912a935345d6c59601453f79299cba81036ad774a2ccf4b2b39`
- Angle 3: **849,717 bytes**, SHA-256 `11585ddea9bc9274c275c0194032bcfa1fec987309a8767c2448d0ecc16f0ffb`

## Current cross-build result — xpp-tool 2.9 proves location-independent character matches

[`xpp-tool` 2.9.0](https://github.com/deucebucket/infamous-xpp-textures/pull/43) adds a **cross-build character oracle**: a strict comparison that recognizes the same logical texture and character contracts across owned builds without assuming that descriptor numbers or file locations stayed fixed. [Issue #42](https://github.com/deucebucket/infamous-xpp-textures/issues/42) is closed **COMPLETED** through merged [PR #43](https://github.com/deucebucket/infamous-xpp-textures/pull/43).

### RR — Really Readable rundown

- **What happened:** all **31 / 31** texture descriptors matched uniquely even though every descriptor moved to a different index. All **16 / 16** character contracts also matched after location-only fields were removed from the comparison.
- **What it means:** the exact texture allowlist can be reused across the two builds, but descriptor numbers cannot. The character topology contracts can likewise be recognized by their structure and identity rather than by where they happened to be stored.
- **Why the result is bounded:** this proves cross-build matching, not a decoded or editable character. Repack, export, and injection authorization remain **false**. A rejected preliminary report exposed a tuple-versus-list normalizer bug; it is setup/tool evidence, not negative evidence about the character data.
- **What the next test proves:** decode one complete retail character vertex stream and correlate its packed data, runtime arrays, topology, and owner. That is the next gate toward model reconstruction; this oracle alone does not produce a render.

### Exact evidence

- Texture mapping: **31 / 31 unique**, **31 reordered**, **0 missing**, **0 ambiguous**. Each build supplied **852 identities** and **536 unique exact hashes**.
- Character mapping: **16 / 16 unique**, **0 missing**, **0 ambiguous**; totals were **7,453 descriptor-local vertices**, **30,429 indices**, **10,143 triangles**, and **48 packed streams**.
- Determinism: two owned-build reports were byte-identical. Each was **6,704 bytes**, SHA-256 `b2118d39965f127cb7073a6e1bbb23f916a2846d49fa7281ec5b8af749c4bfa8`.
- Verification: **102 tests** passed. The `xpp-tool` 2.9.0 wheel is **99,761 bytes**, SHA-256 `e55dc61bab87f8023ff41f784e689e8d4b247a9b12edb5a257bfa92e93e9d74a`.
- Source: feature [`f677ce9f0d921b58dda36178f57dce10d926f0ad`](https://github.com/deucebucket/infamous-xpp-textures/commit/f677ce9f0d921b58dda36178f57dce10d926f0ad), merge [`469d2b0d1191709603c8224ad198aa2ef9c2cb00`](https://github.com/deucebucket/infamous-xpp-textures/commit/469d2b0d1191709603c8224ad198aa2ef9c2cb00), and [completed self-review](https://github.com/deucebucket/infamous-xpp-textures/pull/43#issuecomment-5382646818).

The raw reports, private paths, archive and license details, and proprietary data remain unpublished. No render exists for this checkpoint because a screenshot cannot prove location-independent contract matching.

## Current model result — first runtime-complete Zeke geometry component

The first component-level chain now closes from a proven `male_base_Zeke.xpp` record through its exact runtime index and position payload to Blender: **record 533752 is Zeke's hair component**, with **184 vertices and 294 triangles**. Runtime index identity begins `231100e4…`.

The runtime-complete export uses that exact index plus **three captured vertex streams**. One of sixteen known geometry targets is now complete; the other **15** remain open for bounded scene and LOD coverage in [assembly issue #36](https://github.com/deucebucket/infamous-xpp-textures/issues/36). UV/texture binding, honest retail/4×/authored-PBR material modes, and the final full-model 4K policy are tracked separately in [issue #37](https://github.com/deucebucket/infamous-xpp-textures/issues/37).

![4K neutral-material render of the proven Zeke hair component](/deucebucket/infamous-xpp-textures/wiki/assets/zeke-hair-record-533752-first-4k-public.png)

### RR — Really Readable rundown

- **What happened:** the exact package record, runtime index, and three captured vertex streams produced a coherent hair-shell mesh in Blender 5.2.0.
- **What it means:** one real Zeke geometry component now has an end-to-end evidence chain. This is stronger than the earlier unattributed diagnostic fragment.
- **Why this is not a full model:** the mesh has **zero UV layers and zero armatures** and uses a neutral diagnostic material. Retail material ownership, skinning, rigging, the rest of Zeke, 4× textures, and injection remain unproved.
- **What the next test proves:** continue publishing component and progress renders immediately at quick normal resolution. The first new-policy **4K** image is a 3840×2160 render of one fully assembled, textured Zeke containing his head, hair, body/skin, clothes, and gear—not a requirement to render every fragment at 4K.

[Sanitized component summary](/deucebucket/infamous-xpp-textures/wiki/assets/zeke-record-533752-first-4k-summary.json): **703 bytes**, SHA-256 `b44f8b695277df33f073640539e9762fee249159bf645d87f2b9f624bbc73f47`. The 3840×2160 PNG is **6,262,555 bytes**, SHA-256 `e5b1d121605c5e093da5408fc93dbd167d6a75f12b863ef1db5e92c774a6e6e9`.

The first hair partial was rendered at 4K before this policy was corrected and remains as a historical artifact. Once full assembly exists, publish the first 4K immediately; then add closeups, multi-angle shots, a turntable, a 4×-texture mode, and a clearly labeled authored-PBR mode progressively. None of those images gates any other artifact or wiki evidence.

**4× textures and 4K output are separate concepts.** “4×” describes the source texture scale relative to retail assets. “4K” describes the final 3840×2160 output canvas. A model can use retail textures on a 4K canvas, or 4× textures on a smaller canvas.

## Current tooling — xpp-tool 2.8 validates runtime-only draw bundles

[`xpp-tool` 2.8.0](https://github.com/deucebucket/infamous-xpp-textures/pull/39) adds `runtime-topology-diagnostic-export`. It accepts a complete immutable runtime capture bundle, validates every declared file and bound, reconstructs the descriptors, and produces a deterministic diagnostic GLB for Blender without pretending the draw's owner or semantics are known.

### RR — Really Readable rundown

- **What happened:** one owned proof bundle exported twice to byte-identical **6,064-byte** GLBs, SHA-256 `719bebeccb722023f465b7eb37bf751652e82e202f730595ca753f2ee575426d`. Blender 5.2.0 imported exactly **one mesh / 184 vertices / 294 polygons / zero UV layers / zero armatures**.
- **What it means:** a runtime-only draw can be inspected in Blender before its XPP owner is proved, while keeping that missing ownership visible instead of guessing it.
- **Why it is bounded:** the input directory and exact file set must be regular and non-symlinked; descriptors, payload sizes and hashes, indices, and triangle bounds are reconstructed and checked. The position input is an explicit finite float32×3 hypothesis, not a discovered semantic.
- **What the next test proves:** [issue #24](https://github.com/deucebucket/infamous-xpp-textures/issues/24) continues packed-stream correlation, [issue #36](https://github.com/deucebucket/infamous-xpp-textures/issues/36) assembles proved components, and [issue #37](https://github.com/deucebucket/infamous-xpp-textures/issues/37) binds UVs, textures, and honest retail/4×/authored-PBR material modes.

No new render was created for this tooling checkpoint. The GLBs, reports, capture bundle, payloads, and private paths remain unpublished.

## Tooling foundation — one exact draw reaches Blender as diagnostic geometry

[`xpp-tool` 2.7.0](https://github.com/deucebucket/infamous-xpp-textures/pull/35) can export one exact hash-bound RSX draw as a deterministic diagnostic GLB—a compact binary 3D interchange file—for local Blender inspection. Blender 5.2.0 LTS imported the proof case as **one mesh, 26 vertices, 24 triangles, zero UV layers, and zero armatures**.

![Sanitized Blender diagnostic render showing two disconnected geometry islands](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/zeke-record-536488-diagnostic-render.png)

### RR — Really Readable rundown

- **What happened:** one exact draw exported twice identically, imported into Blender, and rendered as two disconnected geometry islands. Exact topology and payload identity are proven.
- **What it means:** the XPP/RSX research now has a reproducible visual-inspection bridge into Blender. It displays the captured draw honestly instead of pretending one fragment is a finished character.
- **Why this is limited:** treating attribute 0 as position was an explicit caller-supplied hypothesis, not a discovered semantic. There are no proved UVs, retail materials, skin weights, skeleton, rig, 4× textures, full-character assembly, or game injection.
- **What the next test proves:** inventory all exact Zeke draw pieces, classify their streams, and bind each piece to its XPP wrapper, LOD, material, joint palette, and skeleton owner before attempting a complete rigged export.

[Sanitized Blender import summary](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-blender-import-summary.json): **653 bytes**, SHA-256 `a876fb029f2a79db3e3fb003683d1cbf9398f75ede1478a18d1130d8c3c69bf6`. The published 1600×1000 PNG has the exact accepted pixels with local metadata removed: **1,201,487 bytes**, SHA-256 `9fbaa3ab4264f3700bb0f635e088a03982c2e2ad21121a3c9ab8acd454864a6a`.

## Prior texture-tooling result — one texture rebased onto the NPUA80480 target

[`xpp-tool` 2.6.0](https://github.com/deucebucket/infamous-xpp-textures/pull/33) can now transfer one explicitly selected texture change between builds while preserving the target package as the base. The offline output passed structural validation and a complete packed-profile audit. It is install-ready evidence, but it was **not installed or tested at runtime**.

### RR — Really Readable rundown

- **What happened:** the source candidate changed all **85 texture chains**, not just the promoted one: **84** were same-size re-encodes and **1** was the intended promotion. Explicit one-record selection mapped that promotion to a **different target ordinal** by exact retail texel-chain bytes plus texture shape.
- **What it means:** the tool preserved the other **84 target-owned NPUA80480 textures** instead of overwriting them with source-build encodings. The selected target gained **16 chain bytes** while its padded-chain and package sizes stayed unchanged.
- **Why:** a **cross-build rebase** carries only the intended texture edit onto the target's own package. Descriptor position is not identity; exact retail chain content plus dimensions, format, faces, and mip shape are used to find the target record.
- **What the next test proves:** a protected install and runtime run must still prove loading, scene use, visual correctness, and rollback. Offline structural success is not runtime proof.

[Sanitized aggregate rebase proof](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-npua-cross-build-texture-rebase-summary.json): **1,754 bytes**, SHA-256 `e5f58cf82575acbc0816d942110377ed9ce69283bfb6fc296f66edf5c1ca5d98`. It contains aggregate counts, deltas, slot results, and generic identity-method labels only.

## Prior tooling result — NPUA80480 routing is slot-qualified and fail-closed

[`xpp-tool` 2.5.0](https://github.com/deucebucket/infamous-xpp-textures/pull/31) now routes packed-profile replacements by archive slot and exact manifest-relative path. One zero-change NPUA80480 replacement passed the complete structural build and audit while the unselected archive remained byte-identical. No live install or emulator run was performed.

### RR — Really Readable rundown

- **What happened:** one explicitly routed replacement rebuilt only its selected slot. The full profile audit covered **2,744 entries including manifests / 2,742 payload entries**. Chain, padded-chain, and package deltas were all **0 bytes**, with **0 promoted records**.
- **What it means:** the tool can now distinguish identically named packages that live in different archive slots. The older flat layout still works when one basename has exactly one owner across the whole profile.
- **Why:** `install1` and `install2` are separate packed namespaces. An exact manifest-relative path resolves a duplicate inside one slot; a wrong slot, ambiguous match, or duplicate target now fails before output publication.
- **What the next test proves:** a separately authorized, NPUA80480-native content change must pass the same routing and structural gates before a protected install and runtime test can establish scene use. This zero-change proof does not claim a visible mod.

[Sanitized aggregate routing proof](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-npua-slot-qualified-routing-summary.json): **861 bytes**, SHA-256 `d0de5194255e1b42dee06425f494b729470112e4bd3f800c17bcbb02bef8705d`. It contains only slot labels, aggregate counts, byte deltas, and pass/fail booleans.

## Prior tooling result — cross-build oracle rejects direct package transfer

[`xpp-tool` 2.4.0](https://github.com/deucebucket/infamous-xpp-textures/pull/29) can now compare two owned packed profiles without exposing package names or payload identities. The first BCUS98119-to-NPUA80480 oracle found the same supported PSARC container contract, but **0 / 2,296** slot-qualified shared packages were byte-identical. Direct transfer is therefore unauthorized.

### RR — Really Readable rundown

- **What happened:** BCUS contained **2,296** package entries and NPUA contained **2,742**. All 2,296 slot-qualified shared packages changed; **2,034** retained the same uncompressed size. NPUA also has **446** extra packages and **444** basenames duplicated across its two archive slots.
- **What it means:** the two releases organize a large common catalog through the same kind of PSARC, but the package bytes are release-specific. A matching short filename—or even a matching size—is not permission or proof that a BCUS replacement can be copied into NPUA.
- **Why:** **slot-qualified routing** identifies a package by both its install archive (`install1` or `install2`) and its complete manifest name. That matters because NPUA intentionally repeats hundreds of basenames across slots; basename-only routing could select the wrong target.
- **What the next test proves:** a separate NPUA-native routing gate must rebuild and validate each replacement against its exact target slot and full manifest identity before any runtime test. It must not reuse BCUS payloads by assumption.

[Aggregate oracle report](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-npua-cross-build-oracle.json): **3,647 bytes**, SHA-256 `23c8aa9856a91123f7fe7e3296851e14f2ced9ebb1f9f9230a176741decd8640`. The report contains aggregate counts and container parameters only—no package names, payload hashes, archive hashes, license data, or local paths. No install, extraction, or live emulator run was performed.

## Prior model-lane result — stable half-float attr0 pool does not match known Zeke topology

The latest sanitized checkpoint for open [issue #24](https://github.com/deucebucket/infamous-xpp-textures/issues/24) binds the prior half-float3 inventory to stable vertex, index, and descriptor identities while Zeke is visibly present.

![Accepted half-float identity census visibly covers Zeke](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-half-identity-foreground.png)

### RR — Really Readable rundown

- **What happened:** five frames reconciled **150 candidates = 150 entries = 150 rows**, exactly **30 per frame**, and found **13 stable vertex/index/descriptor identity triples** present in every frame.
- **What it means:** the 13 stable half-float attribute-0 identities have **0 exact hash overlap** and **0 index-size overlap** with the **16 known Zeke XPP topologies**. They are eliminated as known-Zeke topology candidates for this scene.
- **Why this is not model proof:** the screenshot proves visible Zeke scene coverage, not ownership. The known Zeke draw remains a separate five-array binding with float32 attribute 0 and half-float3 attribute 9. Semantics, skeleton ownership, export, and injection remain unknown.
- **What the next test proves:** an offline correlator must reconstruct the known five-array Zeke draw and join it to skeleton, joint palette, weights, bind transforms, and material ownership.

[Sanitized deterministic aggregate](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-half-identity-aggregate.json): **2,712 bytes**, SHA-256 `da96a2c86277c42a8d669e48efdcde9ade2e1c1bd0e88b0ac6699f96670bcc28`. No mutation, performance improvement, HD result, model ownership, export, or injection is claimed. The current tool release is **2.7.0**; parent issue #24 remains open.

## Prior runtime result — excluded visible formats are a bounded half-float3 pool

The preceding inventory classified every bounded attribute-0 record excluded before float32×3 as half-float3 with a 6-, 10-, or 16-byte stride. The identity census above completed that proposed gate and excluded its 13 stable identities from the known Zeke topology set. See the [full dev-log entry](XPP-PSARC-Research-and-Dev-Log#2026-08-22--parent-issue-24-visible-format-inventory-finds-a-half-float3-pool).

## Prior runtime result — tested context does not split the 60-position use

**Resolved next gate:** the format inventory found exactly 134 half-float3 records in the accepted scene. The next step is read-only identity binding inside that family.

The latest checkpoint for open [issue #24](https://github.com/deucebucket/infamous-xpp-textures/issues/24) tested whether the repeated 60-position identity splits under shader/transform context. It does not: every eligible use inside a frame shared the same tested context.

![Foreground context census visibly covers Zeke](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-context-census-foreground.png)

### RR — Really Readable rundown

- **What happened:** five frames accepted **8,756 eligible occurrences** but emitted one context each: **1048/1, 1930/1, 1925/1, 1926/1, and 1927/1**. Every repeated use shared its frame's vertex-program, fragment-register, and transform-constant identities.
- **What it means:** the idea that visible Zeke is a later use under a different tested shader or transform context is rejected for this 60-position identity.
- **Why the conclusion is narrow:** every entry was occurrence 1 and the 512-entry cap never truncated a frame. The screenshot visibly covers Zeke, but the upload's object/pass ownership remains **unknown**.
- **What the next test proves:** stop canarying this identity and inventory attribute-0 formats rejected before float32×3—type, components, stride, frequency, and range—before selecting another bounded target.

[Sanitized aggregate summary](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-context-census-summary.txt): **2,836 bytes**, SHA-256 `7d008162d2dd98da93303018371f367c5e9705b3458a6453da64346413946ff9`. No mutation, performance improvement, or HD result is claimed. `xpp-tool` remains **2.3.0**, parent issue #24 remains open, and semantic/export/injection gates remain false.

## Prior result — occurrence deduplication exposed the context question

**Correction from the context census:** all repeated 60-position uses inside a frame share the tested vertex-program, fragment-register, and transform-constant context. The later-different-context Zeke hypothesis is rejected for this identity.

The prior checkpoint proved the old census filters saw thousands of compatible uses. Its per-frame identity key reduced roughly 1,910 occurrences to one emitted entry.

![Coverage census shows normal Zeke in the exact 2:28 window](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-census-coverage-foreground.png)

### RR — Really Readable rundown

- **What happened:** five frames contained **9,551 eligible float32×3 occurrences** but only five emitted identities.
- **What it means:** the prior first-use canary did not cover every later occurrence sharing the identity.
- **Why:** exact vertex, index, and descriptor identity collapsed **9,546** later occurrences.
- **What the next test proved:** the follow-up context census found no within-frame program/transform split for the 60-position identity, so the search now moves to read-only inventory of other attribute-0 formats.

[Prior sanitized aggregate summary](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-census-occurrence-summary.txt): **3,246 bytes**, SHA-256 `728b2f37ad492bbb5dd885b3966351f347ccc6907d944c073dca9d28f13e57fa`.

## Prior result — all 325 slots of the first matching occurrence covered

**Correction from the coverage counters:** the three windows covered the first matching occurrence, not every later use sharing the identity. The screenshots remain valid first-use negatives; visible ownership across later occurrences is unresolved.

The latest checkpoint for open [issue #24](https://github.com/deucebucket/infamous-xpp-textures/issues/24) divided one exact 325-slot candidate into three bounded windows. Every slot was changed across accepted foreground runs while Zeke remained visually normal.

![Final 256–324 window shows Zeke visibly normal](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-partial-canary-256-324.png)

### RR — Really Readable rundown

- **What happened:** windows **0–127**, **128–255**, and **256–324** changed **128 / 128 / 69 components** and **512 / 512 / 276 bytes** per event. Each completed three exact events.
- **What it means:** the partial-window diagnostic works without raising the 512-byte ceiling, but the complete 325-slot candidate is not Zeke's visible position stream in this rooftop scene.
- **Why the rejection is scoped:** the buffer may still feed an off-screen, depth, shadow, collision, or other pass. Its ownership remains unknown.
- **What the next test proves:** broaden the visible-consumer census beyond the first eligible draw, then correlate new candidates with the known packed-input-to-GPU shapes before another canary.

[Sanitized aggregate summary](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-partial-canary-summary.txt): **3,981 bytes**, SHA-256 `cae7215db7f0cf5b705606c21968a1a47ca8dfda8af61e2843b2cc9290295ad7`. No FPS improvement or HD result is claimed. `xpp-tool` remains **2.3.0**, parent issue #24 remains open, and semantic/export/injection gates remain false.

## Prior runtime result — stable 60-vertex candidate is a visual negative

The first timing-corrected follow-up for open [issue #24](https://github.com/deucebucket/infamous-xpp-textures/issues/24) changed the exact stable 60-vertex candidate three times across **151 ms**. The mechanism passed, but both inspected automatic frames show normal Zeke.

![Automatic canary frame shows Zeke centered and visually normal](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-zeke60-canary-frame1.png)

### RR — Really Readable rundown

- **What happened:** three exact events changed all **60 Z components / 240 bytes** in temporary upload copies. Each replacement had SHA-256 `57d428e2…`.
- **What it means:** the 60-vertex / 114-index consumer is rejected as an obvious visible-Zeke geometry target under this mutation in this scene.
- **Why the rejection is narrow:** the consumer could feed off-screen, occluded, tiny, depth-only, or visually insensitive geometry. The aligned read-only reference is from a separate run, so it is not a pixel-identical A/B control.
- **What the next test proves:** retain the full 325-vertex identity gate but cap mutation at **128 components / 512 bytes**. Contract tests must pass before that frame-1 canary runs.

[Sanitized aggregate summary](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-zeke60-canary-summary.txt): **3,324 bytes**, SHA-256 `a507cebb1139c873995e22bc37a07aff5844681ef820c7a3eea12e0e3ed50f54`. No performance improvement or HD result is claimed. `xpp-tool` remains **2.3.0**, parent issue #24 remains open, and semantic/export/injection gates remain false.

## Prior runtime result — corrected Zeke window narrows the search to two consumers

The latest sanitized checkpoint for open [issue #24](https://github.com/deucebucket/infamous-xpp-textures/issues/24) captured five frames across the active 2:28 Zeke window. It found one 325-vertex pair on frame 1 and one exact 60-vertex pair repeated on frames 2–5.

![Foreground frame with Zeke centered in the corrected census window](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-zeke-window-census-foreground.png)

### RR — Really Readable rundown

- **What happened:** five frames completed from **2:27.794 through 2:28.214** with Zeke visibly centered. Frame 1 recorded **325 vertices / 1,545 indices**; frames 2–5 repeated **60 vertices / 114 indices**.
- **What it means:** the previous runtime canary sampled near 2:39, about **11 seconds late**. Correcting the timing found a different, stable set of active main-memory indexed triangle consumers.
- **Why this is not Zeke identity proof:** timing and structural family make one or both pairs plausible Zeke contributors, but being drawn while Zeke is visible does not identify object ownership.
- **What the next test proves:** separate exact canaries at the same 111-second gate can test the 325-vertex and 60-vertex pairs. Only an attributable visual change can bind either one to Zeke.

[Sanitized aggregate summary](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-zeke-window-census-summary.txt): **3,134 bytes**, SHA-256 `1f1c8d5a846b778c777b3197c2d00b93288569424dde37abd6102e50f35bc5af`. `xpp-tool` remains **2.3.0**, parent issue #24 remains open, and semantic/export/injection gates remain false.

## Prior runtime result — repeated consumer visually rejected in this scene/window

The first hash-gated follow-up for open [issue #24](https://github.com/deucebucket/infamous-xpp-textures/issues/24) changed all 128 candidate Z components on three consecutive flips. The temporary-copy mechanism passed, but Cole, Zeke, and the obvious rooftop geometry remained intact.

![Canary frame shows intact Cole, Zeke, and rooftop props](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-consumer-canary-frame.png)

### RR — Really Readable rundown

- **What happened:** flips **3490–3492** each changed **128 components / 512 bytes** in a private upload copy. The three-event window finished in **205 ms**.
- **What it means:** the repeated 128-vertex consumer is rejected as the visible character/model position stream for this exact rooftop scene and timing.
- **Why the rejection is scoped:** it could feed off-camera/occluded geometry, a depth or non-color pass, or an attribute not used as final clip position. Those are inferences, not proven identities.
- **What the next test proves:** test the other census candidate or broaden the census to compressed, multi-attribute, and color-contributing position formats.

[Sanitized aggregate summary](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-consumer-canary-summary.txt): **2,458 bytes**, SHA-256 `8e4b4483f9ecd24157d72eceafadc91206f3c6cce8fbd881c281c845340e01b6`. No performance improvement or whole-scene identity is claimed. `xpp-tool` remains **2.3.0**, parent issue #24 remains open, and semantic/export/injection gates remain false.

## Prior runtime result — visible frames reduced the search to two consumers

The latest checkpoint for open [issue #24](https://github.com/deucebucket/infamous-xpp-textures/issues/24) recorded three consecutive completed flips during real Cole/Zeke rooftop gameplay. Three entries collapsed to two exact index/vertex consumer identities; a 128-vertex identity repeated unchanged in frames 2 and 3.

![Screenshot-linked census frame with Cole and Zeke visible](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-consumer-census-frame1.png)

### RR — Really Readable rundown

- **What happened:** flips **3641–3643** completed with one census entry each. Three screenshot requests produced two saved files because adjacent requests coalesced at presentation.
- **What it means:** the model search now has two consumers taken directly from visible frames instead of an upstream source-lineage guess. The repeated 128-vertex identity is the strongest first canary target.
- **Why this is not character identification:** both Cole and Zeke—and other scene objects—are visible. A repeated consumer proves stability, not which object it draws.
- **What the next test proves:** a strict hash-gated temporary-copy canary can target the repeated identity first. Only an attributable screenshot change can assign a character or mesh label.

[Sanitized aggregate summary](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-consumer-census-summary.txt): **2,597 bytes**, SHA-256 `4dbada814f29e561875ffc56a8a00d3dd1e9a53e12966a3cf20a353a650ebd55`. `xpp-tool` remains **2.3.0**, parent issue #24 remains open, and semantic/export/injection gates remain false.

## Prior runtime result — the tracked 324-byte range is not visible character positions

The latest bounded checkpoint for open [issue #24](https://github.com/deucebucket/infamous-xpp-textures/issues/24) tested the tracked lineage range while characters were actually visible. A four-draw window produced three normal Cole frames after all 27 candidate Z components were changed in each temporary upload copy.

![Third automatic frame shows Cole normally during the bounded range test](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-position-run7-frame3.png)

### RR — Really Readable rundown

- **What happened:** one-float tests first missed the visible character, then fired with visible Zeke but stayed visually silent. A 27-component test also showed normal Zeke. The final bounded test accepted **four** mutations over **1.535 seconds** and saved three normal Cole frames.
- **What it means:** the tracked 324-byte range is not the visible character-position stream. The earlier one-frame screenshot-timing explanation is ruled out.
- **Why:** source lineage or allocation reuse can lead to a later vertex upload without proving that the bytes belong to the model visible in the frame.
- **What the next test proves:** a visible-frame index/vertex consumer census will link aggregate buffer hashes and descriptors to screenshot time before another mutation is attempted.

[Sanitized aggregate summary](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-visible-position-range-summary.txt): **2,434 bytes**, SHA-256 `eae1ed7e01cf61c41d030fe513ce3ff912227354c058a6000c2546b1732524d7`. No runtime address, private implementation detail, raw trace, payload, or game data is published. `xpp-tool` remains **2.3.0**; semantic, export, and injection gates remain false.

## Prior runtime interpretation — SPU bind-pose arrays change before RSX upload

The runtime checkpoint for open [issue #24](https://github.com/deucebucket/infamous-xpp-textures/issues/24) now follows the known SPU output into later vertex-upload overlap. The original arrays do not survive there intact.

![Foreground gameplay during the current-run byte-survival checkpoint](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-rsx-survival-run3-gameplay.png)

Screenshot: **1,258,572 bytes**, SHA-256 `3e26dfb42cd7f986cca27a2d31f82973fcf1f399610a5f10ffc794bd934bf4a5`. It proves foreground reachability, not HD rendering or model deformation.

### RR — Really Readable rundown

- **What happened:** six exact SPU outputs were tracked into **64** bounded RSX upload overlaps. None kept a complete target array. The two 324-byte candidates retained at most **111** and **109** bytes; companion arrays retained only **3** and **1** bytes.
- **What it means:** the SPU result is an earlier, bind-pose-like stage. The game transforms or overwrites it before the final GPU upload.
- **Why:** this explains why exact strong replacement at the SPU boundary could leave the picture unchanged. The finding points to pipeline stage order—not a PS3 memory cap or malformed XPP container.
- **What the next test proves:** a disabled-by-default one-float canary in the private final upload copy can prove whether that last boundary controls the visible draw without changing guest memory.

Across the three bounded runs, exact cross-run target search returned **0 / 5**, live tracking retained **6 / 6** ranges with **64** overlaps and zero full exact matches, and current-run survival remained partial. The descriptive mean / median FPS values were **22.664 / 22.705**, **12.901 / 13.195**, and **14.764 / 15.045**; observer workload differs, so these are not a performance comparison.

- [Sanitized aggregate summary](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-rsx-byte-survival-summary.txt): **2,118 bytes**, SHA-256 `8a0578cc8fdce884e976c89dabad539e9ace8c634b230ddc2b8708d4e412cf7d`
- [Run 1 metrics](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-rsx-survival-run1-metrics.csv) · [run 2 metrics](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-rsx-survival-run2-metrics.csv) · [run 3 metrics](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-rsx-survival-run3-metrics.csv)

No runtime address, focused trace, candidate blob, captured payload, game data, or private source link is published. `xpp-tool` remains **2.3.0**; semantic, export, and injection gates remain false.

## Prior tooling result — all five RSX vertex arrays round-trip exactly

`xpp-tool` 2.3.0 adds the missing `cmp32` decoder and exact byte reconstruction. All five vertex arrays bound to the visible Zeke draw are now numerically readable and byte-rebuildable; unsupported numeric arrays are down to zero.

### RR — Really Readable rundown

- **What happened:** the final two arrays' packed 32-bit words now decode into signed 11/11/10 normalized components with W fixed at 1, then encode back to their exact source words. Numeric coverage is **5 / 5**.
- **What it means:** every active vertex tab in this draw can be read as numbers and rebuilt without changing a byte. This still does **not** tell us whether a tab is a position, normal, texture coordinate, joint, or weight.
- **Why:** the implementation follows the pinned RPCS3 vertex-fetch bit split and sign-extension behavior, then requires exact source/reconstruction hashes. Malformed declared layouts fail closed.
- **What the next test proves:** parent issue #24 will correlate the three compressed XPP streams with the complete RSX numeric arrays while accounting for decompression, blend shapes, skinning, compression, and output stages.

No new screenshot accompanies this result. A screenshot cannot prove numeric decoding or byte identity. The earlier rooftop image remains evidence for the prior visible-draw gate only.

Exact checkpoint: two local version-6 reports are each **24,794 bytes**, SHA-256 `f785908e727146e2430b79f3a20c432ced4fd60cbd434a5336183f983f9c7696`, and byte-identical. Numeric round trips: **5**; unsupported arrays: **0**; numeric coverage complete: `true`. Stream zero remains exact at SHA-256 `944f0eac05297fc4a7b1aa98d1a7fe82f6f70959d001e2c0c4890f5596badc97`. Reports and game data remain outside Git.

Exact visible-draw checkpoint: record `0x82fa8`, **24 triangles**, **26 vertices**, 144-byte index SHA-256 `d175b90f5f9eaf53fb68f52ba7159f3dbe1f671cfaa3cb11ecacb29b91f20e4f`, location 0 address `0x00850400`, replay command **47,555**, method word `0x00041808` (`NV4097_SET_BEGIN_END`, offset `0x1808`), value `0`.

## Follow the work

- [XPP / PSARC Research and Dev Log](XPP-PSARC-Research-and-Dev-Log) — complete format findings, screenshots, audits, failures, and reproduction
- [A21 investigation issue #3](https://github.com/deucebucket/infamous-xpp-textures/issues/3) and [runtime correction](https://github.com/deucebucket/infamous-xpp-textures/issues/3#issuecomment-5368928300)
- [Runtime-index issue #8](https://github.com/deucebucket/infamous-xpp-textures/issues/8) and [merged PR #10](https://github.com/deucebucket/infamous-xpp-textures/pull/10)
- [Completed Zeke canary issue #11](https://github.com/deucebucket/infamous-xpp-textures/issues/11#issuecomment-5369235109)
- [Runtime-bundle issue #12](https://github.com/deucebucket/infamous-xpp-textures/issues/12#issuecomment-5369234942) and [merged PR #13](https://github.com/deucebucket/infamous-xpp-textures/pull/13)
- [Rigged-character pipeline issue #9](https://github.com/deucebucket/infamous-xpp-textures/issues/9#issuecomment-5369466475) — phase 1 report merged; full conversion remains open
- [Completed character-report issue #14](https://github.com/deucebucket/infamous-xpp-textures/issues/14) and [merged PR #15](https://github.com/deucebucket/infamous-xpp-textures/pull/15)
- [Completed draw-binding issue #18](https://github.com/deucebucket/infamous-xpp-textures/issues/18) and [merged PR #19](https://github.com/deucebucket/infamous-xpp-textures/pull/19)
- [Completed vertex-descriptor issue #20](https://github.com/deucebucket/infamous-xpp-textures/issues/20) and [merged PR #21](https://github.com/deucebucket/infamous-xpp-textures/pull/21)
- [Completed vertex-round-trip issue #22](https://github.com/deucebucket/infamous-xpp-textures/issues/22) and [merged PR #23](https://github.com/deucebucket/infamous-xpp-textures/pull/23)
- [Open stream-correlation issue #24](https://github.com/deucebucket/infamous-xpp-textures/issues/24) and [merged stream-zero PR #25](https://github.com/deucebucket/infamous-xpp-textures/pull/25)
- [Completed `cmp32` issue #26](https://github.com/deucebucket/infamous-xpp-textures/issues/26) and [merged PR #27](https://github.com/deucebucket/infamous-xpp-textures/pull/27)
- [Completed cross-build oracle issue #28](https://github.com/deucebucket/infamous-xpp-textures/issues/28) and [merged PR #29](https://github.com/deucebucket/infamous-xpp-textures/pull/29)
- [Completed slot-qualified routing issue #30](https://github.com/deucebucket/infamous-xpp-textures/issues/30) and [merged PR #31](https://github.com/deucebucket/infamous-xpp-textures/pull/31)
- [Completed cross-build texture rebase issue #32](https://github.com/deucebucket/infamous-xpp-textures/issues/32) and [merged PR #33](https://github.com/deucebucket/infamous-xpp-textures/pull/33)

## Runtime research checkpoint — three final arrays found inside one stable SPU output

Parent [issue #24](https://github.com/deucebucket/infamous-xpp-textures/issues/24) now has its first direct packed-input-to-final-byte bridge. Two independent bounded arms produced the same **560-byte** output, and three of the five already documented final RSX arrays appeared inside both copies at identical offsets.

![Controllable rooftop gameplay during the exact-output checkpoint](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-spu-output-gameplay.png)

Screenshot: **1,692,562 bytes**, SHA-256 `3584f3138c11e798b91fabe0c6c5ae7fbabe380570d4a3a28bb400f48d401161`. It proves foreground reachability and scene context, not HD rendering, replacement, semantic binding, or injection.

### RR — Really Readable rundown

- **What happened:** the same 560-byte result repeated in two independent output arms. The **324-byte** final array begins at offset **0**; the two **212-byte** final arrays begin at offsets **336** and **340**.
- **What it means:** the research can now draw a direct byte-exact line from the observed packed-input boundary to **3 / 5** final arrays. The overlapping 336/340 views reproduce the prior stride-8 interleaved layout.
- **Why this is not finished:** the **264-byte** and **268-byte** arrays are missing, same-run output-to-draw consumption is not independently proved, and exact bytes do not name position, normal, tangent, texture coordinate, joint, or weight roles. Injection remains false.
- **What the next test proves:** a bounded search for the two missing arrays, followed by same-run range and timing correlation, can test whether the stable output feeds the selected draw without publishing transfer destinations.

| Contained array | Bytes | Offset | SHA-256 |
|---|---:|---:|---|
| Final array 1 | **324** | **0** | `30b2bec0d2991e04a7e9b62bd178fda808e301d615bc8ea56d55bbd7e5289baf` |
| Final array 2 | **212** | **336** | `364d51ec28c50069380cfa206e72f18ac7b566d524a422bedea8da75d6da5bee` |
| Final array 3 | **212** | **340** | `be8f55005ccf8cf43051c77e4260a174e4681c6066802c204f74a78b039a14b1` |

Full 560-byte output SHA-256: `037553b543866e268a9b183047557d50f5560ebc101f5b420ad0125cf0acf7be`. Both independent copies contained all three arrays, producing **six exact match records**.

- [Sanitized aggregate summary](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-spu-output-summary.txt): **2,485 bytes**, SHA-256 `f29f85dda916824a252b1fc081d300d0e403ef475917ce8f9a75ec578d965a8f`
- [Descriptive metrics CSV](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-spu-output-metrics.csv): **695 bytes**, SHA-256 `b4cccedf3e1c7b8feb1d3b6f12a59713bd006ef631ff88e1fca072da41ee2148`

No focused trace, transfer destination, target blob, captured output payload, game data, or private source link is published. The metrics are descriptive only: **13.373 mean / 13.440 median FPS**, **444.7% mean process CPU**, **1,768,785.6 KiB mean RSS**, and **14.689 W mean slowPPT**. `xpp-tool` remains **2.3.0** with **5 / 5** numeric round trips; semantic, export, and injection gates remain false.

## Runtime negative checkpoint — intact stream zero did not enter the observed SPU path

A subsequent runtime-only test for open [issue #24](https://github.com/deucebucket/infamous-xpp-textures/issues/24) searched the same rooftop scene for the exact contiguous **260-byte** XPP stream-zero block and the two missing final arrays totaling **532 bytes**. Across approximately four minutes it recorded **zero input matches, zero armed windows, zero captured outputs, and zero target matches**.

![Controllable rooftop gameplay during the stream-zero transport checkpoint](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-stream0-gameplay.png)

Screenshot: **1,692,957 bytes**, SHA-256 `999f710e9c043d1896c879d1c13656dd364e6e0419804ef4d5d9028242e03090`. It proves scene parity and reachability, not HD rendering, replacement, or a semantic result.

### RR — Really Readable rundown

- **What happened:** the complete 260-byte stream-zero block never appeared as one exact SPU DMA input in the bounded observer, so no output search was armed.
- **What it means:** this rejects one narrow hypothesis: unchanged stream zero does not use the same intact-block SPU DMA path seen for packed streams 1–3 in this scene. That explains why its two reconstructed final arrays were absent from the positive 560-byte output without invalidating their byte-exact reconstruction.
- **Why this does not identify the real path:** the bytes could travel as smaller fragments, inside a larger transfer, through PPU or RSX copying, or already be resident. Zero intact-block matches do not prove that an SPU never touches them.
- **What the next test proves:** fragment-level matching or PPU/RSX copy-boundary observation can distinguish the remaining transport routes. Attribute semantics and injection remain false.

- [Descriptive metrics CSV](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-stream0-metrics.csv): **700 bytes**, SHA-256 `230e1cce996c21d546846639f64356710976e1de75f1e4392381f0322983fc4e`

The metrics (**28.964 mean / 29.170 median FPS**, **448.7% CPU**, **1,783,986.4 KiB RSS**, **15.035 W slowPPT**) describe this diagnostic run only. They are not comparable to the three-target run because matcher count, target lengths, and match frequency differ. No focused trace, transfer destination, local target blob, captured payload, game data, or private source link is published. `xpp-tool` remains **2.3.0**, and parent issue #24 remains open.

## Runtime canary checkpoint — same-size transport works, visible draw binding does not

A three-run runtime checkpoint for open [issue #24](https://github.com/deucebucket/infamous-xpp-textures/issues/24) substituted the exact 324-byte array inside the stable 560-byte output. The corrected run replaced both bounded transfers, and a final deliberately strong one-float canary repeated both exact replacements. Neither run visibly deformed Zeke.

![Strong one-float canary reached rooftop gameplay but still looked retail](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-output-canary-run3-gameplay.png)

The screenshot looks retail. It proves the strong canary run reached the same controllable scene and supplies a negative visual result; it does not prove that replacement failed, because both modified transfer hashes were logged exactly.

### RR — Really Readable rundown

- **What happened:** run 1 replaced sequence 3 and correctly rejected sequence 4 under the initial single-sequence rule. The corrected explicit `3,4` set replaced both +50 transfers in run 2. Run 3 changed the same one float from `2400.073486328125` to `10000.0` and again replaced both transfers.
- **What it means:** exact same-size transport into both live output copies is proved. The modified 560-byte hashes repeated exactly: `6b2f1e9f82b1234be503486e0e63f1b14f84c542cfe8717d7ff91e6c2c8b5079` for +50 and `4d57e829d8034844d0f0187917e11c8752c03cd9bbb9acbe5e26ed0336246729` for the strong canary.
- **Why the unchanged picture matters:** the +50 and much stronger tests both look retail. That rejects “the first change was only too subtle,” but leaves later copying, transformation, overwrite, unused data, or another object as possibilities. Destination-to-visible-draw consumption and `POSITION` semantics remain unproved.
- **What the next test proves:** follow the written range to its later RSX consumer and move the canary only to the first downstream boundary with an exact draw relationship.

- [Run 1 sanitized summary](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-output-canary-run1-summary.txt): **1,396 bytes**, SHA-256 `dd8eab0b7b1a85c2a30f65054d416aee317626b8a67cae2808031fef2b42c393`
- [Run 2 sanitized summary](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-output-canary-run2-summary.txt): **1,647 bytes**, SHA-256 `cc3cd8f2086cabfee17a302e873a2dee5b12c2f9cbb785b7188d72fed2ad7f2a`
- [Run 3 sanitized summary](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-output-canary-run3-summary.txt): **1,802 bytes**, SHA-256 `850e6ea2054335dec65f5bbce5dde67194f2e0e6a414cc7b7fc9ed2c573b8e1b`
- [Run 2 metrics](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-output-canary-run2-metrics.csv): **691 bytes**, SHA-256 `9d29a6ef716e98317b50db2fe8949917bc4d905cf0ce26754038fdf1e74fb5db`
- [Run 3 metrics](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-output-canary-run3-metrics.csv): **699 bytes**, SHA-256 `b094c6a67a8078c3cd4c3b56570e79f09e0e9228857d8a532e1bbe50eaf663e4`

The metric snapshots are descriptive, not a controlled comparison. No runtime address, raw or focused log, manifest, candidate blob, captured payload, game data, proprietary payload, or private repository link is published. `xpp-tool` remains **2.3.0** with all semantic/export/injection gates unchanged, and parent issue #24 remains open.

## Host replacement bundles — xpp-tool 1.6.0

### RR — Really Readable rundown

- **What happened:** `runtime-bundle` now compares exact retail and candidate XPPs, selects explicit descriptor indices, derives the real BCn runtime mip prefix, and atomically publishes a strict TSV manifest plus hashed payload files.
- **What it means:** the runtime receives only self-consistent records. One line identifies the exact retail upload it may replace and the exact host payload it may use.
- **Why:** the tool validates full XPP structure and retail compatibility, refuses duplicate runtime identities, checks source/candidate shape and pitch, confines the payload to a basename, and hashes every emitted byte. A failed build cannot leave a partial bundle.
- **What the next test proves:** widening from one record to a small, known set tests multi-record stability while preserving an exact evidence trail per texture.

Release proof: [issue #12](https://github.com/deucebucket/infamous-xpp-textures/issues/12), [PR #13](https://github.com/deucebucket/infamous-xpp-textures/pull/13), merge [`6cf0129`](https://github.com/deucebucket/infamous-xpp-textures/commit/6cf0129e7cb7a0c804c357fbcd6b5799d4d7f6ca), source [`dffbe10`](https://github.com/deucebucket/infamous-xpp-textures/commit/dffbe108b228e99a5ab9cc13872976ccd81f1344). The post-merge local suite passes **30/30 game-data-free tests**.

Local one-record evidence fingerprints:

- TSV manifest SHA-256: `cbe824d8564df398fa3387b99aec485a03b8091697187c2d31cead41eabf71a3`
- `bundle.json` SHA-256: `7a7c0d7bd0eca56e743f92a3ce59f10edb03e46be043ddd25d3fdb5c1d550a69`
- Candidate payload SHA-256: `053faf659a4495397146254c5feec6a3078c408f226e6c3e7aa47fe00593a430`

The generated bundle remains local. No game archive, texture payload, generated manifest, or bundle metadata is committed or distributed from the repository or wiki.

## Exact accepted canary

| Property | Retail descriptor 1 | True-2× host candidate |
|---|---|---|
| Runtime SHA-256 | `3fb4415a866040c3ae3c7141aae6bd0efdfb13567e23d6d69486b0e16f23a42d` | `053faf659a4495397146254c5feec6a3078c408f226e6c3e7aa47fe00593a430` |
| Runtime shape | 256×256 BC1, 7 mips | 512×512 BC1, 8 mips |
| Runtime bytes | 43,688 | 174,760 |
| Candidate pitch | — | 1,024 bytes |

Foreground six-sample result: **26.682 mean / 26.670 median FPS**, **1,797,856–1,797,900 KiB RSS**, coarse **96–100% GPU busy**, and active RPCS3 PipeWire **48 kHz stereo**.

## Next texture gate — controlled widening

The one-record Zeke gate is complete. Next, identify what descriptor 1 visibly controls, select a few additional records with retail identities already proven in the target scene, generate a strict bundle, and widen only after exact candidate matches and longer traversal pass.

### RR — Really Readable rundown

- **What happened:** the smallest scene-proven host replacement works end to end.
- **What it means:** the next risk is scale and content identification, not whether one replacement can work at all.
- **Why:** multiple records increase lookup, host upload, memory, cache-lifetime, and visual-validation demands. Content identification is necessary for meaningful matched screenshots.
- **What the next test proves:** controlled batches reveal the first scale or content boundary while keeping the last known-good bundle recoverable.

## Rigged models — read-only compatibility phase merged

`xpp-tool` 1.7.0 adds `character-report`, the first fail-closed phase of [issue #9](https://github.com/deucebucket/infamous-xpp-textures/issues/9#issuecomment-5369466475). It inventories proven retail skinned-XPP topology, validates an owned Fallout 4/76 NIF's container and skin ownership, and writes a deterministic comparison report. [Issue #14](https://github.com/deucebucket/infamous-xpp-textures/issues/14) is closed through merged [PR #15](https://github.com/deucebucket/infamous-xpp-textures/pull/15).

### RR — Really Readable rundown

- **What happened:** the tool can now read the parts of a retail Zeke model and an owned Fallout 76 model that are actually understood, prove their structural counts, and name every missing conversion contract.
- **What it means:** the research has moved from a plan to a reproducible compatibility report. It has **not** produced an injectable model; `injection_authorized=false` is the correct result.
- **Why:** a rigged model is geometry attached to bones through weights, palettes, transforms, materials, and wrappers. Matching a skeleton-shaped structure is not enough to preserve animation safely.
- **What the next test proves:** stage-aware correlation of the three compressed streams with the now-complete numeric arrays can extend the source-to-RSX mapping. Semantic labels remain null until uniquely proved.

Owner-corpus proof stayed local: retail Zeke closes **16/16** topology contracts with **10,143 triangles**, **7,453 descriptor-local vertices**, and **48 packed streams**; the owned Fallout 76 Wanamingo NIF closes **97 blocks**, **2 shapes/skin instances**, and **84 unique bones**. Two report runs were byte-identical at **49,584 bytes**, SHA-256 `11c12d7d49985a9b83f8fc093ae89af8649764b79e449e93407e0343de804720`. No source asset or report bytes are published here.
