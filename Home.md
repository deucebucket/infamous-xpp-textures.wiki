# inFAMOUS 1 XPP texture research

Last updated: **2026-08-21**

This wiki is the evidence-first development log for `deucebucket/infamous-xpp-textures`. It covers only the inFAMOUS 1 XPP/PSARC texture workflow.

Every major result includes an **RR — Really Readable rundown** first, followed by the exact archive audits, measurements, screenshots, hashes, and tracking links.

## Current result

**The A21x21 profile reached the rooftop tutorial in foreground Steam Gaming Mode.** It promotes 21 specific A21 descriptors to true 2× inside the same 203-replacement profile and passes strict audits of all 493 install1 and 1,805 install2 entries.

![A21x21 observed startup-path pass in gameplay](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260821-a21-21x2-foreground-gameplay.png)

This is an **observed startup-path pass only**, not proof that the 21 textures are universally gameplay-safe. The opening may not request every promoted texture. The 42-minus-21 set visibly adds normal maps and broad environment materials that are more plausible startup dependencies, but that is a hypothesis to test—not a confirmed toxic set.

### RR — Really Readable rundown

- **What happened:** the 21-record selection crossed the startup route into gameplay, while the 42-record selection stalled at the logo.
- **What it means:** 21 is a startup-path observed pass, but not a universal safety limit, because unused textures can sit in the package without being requested during this short route.
- **Why:** an **XPP** is one game package containing textures and metadata. **Residency** matters only when a texture is actually requested and kept in limited PS3 memory. The contact sheets show different content classes between the passing set and the extra failing set.
- **What the next test proves:** isolating the 42-minus-21 environment/normal-map records will identify which requested texture or group triggers the startup stall; later scene coverage must actually load the passing set before it is called safe.

## Follow the work

