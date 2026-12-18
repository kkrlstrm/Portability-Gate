# Retrospective: Dropbox Nucleus, Python → Rust sync engine rewrite

**Sources:**
- ["Rewriting the heart of our sync engine"](https://dropbox.tech/infrastructure/rewriting-the-heart-of-our-sync-engine), Dropbox Tech blog, 9 March 2020 (retrieved 2026-12-18).
- Isaac Goldberg, ["Testing sync at Dropbox"](https://dropbox.tech/infrastructure/-testing-our-new-sync-engine), Dropbox Tech blog, 20 April 2020 (retrieved 2026-12-18).

**Grades:** every claim is EXTERNAL REPORT to a reader; brackets show the grade it would have had for Dropbox's own assessor. Weights and ratings are illustrative (see [README](README.md)).

**Conclusion:** a full rewrite clears STAY, OPTIMIZE, ISOLATE and PARTIAL PORT. The formal verdict at decision time is **INVESTIGATE**, because the rewrite is blocked until a pilot. Within the rewrite, the choice of Rust over a redesign in Python is a **close call** that the published account does not settle. The gate would have asked for a spike on it.

## G0 — Trigger and constraint

- The desktop sync engine ("Sync Engine Classic") was Python. The post says it was "deeply unhealthy" despite years of hardening. [OWNER STATEMENT]
- Problems described: shipping any change to sync behaviour required an arduous rollout and still surfaced complex inconsistencies in production; onboarding engineers took years; performance work failed to appreciably scale the number of files the engine could manage. [PRODUCTION OBSERVED]
- Root cause named: the data model, designed for a world without sharing, with no stable file identifier across moves and few consistency guarantees. Moves were represented as a delete plus an add, so a partial failure could lose a file from the user's other devices. [OBSERVED SOURCE]
- Direction: collaborative work at companies, which needs a flexible, robust sync engine. [OWNER STATEMENT]
- Durability of user data is described as non-negotiable. This is a hard constraint.

## G1 — Baseline

The post describes Classic's problems qualitatively and gives scale (hundreds of millions of devices, hundreds of billions of files). It publishes no baseline figures. To a reader that is **UNKNOWN**. For Dropbox's assessor, telemetry existed: the post says they had added "copious telemetry".

## G2 — Options

| Option | What the post says | Assessor's note |
|---|---|---|
| STAY | Rejected: unhealthy, and blocking product direction | — |
| OPTIMIZE | Tried: refactoring, MyPy type annotations, telemetry, months of performance work. Transfer performance improved; memory footprint and file count did not | Exhausted for the requirement [REPRODUCED] |
| ISOLATE | "Changing the foundational nouns of a system is often impossible to do in small pieces" | Does not reach the root cause |
| PARTIAL PORT (move parts of Classic to Rust, keep its data model) | Not discussed | Keeps the root cause; requirement fit 0 |
| Redesign in Python (new data model, same language) | **Not discussed** | The framework separates redesign from language change. This option has to be compared, and the post does not show that it was |
| FULL MIGRATION (redesign in Rust) | Chosen. The post credits Rust's type system with encoding invariants and calls betting on Rust "one of the best decisions we made" | The credit is stated after the fact |

The post also publishes a rewrite checklist (have you exhausted incremental improvements; can you deliver incremental value; do you understand the current system; do you have the engineering hours; can you accept slower feature development; why will it be better the second time). It overlaps closely with G0–G2.

## G3 — Dependencies

Server protocol, local on-disk state on hundreds of millions of machines, three desktop platforms with differing filesystems. The new system also redesigned the client-server protocol. **Mostly UNKNOWN** from the write-ups. The gate would rate this rollback class R2 (stateful and externally visible), requiring an approved forward-recovery plan.

## G4 — Judge

The strongest part of the published account. Nucleus runs its core logic on a single, deterministic control thread, so a random seed reproduces any run. Dropbox runs pseudorandom simulation testing over millions of scenarios a day, and the testing post describes the randomized testing systems CanopyCheck and Trinity and the principle "design away invalid system states". [REPRODUCED]

Because this is a redesign, parity with Classic is not the goal. [VALIDATION.md](../../skills/portability-gate/VALIDATION.md) asks for two test sets in that case: legacy behaviours to keep, and approved changes. The posts describe the second; how Classic's behaviours were carried over is **UNKNOWN**.

## G5 — Pilot

**Not described** in the posts read. Dropbox's own checklist asks "can you deliver incremental value?", but the post does not say how they answered it.

## Decision matrix (at decision time)

Weights (illustrative): requirement fit 3 · guarantee risk 3 · build cost 1 · ongoing cost 2 · reversibility 2 · fluency 1 · ecosystem 1 · time to value 1 · direction fit 2.

**Gate screen:** STAY, OPTIMIZE and ISOLATE are eligible. PARTIAL PORT, the Python redesign and the Rust redesign are BLOCKED until G3–G5.

| Criterion (w) | OPTIMIZE | PARTIAL PORT | Redesign in Python | Redesign in Rust |
|---|---|---|---|---|
| Requirement fit (3) | 0: tried [REPRODUCED] | 0: root cause kept | +1: the data model can be fixed in any language [INFERRED] | +2: same, plus invariants in the type system [INFERRED] |
| Guarantee risk (3) | 0 | 0 | 0: near-term rewrite risk offset by Classic's known inconsistencies [INFERRED] | 0 [INFERRED] |
| Build cost (1) | −1 | −1 | −2: multi-year | −2: "four years" |
| Ongoing cost (2) | 0 | −1: two languages, old model | +1: new model, but the post says Python's dynamism made refactoring hard | +2 [INFERRED] |
| Reversibility (2) | 0 | −1 | −2: R2 | −2: R2 |
| Fluency (1) | 0 | −1 | 0 | −1: new language for the team [INFERRED] |
| Ecosystem (1) | 0 | −1 | 0 | −1 [INFERRED] |
| Time to value (1) | 0 | 0 | −2 | −2 |
| Direction fit (2) | 0 | 0 | +2 [OWNER STATEMENT] | +2 [OWNER STATEMENT] |
| **Score** | **−1** | **−7** | **+1** | **+4** |

**Result:** the Rust redesign ranks first, the Python redesign second. Both are BLOCKED, so the formal verdict is **INVESTIGATE**: pilot the rewrite. The gate supports rewriting over every incremental option.

**Close-call check:** moving the Python redesign's requirement fit from +1 to +2, a one-step change to an inferred rating, ties the two at +4. **Close call.** Both options are rollback class R2, so reversibility cannot break the tie. The deciding question is whether the language change adds requirement fit beyond what the redesign provides. The next step would be a spike: build the deterministic control loop and two or three core invariants in both languages, and compare how much each language enforces.

**Confidence:** LOW for the language choice (it rests on inferred ratings) and MEDIUM for "rewrite rather than optimize" (it rests on the measured failure of incremental work).

## What the gate adds to the published account

1. It separates "should we rewrite?", which the posts argue well, from "should the rewrite change language?", which they argue after the fact.
2. It asks for a pilot or incremental delivery plan before committing four years. The post's own checklist asks the same, without saying how they answered.
3. It identifies the deterministic simulation testing as exactly the independent judge G4 asks for, and the part most worth copying.
