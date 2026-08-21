# inFAMOUS 1 XPP texture research

Last updated: **2026-08-21**

This wiki is the evidence-first development log for `deucebucket/infamous-xpp-textures`. It covers only the inFAMOUS 1 XPP/PSARC texture workflow.

## Current result

**A targeted true-2× canary now reaches the rooftop tutorial in foreground Steam Gaming Mode.** The `a21one2x` profile keeps 202 other packages at safe enhanced 1× and Zeke at retail, while promoting only A21 descriptor index 19 from 1×1/mip1 to 2×2/mip2. This proves that a corrected descriptor resize is accepted in gameplay; the full-A21 failure is cumulative rather than categorical.

![A21 one-record true-2× canary in gameplay](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260821-a21-one2x-foreground-gameplay.png)

The archive/container workflow is no longer the blocker. A zero-replacement PSARC rebuild, the safe enhanced-1× profile, and the one-record A21 true-2× canary all reach gameplay. The 42-record A21 midpoint and whole-package A21 both stall despite valid audited archives, narrowing the active bracket to **1 record passing / 42 records failing**.

## Follow the work

- [XPP / PSARC Research and Dev Log](XPP-PSARC-Research-and-Dev-Log) — format findings, screenshots, measurements, profile matrix, failures, and reproduction
- [Tooling issue #1](https://github.com/deucebucket/infamous-xpp-textures/issues/1) — closed payload-relative writer and archive workflow
- [Tooling PR #2](https://github.com/deucebucket/infamous-xpp-textures/pull/2) — merged writer, derivation, tests, and PSARC rebuild support
- [A21 threshold issue #3](https://github.com/deucebucket/infamous-xpp-textures/issues/3) — active record-count bisection and evidence tracking
- [Format documentation issue #576](https://github.com/deucebucket/infamous-decomp/issues/576) and [PR #597](https://github.com/deucebucket/infamous-decomp/pull/597) — closed/merged format contract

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