- [XPP / PSARC Research and Dev Log](XPP-PSARC-Research-and-Dev-Log) — format findings, screenshots, measurements, profile matrix, failures, and reproduction
- [Tooling issue #1](https://github.com/deucebucket/infamous-xpp-textures/issues/1) — closed payload-relative writer and archive workflow
- [Tooling PR #2](https://github.com/deucebucket/infamous-xpp-textures/pull/2) — merged writer, derivation, tests, and PSARC rebuild support
- [A21 investigation issue #3](https://github.com/deucebucket/infamous-xpp-textures/issues/3) — active startup-path isolation and scene-coverage tracking
- [Pipeline issue #4](https://github.com/deucebucket/infamous-xpp-textures/issues/4) and [PR #5](https://github.com/deucebucket/infamous-xpp-textures/pull/5) — closed/merged audited `xpp-tool` 1.3.0 profile workflow
- [Validator issue #6](https://github.com/deucebucket/infamous-xpp-textures/issues/6) and [PR #7](https://github.com/deucebucket/infamous-xpp-textures/pull/7) — closed/merged strict `xpp-tool` 1.4.0 preflight
- [Format documentation issue #576](https://github.com/deucebucket/infamous-decomp/issues/576) and [PR #597](https://github.com/deucebucket/infamous-decomp/pull/597) — closed/merged format contract

## Tooling pipeline — xpp-tool 1.3.0

### RR — Really Readable rundown

- **What happened:** `xpp-tool` can now unpack both retail install archives into one organized workspace, accept only the finished replacement XPPs, then rebuild and audit both install archives as one profile.
- **What it means:** the full “unpack → edit selected textures → build an installable mod” path is one repeatable workflow instead of several manually connected commands. The original `if1-tex` command name still works as a compatible alias.
- **Why:** the tool checks the PSARC manifest, entry order, name fingerprints, every replacement byte, and every untouched retail payload byte before publishing anything. Both outputs are staged together, so a failed audit cannot leave half of a profile installed.
- **What the next test proves:** a newly edited replacement set can be rebuilt from the owner's own archives and must reproduce the expected audit/hashes before foreground gameplay validation.

Release proof: [issue #4](https://github.com/deucebucket/infamous-xpp-textures/issues/4), [PR #5](https://github.com/deucebucket/infamous-xpp-textures/pull/5), merge [`1b8c7f5`](https://github.com/deucebucket/infamous-xpp-textures/commit/1b8c7f570f3624a61b00f62734e9314aafea35d7). The real two-archive run extracted **2,296 XPP/XPPS files**, audited **2,298 PSARC entries including the two manifests**, applied **203 replacements**, and reproduced the known-good `a21one2x` archive pair byte for byte. **18 tests pass.** No retail or transformed game data was committed.

## Strict preflight — xpp-tool 1.4.0

### RR — Really Readable rundown

- **What happened:** the validator now rejects malformed texture records, compares every candidate to retail, reports exact mip-chain growth, validates a whole replacement profile before PSARC building, and can emit JSON for scripts.
- **What it means:** “the XPP opens” is no longer enough. Every descriptor, mip count, heap range, layout relationship, and retail compatibility rule must pass before a profile can build.
- **Why:** observed startup pass/fail byte bounds are useful warnings, but they cannot guarantee safety when a texture was never requested. `--fail-on-budget` can stop a known oversized candidate, while the report keeps the bounds explicitly labeled startup-path only.
- **What the next test proves:** strict preflight can prove the next toxic-record candidate is structurally sound and within the chosen observed budget; foreground startup and scene coverage still prove whether the game actually accepts and uses it.

Release proof: [issue #6](https://github.com/deucebucket/infamous-xpp-textures/issues/6), [PR #7](https://github.com/deucebucket/infamous-xpp-textures/pull/7), merge [`b9ea2ed`](https://github.com/deucebucket/infamous-xpp-textures/commit/b9ea2eda2aae8b851949cf8caecc63b9389732ce). A complete real **203-replacement** A21x21 profile passes preflight, **24 tests pass**, and no game data is included in the source repository.

## Profile status

| Profile | Composition | Runtime result |
|---|---|---|
| Retail | Protected original archives | Reaches gameplay; control baseline |
| Zero repack | Rebuilt PSARC, retail payloads | Archive accepted; reaches opening comic |
| **Safe 1×** | 203 enhanced 1× packages; retail Zeke | **Reaches controllable rooftop gameplay** |
| **A21 one-record 2×** | 202 enhanced 1× packages; retail Zeke; A21 index 19 true 2× | **Reaches controllable rooftop gameplay; current canary** |
| **A21 21-record 2×** | Exact 21-index set; +608,288 raw chain bytes | **Observed startup-path pass to rooftop; scene coverage pending** |
| A21 42-record 2× | 42 lowest-added-memory A21 records at true 2× | Logo stall through 6:00; failing midpoint |
| Zeke 2× | Retail-content repack plus true-2× Zeke | Stalls after opening; rejected |
| Previous hybrid | Enhanced 1× globally plus true-2× Zeke | Stalls after opening; rejected |
| Genesis 2× | 202 enhanced 1× packages; true-2× `A21.xpp`; retail Zeke | Stalled at the inFAMOUS logo through 6:00; rejected |
| Global 2× | All corrected packages at true 2× | Structurally valid; over practical resident-texture budget |

## Next texture gate

Keep safe 1× as the protected control. Treat A21x21 only as a startup-path observed pass. Next isolate records from the 42-minus-21 environment/normal-map set until the startup-toxic requested record or group is identified, then run scene coverage that deliberately exercises every promoted A21 texture. Work remains tracked in [issue #3](https://github.com/deucebucket/infamous-xpp-textures/issues/3).

### RR — Really Readable rundown

- **What happened:** 21 records passed the observed startup route, but the added 21 records in A21x42 changed both byte growth and texture content type.
- **What it means:** count alone cannot identify the cause; the next tests must control which textures are likely requested.
- **Why:** the passing contact sheet is dominated by signs, storefront graphics, and prop/interior sheets, while the extra failing sheet includes purple normal maps and large wall/floor/door materials that may be loaded earlier.
- **What the next test proves:** subgroup tests of the delta identify the toxic startup dependency; later scene coverage separates “was not loaded” from “loaded and safe.”
