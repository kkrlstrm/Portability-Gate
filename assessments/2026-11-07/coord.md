# Field assessment: coord

**Assessment:** PG-2026-001 · **Source:** [coord @ 8d9342a](https://github.com/kkrlstrm/coord/tree/8d9342a50a7d5bd1011eae18fd9a2d71860e44fe) · **Date:** 2026-11-07  
**Current recommendation: STAY / optimize in Python only if a verified problem returns.**  
**Migration authorization: BLOCKED (INVESTIGATE if proposed).** No replacement built, benchmark run or cutover approved.

## G0 — Workload and decision trigger

**OBSERVED:** Python >=3.11 app with FastAPI/uvicorn/pydantic/typer/httpx and both `coord` and `coord-server` CLI entrypoints ([pyproject.toml](https://github.com/kkrlstrm/coord/blob/8d9342a50a7d5bd1011eae18fd9a2d71860e44fe/pyproject.toml)). HTTP transport in `coord/api/http.py` delegates rules to `services`; `Coordinator.preflight` distinguishes local actions from externally shared writes and captures versioned decisions ([coordinator.py](https://github.com/kkrlstrm/coord/blob/8d9342a50a7d5bd1011eae18fd9a2d71860e44fe/coord/services/coordinator.py)). **Potential motive** for Go: high simultaneous client traffic/compiled deployment; there is **no demonstrated requirement** to switch.

## G1 — Existing evidence, not rerun

**REPORTED:** [docs/SCALING.md](https://github.com/kkrlstrm/coord/blob/8d9342a50a7d5bd1011eae18fd9a2d71860e44fe/docs/SCALING.md) describes local HTTP load with **1,000 simulated agents at 42 requests/s**, after Python/SQLite optimizations: check p95 **8.8 ms**, preflight p95 **4.0 ms**, sync p95 **5.2 ms**; zero errors in the stated load trial (with one intermittent registration error in one run, not reproduced). Relative to old code, check p95 changed 42.3 → 8.8 ms. A reconnect storm changed 50.1 → 15.9–17.2 seconds (5.5 seconds with client concurrency capped at 50). These are **repository-provided results**, not independently executed here; the repo specifically discloses unmeasured server CPU/RSS, multi-machine agents and deployed Fly performance.

**OBSERVED:** The documented fixes included scoped SQL/indexes, bounded ref history, a process-local write queue, canonical repo IDs, ownership enforcement and idempotency. SQLite connection setup enforces WAL and a Python `RLock` around `BEGIN IMMEDIATE` ([db.py](https://github.com/kkrlstrm/coord/blob/8d9342a50a7d5bd1011eae18fd9a2d71860e44fe/coord/persistence/db.py)).

**Conclusion:** A migration hypothesis cannot claim a current measured language bottleneck; some future burst/scale issues appear to be SQLite write serialization, connection handling, and client retry/admission behavior, none automatically removed by Go/TypeScript/Rust.

## G2 — Option comparison

| Option | Evidence/expected benefit | Disposition |
|---|---|---|
| STAY | Published optimization achieved intended simulated model; avoids dual stack | **Current preference** |
| OPTIMIZE Python | If future real bursts fail, add client jitter/backoff, instrument queue/lock wait and server CPU/RSS, revisit admission control; scoped SQL already helped | **Next cheapest option** |
| ISOLATE | Only if instrumented hot path proves CPU-bound; retain HTTP/service interface | Conditional |
| PARTIAL PORT to Go | Consider separate stateless HTTP edge or Git facts worker only after a concrete baseline and compatibility tests; Go alone cannot fix SQLite serialization | Not yet justified |
| FULL MIGRATION | Moves auth, DB, hooks and clients for no proven system-level gain | Reject at present |
| TypeScript/Node or Rust | Runtime/packaging candidate only with workload justification; no inherent authorization benefit | Not prioritized |

The [SCALING](https://github.com/kkrlstrm/coord/blob/8d9342a50a7d5bd1011eae18fd9a2d71860e44fe/docs/SCALING.md) roadmap explicitly prioritizes backup/restore, jitter, retention/admission control before a possible PostgreSQL adapter or replicated service, and declines Redis/Kafka/Kubernetes as default dependencies.

## G3 — Dependency blast radius (static *sample*, not exhaustive)

| Edge | Direction | Contract / risk | Evidence | Confidence |
|---|---|---|---|---|
| Hooks/CLI/Fly workers → HTTP endpoints | IN | Header/session auth, JSON shapes, 4xx/200 distinction, preflight allow/deny and offline grace | [api/http.py](https://github.com/kkrlstrm/coord/blob/8d9342a50a7d5bd1011eae18fd9a2d71860e44fe/coord/api/http.py), [README](https://github.com/kkrlstrm/coord/blob/8d9342a50a7d5bd1011eae18fd9a2d71860e44fe/README.md) | Observed contracts; production consumer census UNKNOWN |
| Coordinator → Presence/Git provenance/DB | OUT | Session permissions, drift semantics, idempotency, transactions | [services/coordinator.py](https://github.com/kkrlstrm/coord/blob/8d9342a50a7d5bd1011eae18fd9a2d71860e44fe/coord/services/coordinator.py) | Observed |
| DB ↔ persisted SQLite + migrations | SHARED | Backfill, index, state revocation/restore, WAL and one-writer requirement | [persistence/db.py](https://github.com/kkrlstrm/coord/blob/8d9342a50a7d5bd1011eae18fd9a2d71860e44fe/coord/persistence/db.py), [SCALING](https://github.com/kkrlstrm/coord/blob/8d9342a50a7d5bd1011eae18fd9a2d71860e44fe/docs/SCALING.md) | Observed, deployment unknown |
| Git remote/worktrees and source identities ↔ service | IN/OUT | SHA, ancestry, canonical remote URL, branch observation ordering | [SCALING](https://github.com/kkrlstrm/coord/blob/8d9342a50a7d5bd1011eae18fd9a2d71860e44fe/docs/SCALING.md) | Reported/observed |
| External deployment, scripts, service versions, scheduler, secrets | IN/SHARED | Container options, token rotation, rollback and consumer version drift | `deploy/`, config and production access | **UNKNOWN—BLOCKER** |

**Critical risks:** replacing the coordinator can change what is allowed to push; status codes and network failures are intentionally different; migrations may make legacy binaries incompatible. **No verified cross-repo search of actual consumers or production service telemetry was available in this test.**

## G4 — Judge

**OBSERVED:** Test inventory includes `tests/test_scaling_invariants.py`, `test_api_and_durability.py`, `test_git_drift.py`, `test_gitfacts_e2e.py`, `test_sprite_checkpoints.py`. **REPORTED:** SCALING document says tests exercise stale/duplicate/conflicting sequenced syncs, idempotency, isolation, restore, payload limits and old-client compatibility. **UNKNOWN:** tests executed in this evaluation, seeded mutation detection and a truly language-neutral HTTP judge.

**Required before port:** external black-box HTTP fixture set covering explicit denial vs 4xx/outage, 403/404 isolation, session registration, sequence 409 behavior, old+new clients, Git drift, restart/restore and SQLite schema compatibility. Deliberately break auth and ordering to prove judge sensitivity.

## G5–G7 — Pilot and authorization

**Not run.** Proposed *conditional* pilot: after measuring real deployed workload and identifying a breached SLO, first rerun Python with optimized client burst cap/admission/jitter. Only if still failing, implement a **small stateless boundary** in Go while keeping current Python service and SQLite as reference. Benchmark full request path, not Go handler alone; include connection churn, p99, CPU/RSS, incidents, startup, packaging and dual-language ownership. Predeclare a material system-level gain, not arbitrary percentage. Rehearse rollback against schema/state snapshots; permit R0 only if state untouched, else classify R1/R2.

**Gates:** G0 PASS (scoped); G1 PARTIAL (repo-reported local benchmark); G2 PASS (qualitative options); G3 BLOCK (no runtime consumer/deploy closure); G4 BLOCK (independent judge unproven); G5 NOT RUN; G6 NOT AUTHORIZED; G7 NOT RUN.

**Revisit when:** sustained deployed p99 or capacity failure, unacceptable cold-start/memory/cost, or a packaging requirement is verified. **Best immediate action:** profile actual Fly deployment and client burst behavior before discussing a Go port.
