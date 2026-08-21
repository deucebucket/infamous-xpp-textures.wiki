# inFAMOUS 1 XPP texture research

Last updated: **2026-08-21**

This wiki is the evidence-first development log for `deucebucket/infamous-xpp-textures`. It covers only the inFAMOUS 1 XPP/PSARC texture workflow.

Every major result includes an **RR — Really Readable rundown** first, followed by the exact archive audits, measurements, screenshots, hashes, and tracking links.

## Current result

**A targeted true-2× canary now reaches the rooftop tutorial in foreground Steam Gaming Mode.** The `a21one2x` profile keeps 202 other packages at safe enhanced 1× and Zeke at retail, while promoting only A21 descriptor index 19 from 1×1/mip1 to 2×2/mip2. This proves that a corrected descriptor resize is accepted in gameplay; the full-A21 failure is cumulative rather than categorical.

![A21 one-record true-2× canary in gameplay](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260821-a21-one2x-foreground-gameplay.png)

The archive/container workflow is no longer the blocker. A zero-replacement PSARC rebuild, the safe enhanced-1× profile, and the one-record A21 true-2× canary all reach gameplay. The 42-record A21 midpoint and whole-package A21 both stall despite valid audited archives, narrowing the active bracket to **1 record passing / 42 records failing**.

### RR — Really Readable rundown

- **What happened:** one enlarged texture record inside A21 works in gameplay, but the carefully chosen 42-record set does not get past the logo.
- **What it means:** the file format and resizing method work; the game hits a limit only after enough larger texture data is present together.
- **Why:** an **XPP** is one game package containing textures and their metadata. A **PSARC** is the larger installed archive that holds many XPPs. The passing and failing PSARCs both pass byte audits, so the difference follows texture size/residency rather than a broken archive.
- **What the next test proves:** testing 21 records will show which half of the current `1 pass / 42 fail` range contains the practical limit.

## Follow the work

- [XPP / PSARC Research and Dev Log](XPP-PSARC-Research-and-Dev-Log) — format findings, screenshots, measurements, profile matrix, failures, and reproduction
- [Tooling issue #1](https://github.com/deucebucket/infamous-xpp-textures/issues/1) — closed payload-relative writer and archive workflow
- [Tooling PR #2](https://github.com/deucebucket/infamous-xpp-textures/pull/2) — merged writer, derivation, tests, and PSARC rebuild support
- [A21 threshold issue #3](https://github.com/deucebucket/infamous-xpp-textures/issues/3) — active record-count bisection and evidence tracking
- [Pipeline issue #4](https://github.com/deucebucket/infamous-xpp-textures/issues/4) and [PR #5](https://github.com/deucebucket/infamous-xpp-textures/pull/5) — closed/merged audited `xpp-tool` 1.3.0 profile workflow
- [Format documentation issue #576](https://github.com/deucebucket/infamous-decomp/issues/576) and [PR #597](https://github.com/deucebucket/infamous-decomp/pull/597) — closed/merged format contract

## Tooling pipeline — xpp-tool 1.3.0

### RR — Really Readable rundown

- **What happened:** `xpp-tool` can now unpack both retail install archives into one organized workspace, accept only the finished replacement XPPs, then rebuild and audit both install archives as one profile.
- **What it means:** the full “unpack → edit selected textures → build an installable mod” path is one repeatable workflow instead of several manually connected commands. The original `if1-tex` command name still works as a compatible alias.
- **Why:** the tool checks the PSARC manifest, entry order, name fingerprints, every replacement byte, and every untouched retail payload byte before publishing anything. Both outputs are staged together, so a failed audit cannot leave half of a profile installed.
- **What the next test proves:** a newly edited replacement set can be rebuilt from the owner's own archives and must reproduce the expected audit/hashes before foreground gameplay validation.

Release proof: [issue #4](https://github.com/deucebucket/infamous-xpp-textures/issues/4), [PR #5](https://github.com/deucebucket/infamous-xpp-textures/pull/5), merge [`1b8c7f5`](https://github.com/deucebucket/infamous-xpp-textures/commit/1b8c7f570f3624a61b00f62734e9314aafea35d7). The real two-archive run extracted **2,296 XPP/XPPS files**, audited **2,298 PSARC entries including the two manifests**, applied **203 replacements**, and reproduced the known-good `a21one2x` archive pair byte for byte. **18 tests pass.** No retail or transformed game data was committed.

## Profile status

| Profile | Composition | Runtime result |
|---|---|---|
| Retail | Protected original archives | Reaches gameplay; control baseline |
| Zero repack | Rebuilt PSARC, retail payloads | Archive accepted; reaches opening comic |
| **Safe 1×** | 203 enhanced 1× packages; retail Zeke | **Reaches controllable rooftop gameplay** |
| **A21 one-record 2×** | 202 enhanced 1× packages; retail Zeke; A21 index 19 true 2× | **Reaches controllable rooftop gameplay; current canary** |
| A21 42-record 2× | 42 lowest-added-memory A21 records at true 2× | Logo stall through 6:00; failing midpoint |
| Zeke 2× | Retail-content repack plus true-2× Zeke | Stalls after opening; rejected |
| Previous hybrid | Enhanced 1× globally plus true-2× Zeke | Stalls after opening; rejected |
| Genesis 2× | 202 enhanced 1× packages; true-2× `A21.xpp`; retail Zeke | Stalled at the inFAMOUS logo through 6:00; rejected |
| Global 2× | All corrected packages at true 2× | Structurally valid; over practical resident-texture budget |

## Next texture gate

Keep the safe 1× profile as the protected control and `a21one2x` as the accepted true-2× lower bound. The current bracket is **1 pass / 42 fail**; test **21 records** next, tracked in [issue #3](https://github.com/deucebucket/infamous-xpp-textures/issues/3).

### RR — Really Readable rundown

- **What happened:** the search now has one known passing size and one known failing size.
- **What it means:** it no longer needs to try every possible record count one by one.
- **Why:** **bisection** tests the midpoint of a passing/failing range, then keeps only the half containing the boundary.
- **What the next test proves:** a 21-record pass would move the safe lower bound up to 21; a failure would move the failing upper bound down to 21.
