# inFAMOUS 1 XPP texture research

Last updated: **2026-08-21**

This wiki is the evidence-first development log for `deucebucket/infamous-xpp-textures`. It covers only the inFAMOUS 1 XPP/PSARC texture workflow.

## Current result

**A gameplay-safe enhanced-1× profile now reaches the rooftop tutorial in foreground Steam Gaming Mode.** It contains 203 enhanced packages at retail dimensions and keeps the startup-critical `male_base_Zeke.xpp` retail. The short validation sample matches the retail baseline within measurement precision: **1.970 versus 1.969 flips/s**.

![Safe 203-package profile in gameplay](https://raw.githubusercontent.com/wiki/deucebucket/infamous-xpp-textures/assets/20260821-safe203-foreground-gameplay.jpg)

The archive/container workflow is no longer the blocker. A zero-replacement PSARC rebuild is accepted by the game, and the safe profile reaches controllable gameplay. Current failures follow enlarged true-2× residency more broadly: both true-2× Zeke and the independently tested startup-resident `A21.xpp` stall after the opening despite audited valid archives. A global true-2× corpus exceeds the practical PS3-era texture budget.

## Follow the work

- [XPP / PSARC Research and Dev Log](XPP-PSARC-Research-and-Dev-Log) — format findings, screenshots, measurements, profile matrix, failures, and reproduction
- [Tooling issue #1](https://github.com/deucebucket/infamous-xpp-textures/issues/1) — closed payload-relative writer and archive workflow
- [Tooling PR #2](https://github.com/deucebucket/infamous-xpp-textures/pull/2) — merged writer, derivation, tests, and PSARC rebuild support
- [Format documentation issue #576](https://github.com/deucebucket/infamous-decomp/issues/576) and [PR #597](https://github.com/deucebucket/infamous-decomp/pull/597) — closed/merged format contract

## Profile status

| Profile | Composition | Runtime result |
|---|---|---|
| Retail | Protected original archives | Reaches gameplay; control baseline |
| Zero repack | Rebuilt PSARC, retail payloads | Archive accepted; reaches opening comic |
| **Safe 1×** | 203 enhanced 1× packages; retail Zeke | **Reaches controllable rooftop gameplay** |
| Zeke 2× | Retail-content repack plus true-2× Zeke | Stalls after opening; rejected |
| Previous hybrid | Enhanced 1× globally plus true-2× Zeke | Stalls after opening; rejected |
| Genesis 2× | 202 enhanced 1× packages; true-2× `A21.xpp`; retail Zeke | Stalled at the inFAMOUS logo through 6:00; rejected |
| Global 2× | All corrected packages at true 2× | Structurally valid; over practical resident-texture budget |

## Next texture gate

Keep the safe 1× profile as the reproducible working mod. Bisect the texture records inside `A21.xpp` to find which true-2× subset crosses the post-opening load boundary. No promotion joins the safe profile until it reaches controllable gameplay.
