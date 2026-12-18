# Retrospective: Discord Read States, Go → Rust

**Source:** Jesse Howarth, ["Why Discord is switching from Go to Rust"](https://discord.com/blog/why-discord-is-switching-from-go-to-rust), Discord blog, 4 February 2020 (retrieved 2026-12-18). The post's footnote says the initial port was completed in May 2019.
**Grades:** every claim is EXTERNAL REPORT to a reader; brackets show the grade it would have had for Discord's own assessor. Weights and ratings are illustrative (see [README](README.md)).

**Conclusion:** before the pilot, **INVESTIGATE**: the port ties with STAY and is blocked until a pilot. After the load test, **PARTIAL PORT**, confidence MEDIUM. This matches what Discord did.

## G0 — Trigger and constraint

- Read States tracks which channels and messages each user has read. It is called on every connect, every message sent and every message read: the hot path. [OWNER STATEMENT]
- The Go service was fast most of the time but showed large latency spikes roughly every two minutes, which the post says hurt user experience. [PRODUCTION OBSERVED]
- Scale described: millions of users and tens of millions of Read States per server cache, hundreds of thousands of cache updates per second, tens of thousands of database writes per second to Cassandra. [PRODUCTION OBSERVED]
- Stated goals: fix the spikes, and "prove out Rust as a service language", after growing success with Rust elsewhere at Discord. [OWNER STATEMENT]

## G1 — Baseline

- Response-time and CPU graphs showed spikes about every two minutes. [PRODUCTION OBSERVED]
- Cause identified: Go forces a garbage collection at least every two minutes, and each collection scanned the whole LRU cache. [OBSERVED SOURCE: the team read the Go runtime source]
- Go 1.8, 1.9 and 1.10 were tried without improvement. [REPRODUCED]

## G2 — Options

| Option | What the post says | Assessor's note |
|---|---|---|
| STAY (Go, as tuned) | Settled on a cache size that "seemed okay", "not completely satisfied" | Requirement only partly met |
| OPTIMIZE in Go | GC percent tuning had no effect; smaller, partitioned caches cut the spikes but raised p99 latency through more database loads | Largely exhausted [REPRODUCED] |
| ISOLATE | Not discussed | The gate would ask about keeping Go and moving the cache out of the collector's reach (off-heap or external). **UNKNOWN**: a round 2 question |
| PARTIAL PORT (this service to Rust) | Rust frees memory on eviction, with no collector to scan the cache. Async Rust needed the nightly compiler at the time | Chosen |
| FULL MIGRATION | Not considered | No requirement beyond this service |

**External research the gate would have run:** async maturity in Rust at the time. The post confirms async was only on nightly and that Discord accepted that risk.

## G3 — Dependencies

The post describes the service's role and its Cassandra backing, but not its callers or how the Rust version kept the same API and stored format. **UNKNOWN** from the write-up. The gate would require that the port keeps the API and the Cassandra format unchanged, so that rollback is a routing change (rollback class R0 or R1).

## G4 — Judge

Load testing and a single canary node. The canary "found a few edge cases that were missing", which were then fixed. **No parity judge is described.** The gate would ask for a black-box fixture set (read, mention-count and reset semantics; eviction and commit timing; failure behaviour) with seeded faults, so that cases like those are caught before production traffic.

## G5 — Pilot

Load test of the Rust version: matching latency with no spikes at first, then better latency, CPU and memory than the Go version after basic optimization (BTreeMap in the LRU cache, a different metrics library, fewer memory copies). [REPRODUCED]

## Decision matrix

Weights (illustrative): requirement fit 3 · guarantee risk 2 · build cost 1 · ongoing cost 1 · reversibility 2 · fluency 1 · ecosystem 1 · time to value 1 · direction fit 2.

**Gate screen:** STAY, OPTIMIZE and ISOLATE are eligible. PARTIAL PORT is blocked until G4/G5. FULL MIGRATION is blocked and cannot become eligible, because a partial option exists for the only requirement.

| Criterion (w) | OPTIMIZE | ISOLATE | PARTIAL PORT, before pilot | PARTIAL PORT, after pilot |
|---|---|---|---|---|
| Requirement fit (3) | 0: tuning tried [REPRODUCED] | +1 [INFERRED] | +1: no collector, so no scan [INFERRED] | **+2**: no spikes, better on every metric [REPRODUCED] |
| Guarantee risk (2) | 0 | −1 [INFERRED] | −1: rewrite of a hot-path service [INFERRED] | −1: canary found missing edge cases |
| Build cost (1) | −1 | −1 | −1: "small and self-contained" | −1 |
| Ongoing cost (1) | 0 | −1 | −1: service frameworks still to build | −1 |
| Reversibility (2) | 0 | −1 | −1: same contract assumed [INFERRED] | −1 [INFERRED] |
| Fluency (1) | 0 | 0 | 0: Rust already used elsewhere | 0 |
| Ecosystem (1) | 0 | 0 | −1: async on nightly | −1 |
| Time to value (1) | 0 | 0 | 0 | 0 |
| Direction fit (2) | 0 | 0 | +2: prove out Rust [OWNER STATEMENT] | +2 |
| **Score** | **−1** | **−3** | **0** | **+3** |

**Before the pilot:** the port ties with STAY (0) and is BLOCKED. Verdict **INVESTIGATE**: build the pilot to settle requirement fit, the one rating that decides it. That is what Discord did.

**After the pilot:** the port leads STAY by 3. Close-call check: no single weight change of one, and no one-step change to a low-confidence rating, brings it to a tie. The requirement-fit rating rests on a measured load test, so the check does not move it. **Not a close call.** Confidence check: guarantee risk and reversibility (weight 2) rest on inferred evidence, so confidence is **MEDIUM**. Verdict **PARTIAL PORT**.

**Sensitivity worth stating:** direction fit contributes +4. Without the goal of proving Rust as a service language, the port scores −1 and STAY would win. Discord's post is candid about both motives, and its footnote adds: "we don't think you should rewrite everything in rust just because." The matrix makes that dependency explicit.

## G6–G7 — Authorization and rollout

Single canary node, fixes, then the whole fleet. Afterwards the cache capacity was raised to 8 million Read States, which the Go version could not afford because of collection cost. A rollback drill is not described: **UNKNOWN**.

## What the gate adds to the published account

1. An ISOLATE question (move the cache out of the collector's reach) that the post does not answer.
2. A parity judge before canary, aimed at the edge cases the canary found.
3. An explicit statement that the strategic goal carried as much weight as the performance case.
