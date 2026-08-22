# inFAMOUS 1 XPP texture research

Last updated: **2026-08-22**

This wiki is the evidence-first development log for `deucebucket/infamous-xpp-textures`. It covers only the inFAMOUS 1 XPP/PSARC texture and model-tooling workflow.

Every major result includes an **RR — Really Readable rundown** followed by exact structural checks, runtime evidence, measurements, and tracking links.

## Current result — all five RSX vertex arrays round-trip exactly

`xpp-tool` 2.3.0 adds the missing `cmp32` decoder and exact byte reconstruction. All five vertex arrays bound to the visible Zeke draw are now numerically readable and byte-rebuildable; unsupported numeric arrays are down to zero.

### RR — Really Readable rundown

- **What happened:** the final two arrays' packed 32-bit words now decode into signed 11/11/10 normalized components with W fixed at 1, then encode back to their exact source words. Numeric coverage is **5 / 5**.
- **What it means:** every active vertex tab in this draw can be read as numbers and rebuilt without changing a byte. This still does **not** tell us whether a tab is a position, normal, texture coordinate, joint, or weight.
- **Why:** the implementation follows the pinned RPCS3 vertex-fetch bit split and sign-extension behavior, then requires exact source/reconstruction hashes. Malformed declared layouts fail closed.
- **What the next test proves:** parent issue #24 will correlate the three compressed XPP streams with the complete RSX numeric arrays while accounting for decompression, blend shapes, skinning, compression, and output stages.

No new screenshot accompanies this result. A screenshot cannot prove numeric decoding or byte identity. The earlier rooftop image remains evidence for the prior visible-draw gate only.

Exact checkpoint: two local version-6 reports are each **24,794 bytes**, SHA-256 `f785908e727146e2430b79f3a20c432ced4fd60cbd434a5336183f983f9c7696`, and byte-identical. Numeric round trips: **5**; unsupported arrays: **0**; numeric coverage complete: `true`. Stream zero remains exact at SHA-256 `944f0eac05297fc4a7b1aa98d1a7fe82f6f70959d001e2c0c4890f5596badc97`. Reports and game data remain outside Git.

Exact visible-draw checkpoint: record `0x830e8`, **24 triangles**, **26 vertices**, 144-byte index SHA-256 `d175b90f5f9eaf53fb68f52ba7159f3dbe1f671cfaa3cb11ecacb29b91f20e4f`, location 0 address `0x00850400`, replay command **47,555**, method word `0x00041808` (`NV4097_SET_BEGIN_END`, offset `0x1808`), value `0`.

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

## Runtime research checkpoint — packed inputs reached bounded SPU writes

A disabled-by-default observer in a private RPCS3 fork saw all three packed-stream targets together twice at the same SPU input program point. Each complete set armed the next 32 output writes, producing two bounded windows for parent [issue #24](https://github.com/deucebucket/infamous-xpp-textures/issues/24).

![Controllable rooftop gameplay during the SPU observer checkpoint](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-spu-dma-gameplay.png)

Screenshot: **1,691,621 bytes**, SHA-256 `fb7545dd0517b1949fcfc5e6c3d96a0dcd119d3f996b91d69a3566d5abf0bb6d`. It proves foreground reachability and control, not HD rendering, model replacement, semantic binding, or injection.

### RR — Really Readable rundown

- **What happened:** three exact inputs totaling **283 bytes** produced **64 capped input matches** across five workers. Two same-worker / same-input-point complete sets each captured **32** later writes.
- **What it means:** issue #24 now has two small output windows to correlate instead of an unbounded set of game writes. A complete set is still not proved to be one single SPU job.
- **Why:** the windows contain **64 outputs / 171,840 bytes / 58 distinct hashes / 29 sizes**. None exactly matches any of the five known final RSX array hashes, so no output or semantic binding is claimed.
- **What the next test proves:** address-range and timing correlation can determine whether one write or list element contributes to a captured RSX array, without publishing guest addresses.

- [Public aggregate summary](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-spu-dma-summary.txt): **2,137 bytes**, SHA-256 `afb82c786c7e0280637146e954cb6413ef116897f63eeb750dedfb1d5940938f`
- [Descriptive metrics CSV](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260822-spu-dma-metrics.csv): **698 bytes**, SHA-256 `6ebbae4194d04efc37d6bdbf3e363ad3138aae45a86fa2edded2b2616fb5565d`

No focused trace, target blob, guest address, game data, or private source link is published. The metrics describe this diagnostic run only and are not a performance comparison.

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
