# inFAMOUS 1 XPP texture research

Last updated: **2026-08-22**

This wiki is the evidence-first development log for `deucebucket/infamous-xpp-textures`. It covers only the inFAMOUS 1 XPP/PSARC texture and model-tooling workflow.

Every major result includes an **RR — Really Readable rundown** followed by exact structural checks, runtime evidence, measurements, and tracking links.

## Current result — XPP stream zero reconstructed exactly

`xpp-tool` 2.2.0 found one unique, exact relationship between retail XPP stream zero and the captured RSX arrays. For each of 26 records, `attr3` supplies the first four bytes and `attr9` supplies the next six; the reconstructed 260-byte stream is byte-identical to the retail source.

### RR — Really Readable rundown

- **What happened:** exactly one of two structurally valid layouts rebuilt all 26 ten-byte XPP stream-zero records. `attr3` contributes bytes 0–3 and `attr9` contributes bytes 4–9.
- **What it means:** stream zero's package-to-RSX byte layout is proved for this captured draw. Its fields still have no proven names; position, normal, texture coordinate, joint, and weight labels remain unknown.
- **Why:** all 260 bytes match one independently hashed XPP stream, with 26 distinct records and 43 distinct byte values. That rules out a constant-data coincidence, while ambiguous or incomplete layouts still fail closed.
- **What the next test proves:** an exact `cmp32` / `X11G11Z10` decoder can reconstruct the remaining arrays. A stage-aware comparison can then account for the documented decompression, blend-shape, skinning, compression, and output stages instead of requiring pre- and post-processing bytes to match directly.

No new screenshot accompanies this result. A screenshot cannot demonstrate byte identity. The earlier rooftop image remains evidence for the prior visible-draw gate, not for the stream reconstruction.

Exact checkpoint: XPP stream index **0**, offset **875,632**, **26 records × 10 bytes = 260 bytes**; XPP and reconstruction SHA-256 `944f0eac05297fc4a7b1aa98d1a7fe82f6f70959d001e2c0c4890f5596badc97`. Two local version-5 reports are each **23,194 bytes**, SHA-256 `bf258396705d0c8c674968fdea72b2d28f5391cb883b9ca4a4c7cb05a95c1f29`, and byte-identical. The capture, reports, and game data remain outside Git.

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
- **What the next test proves:** decoding `cmp32` / `X11G11Z10` exactly, then comparing the remaining compressed streams with awareness of the documented runtime stages, can extend the source-to-RSX mapping. Semantic labels remain null until uniquely proved.

Owner-corpus proof stayed local: retail Zeke closes **16/16** topology contracts with **10,143 triangles**, **7,453 descriptor-local vertices**, and **48 packed streams**; the owned Fallout 76 Wanamingo NIF closes **97 blocks**, **2 shapes/skin instances**, and **84 unique bones**. Two report runs were byte-identical at **49,584 bytes**, SHA-256 `11c12d7d49985a9b83f8fc093ae89af8649764b79e449e93407e0343de804720`. No source asset or report bytes are published here.
