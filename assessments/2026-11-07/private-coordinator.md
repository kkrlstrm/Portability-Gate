# Field assessment: private coordination service (case C)

**Assessment:** PG-2026-001 · **Date:** 2026-11-07
**Current recommendation: STAY; optimize in the current language only if a verified problem returns.**
**Migration readiness: BLOCKED (INVESTIGATE if a port is proposed).** No replacement built, benchmark run or cutover approved.

> **About this case.** The assessed repository is private. This published summary leaves out code links, revision identifiers, file names, measurements and deployment details, so readers cannot check its evidence. It is kept because the method lessons apply generally. The two public cases ([callusguard](callusguard.md), [runtune](runtune.md)) are fully linked.

## G0 — Workload and decision trigger

**OBSERVED SOURCE (private):** A Python HTTP service with a command-line client. Clients ask it before making shared writes; it records versioned decisions and distinguishes local actions from writes that affect others. State lives in SQLite with a single-writer discipline. **Potential motive** for Go: high simultaneous client traffic and compiled deployment. There was **no demonstrated requirement** to switch.

## G1 — Existing evidence, not rerun

**REPORTED RESULT (private):** The repository's own scaling report describes a local load test with simulated clients, run after a round of in-language fixes (scoped queries and indexes, bounded history, a process-local write queue, idempotency). The report says the fixes brought the simulated workload within its targets, and it states openly what it did not measure: server CPU and memory, clients on several machines, and the deployed environment. None of this was rerun for this assessment.

**Conclusion:** No measured language bottleneck exists. The likely future limits are SQLite write serialization, connection handling and client retry behaviour. A language change would not remove any of them.

## G2 — Option comparison

| Option | Evidence / expected benefit | Disposition |
|---|---|---|
| STAY | In-language fixes met the simulated target; no second language to maintain | **Current preference** |
| OPTIMIZE | If real bursts fail: client jitter and backoff, measure queue and lock wait, admission control | **Next cheapest option** |
| ISOLATE | Only if an instrumented hot path proves CPU-bound; keep the HTTP interface | Conditional |
| PARTIAL PORT to Go | A stateless HTTP edge, only after a real baseline and black-box compatibility tests. Go alone cannot fix SQLite write serialization | Not justified |
| FULL MIGRATION | Moves authorization, storage, hooks and clients for no proven system-level gain | Reject at present |

## G3 — Dependency blast radius (static sample, not exhaustive)

| Edge | Direction | Contract / risk | Grade |
|---|---|---|---|
| Hooks, CLI and remote workers → HTTP endpoints | IN | Session authentication, JSON shapes, allow/deny decisions, deliberate difference between a denial and an outage, offline grace period | OBSERVED SOURCE for contracts; consumer census UNKNOWN |
| Service → presence, source-control provenance, database | OUT | Session permissions, drift semantics, idempotency, transactions | OBSERVED SOURCE |
| Service ↔ SQLite state and migrations | SHARED | Backfills, indexes, restore, one-writer requirement | OBSERVED SOURCE; deployment UNKNOWN |
| Deployment, scheduler, secrets, client versions in the field | IN / SHARED | Token rotation, rollback, version drift between clients and server | **UNKNOWN — BLOCKER** |

**Critical risks:** replacing the service can change what clients are allowed to write; status codes and network failures are intentionally treated differently; schema migrations can make older clients incompatible. No cross-repository search of real consumers or production telemetry was available.

## G4 — Judge

**OBSERVED SOURCE (private):** The test suite covers scaling invariants, durability, ordering conflicts, isolation, restore and old-client compatibility. **UNKNOWN:** whether the tests pass today (not run), whether they detect seeded faults, and whether any of them would work as a language-neutral black-box judge.

**Required before any port:** a black-box HTTP fixture set covering explicit denial versus outage, isolation between sessions, ordering conflicts, old and new clients, restart and restore, and schema compatibility, with deliberately broken authorization and ordering to prove the judge can fail.

## G5–G7 — Pilot and authorization

**Not run.** Conditional pilot: after measuring the deployed workload and finding a breached target, first retry in Python with client burst caps, admission control and jitter. Only if that still fails, build a small stateless boundary in Go with the Python service and SQLite kept as the reference. Measure the full request path, not the Go handler alone.

**Gates:** G0 PASS · G1 PARTIAL (repository-reported local benchmark) · G2 PASS (qualitative) · G3 BLOCK (no runtime consumer or deployment closure) · G4 BLOCK (independent judge unproven) · G5 NOT RUN · G6 NOT AUTHORIZED · G7 NOT RUN.

**Revisit when:** a sustained deployed latency or capacity failure, unacceptable cold start, memory or cost, or a packaging requirement is verified. **Best immediate action:** profile the deployed service and client burst behaviour before discussing a Go port.
