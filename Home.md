# inFAMOUS 1 XPP texture research

Last updated: **2026-08-21**

This wiki is the evidence-first development log for `deucebucket/infamous-xpp-textures`. It covers only the inFAMOUS 1 XPP/PSARC texture and model-tooling workflow.

Every major result includes an **RR — Really Readable rundown** followed by exact structural checks, runtime evidence, measurements, and tracking links.

## Current result — startup pass is not scene coverage

A focused rooftop trace matched **43 unique A21 uploads** and **30 unique retail-Zeke uploads**, with no overlap. The promoted A21 descriptor 19 matched **zero** uploads. A21 one-record and 21-record profiles therefore prove startup-path compatibility only; they do not prove those promoted textures rendered.

![Focused rooftop observer run with Cole, Zeke, and the tutorial HUD](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260821-runtime-observer-foreground-gameplay.jpg)

This screenshot proves the run reached the scene. It is **not visual HD proof**, because the promoted A21 descriptor was not observed at the GPU-upload boundary.

### RR — Really Readable rundown

- **What happened:** the trace recognized exact retail-sized texture bytes used around Cole and Zeke, but did not recognize the promoted A21 record that had been called the canary.
- **What it means:** “the game reached the rooftop” and “the enlarged texture was used” are separate claims. The first is proven; the second is not.
- **Why:** `xpp-tool runtime-index` makes SHA-256 fingerprints of validated encoded texture chains. A matching fingerprint proves those exact bytes reached the observed upload boundary. A miss can mean the texture was not requested or was transformed before upload.
- **What the next test proves:** choose a retail hash already proven in the scene, change that exact descriptor, and require the candidate hash to appear before claiming visual or runtime safety.

## Follow the work

- [XPP / PSARC Research and Dev Log](XPP-PSARC-Research-and-Dev-Log) — complete format findings, screenshots, audits, failures, and reproduction
- [A21 investigation issue #3](https://github.com/deucebucket/infamous-xpp-textures/issues/3) and [observer correction](https://github.com/deucebucket/infamous-xpp-textures/issues/3#issuecomment-5368928300)
- [Runtime-index issue #8](https://github.com/deucebucket/infamous-xpp-textures/issues/8) and [merged PR #10](https://github.com/deucebucket/infamous-xpp-textures/pull/10)
- [Rigged-character pipeline issue #9](https://github.com/deucebucket/infamous-xpp-textures/issues/9)
- [Runtime-proven Zeke canary issue #11](https://github.com/deucebucket/infamous-xpp-textures/issues/11)
- [Pipeline issue #4](https://github.com/deucebucket/infamous-xpp-textures/issues/4) and [merged PR #5](https://github.com/deucebucket/infamous-xpp-textures/pull/5) — audited `xpp-tool` 1.3.0 workflow
- [Validator issue #6](https://github.com/deucebucket/infamous-xpp-textures/issues/6) and [merged PR #7](https://github.com/deucebucket/infamous-xpp-textures/pull/7) — strict `xpp-tool` 1.4.0 preflight

## Runtime identity — xpp-tool 1.5.0

### RR — Really Readable rundown

- **What happened:** `runtime-index` now makes deterministic JSON records and a compact SHA-256 allowlist for every validated descriptor, face chain, mip, and leading mip prefix.
- **What it means:** broad emulator logs can be reduced to exact package identities, making scene coverage measurable without distributing game data.
- **Why:** RPCS3 can omit the smallest BCn tail mips when uploading. For example, a 512×512 DXT1 XPP chain stores 10 mips in **174,776 bytes**, while the observed upload uses 8 mips and **174,760 bytes**—an exact 16-byte tail difference. Hashing leading prefixes covers that real boundary.
- **What the next test proves:** a changed descriptor whose retail prefix is already observed can show whether the candidate bytes truly reach the same scene.

Release proof: [issue #8](https://github.com/deucebucket/infamous-xpp-textures/issues/8), [PR #10](https://github.com/deucebucket/infamous-xpp-textures/pull/10), merge [`17c9477`](https://github.com/deucebucket/infamous-xpp-textures/commit/17c9477d6ceb0207930434e6842e8cd5dcbe6d35), source [`9fbfb28`](https://github.com/deucebucket/infamous-xpp-textures/commit/9fbfb28b3ad236a1799eea9de960041ef487d072). **27 game-data-free tests pass.** No game archive, texture payload, runtime index, or hash allowlist is shipped as a mod payload.

## Profile status

| Profile | Runtime evidence | Decision |
|---|---|---|
| Retail | Reaches gameplay; control baseline | Protected control |
| Safe enhanced 1× | Reaches rooftop; retail dimensions retained | Current reproducible profile |
| A21 one-record 2× | Reaches rooftop; promoted index 19 had zero exact hits in focused trace | Startup-path compatibility only |
| A21 21-record 2× | Reaches rooftop; promoted-record scene coverage not established | Startup-path compatibility only |
| A21 42-record 2× | Logo stall through 6:00 | Startup allocation/load failure; not sampled-render evidence |
| Zeke runtime canary | 30/31 retail descriptors have unique exact rooftop matches | Next controlled candidate in issue #11 |

## Next texture gate — runtime-proven Zeke canary

Retail Zeke has **31 descriptors**, with **30 unique exact runtime matches** in the rooftop trace. Enhanced 1× and true 2× are structurally valid and both change the same **22/31 descriptors**; true 2× adds **7,806,976 texture-chain bytes**. The old 4× `male_base_Zeke.xpp` is rejected because descriptor 1 says **11 explicit mips but 9 embedded mips**—exactly the inconsistency strict validation is meant to catch.

### RR — Really Readable rundown

- **What happened:** Zeke supplies many hashes proven in the scene, while the prior A21 canary supplied none.
- **What it means:** count-only A21 bisection is paused. The next useful canary starts with one changed Zeke record whose retail identity is actually visible to the observer.
- **Why:** structural validation proves a package is internally legal; runtime identity proves the scene reached exact bytes. Both gates are required.
- **What the next test proves:** candidate rather than retail hashes, a matched screenshot, and stable metrics would prove the chosen changed texture actually reached the rooftop scene.

## Rigged models are a separate format problem

[Issue #9](https://github.com/deucebucket/infamous-xpp-textures/issues/9) scopes read-only character hierarchy, skeleton, skin weights, mesh streams, material slots, and texture-reference inventory before any import work. Implementation is **not done**.

### RR — Really Readable rundown

- **What happened:** a research contract now covers owned external rigged assets, including Fallout 76 exports, without pretending a character model is just another texture.
- **What it means:** textures supply surface images; a rigged model also needs compatible hierarchy, bones, weights, vertex/index streams, material bindings, and animation-facing semantics.
- **Why:** importing before retail semantic and round-trip proof risks bad pointers, invalid bounds, broken bone palettes, or a model that packs but cannot animate safely.
- **What the next test proves:** a read-only retail inventory and export/import round trip must preserve hierarchy and validated streams before a template-based external importer begins.
