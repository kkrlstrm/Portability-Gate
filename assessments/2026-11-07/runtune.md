# Field assessment: runtune

**Assessment:** PG-2026-003 · **Source:** [runtune @ e66f14c](https://github.com/kkrlstrm/runtune/tree/e66f14c5c0f2838605775e0e9355c47df9e0cac3) · **Date:** 2026-11-07  
**Current recommendation: STAY in Python; selectively OPTIMIZE if a measured task-level bottleneck emerges.**  
**Migration authorization: BLOCKED (INVESTIGATE if proposed).**

## G0 — System and actual contracts

**OBSERVED:** RunTune is a Python >=3.10 package with zero required dependencies, optional psycopg/Playwright, and a `runtune` CLI ([pyproject.toml](https://github.com/kkrlstrm/runtune/blob/e66f14c5c0f2838605775e0e9355c47df9e0cac3/pyproject.toml)). The README describes collectors for Claude Code, Codex, Cursor, Antigravity and model-router traffic and an evidence→human approval→PR/measurement loop. Different agent trace formats are normalized into stable behavioral and evidence records.

**OBSERVED:** `runtune/lifecycle/promoter.py` is the guarded write boundary. It enforces named approver, source digest freshness, evidence ceilings, protected paths, staged/apply guards, and extra reasons for widening authority. `runtune/record/cursor.py` reads Cursor's internal SQLite format read-only and explicitly distinguishes completed, error and unsettled events. `runtune/experiment_selection.py` performs advisory Wilson-interval screening, states that overlap is a conservative heuristic, and requires trial and cost information.

## G1 — Baseline and existing proof

**REPORTED:** [docs/EVIDENCE.md](https://github.com/kkrlstrm/runtune/blob/e66f14c5c0f2838605775e0e9355c47df9e0cac3/docs/EVIDENCE.md) includes production telemetry samples, observed model/rule drift, and measured outcomes against controls. This is **evidence for the tool's evaluation claims**, *not* a performance benchmark showing Python CPU, memory, I/O or cold-start constraints.

**UNKNOWN:** sustained CPU/RSS, per-collector throughput, large Cursor DB read durations, weekly batch times, p95 aggregation, VM deployment costs, and exact time spent on remote services. None measured or rerun here. Replacing Python would not automatically improve correctness of agent-vendor event semantics.

## G2 — Alternatives

| Option | Rationale | Disposition |
|---|---|---|
| STAY | Collector and governance complexity makes source-language change high integration risk; no performance reason yet | **Recommended** |
| OPTIMIZE | If ingest stalls: profile SQLite query/index scans, incremental checkpoints, batch writes, parsing and network calls; improve within Python first | Conditional |
| ISOLATE | If one genuinely CPU-hot parser is found, compiled extension behind normalized event interface | Conditional |
| PARTIAL PORT | Go for a standalone long-running collection service, TS for Node-specific SDK adapters, Rust for proven parser/serialization hot paths | Conditional and unproven |
| FULL MIGRATION | Reimplements several host formats, approval/write gates, proof logic and deployment integration without measured gain | Reject |

## G3 — Visible dependency edges (not complete)

| Edge | Direction | Contract / risk | Source | Confidence |
|---|---|---|---|---|
| Local host transcript/state stores → event collectors | IN | Tool status, settled vs pending, Cursor format version, token/accounting coverage | [record/cursor.py](https://github.com/kkrlstrm/runtune/blob/e66f14c5c0f2838605775e0e9355c47df9e0cac3/runtune/record/cursor.py), [README](https://github.com/kkrlstrm/runtune/blob/e66f14c5c0f2838605775e0e9355c47df9e0cac3/README.md) | Observed format expectations; deployed source versions UNKNOWN |
| Collectors → normalized events / evidence / selection | OUT | JSON schema, call IDs, cost accounting, failure classifications, dedup and ordering | [experiment_selection.py](https://github.com/kkrlstrm/runtune/blob/e66f14c5c0f2838605775e0e9355c47df9e0cac3/runtune/experiment_selection.py), [record/cursor.py](https://github.com/kkrlstrm/runtune/blob/e66f14c5c0f2838605775e0e9355c47df9e0cac3/runtune/record/cursor.py) | Observed |
| Human review / approval → promoter → Git/target harness | IN/OUT | Named approver, stale-target refusal, widening reason, write guard, protected paths | [lifecycle/promoter.py](https://github.com/kkrlstrm/runtune/blob/e66f14c5c0f2838605775e0e9355c47df9e0cac3/runtune/lifecycle/promoter.py) | Observed |
| Optional DB, browser and notification integrations | SHARED | Psycopg, Playwright, Slack/email paths, CI/PR automation, credentials, scheduling | [pyproject.toml](https://github.com/kkrlstrm/runtune/blob/e66f14c5c0f2838605775e0e9355c47df9e0cac3/pyproject.toml), [README](https://github.com/kkrlstrm/runtune/blob/e66f14c5c0f2838605775e0e9355c47df9e0cac3/README.md) | Documented; deployed consumers UNKNOWN |
| Output artifacts → other agent harnesses | OUT/SHARED | Rules, skills, routes, agent settings, provenance and audit receipts | [promoter.py](https://github.com/kkrlstrm/runtune/blob/e66f14c5c0f2838605775e0e9355c47df9e0cac3/runtune/lifecycle/promoter.py) | Observed output contracts; actual consumers UNKNOWN |

**Consequence:** A seemingly innocent change in source language might change how a source marks failed tools or tokens, silently corrupt evaluations and produce *plausible but invalid* governance suggestions. A port of the promoter can weaken authorization. Preserve both behaviors, not just schema shape.

## G4 — Judge strategy

The independent judge must use fixed/sanitized multi-host transcript fixtures, not only current Python imports. Compare deduped normalized event streams and counts, unsettled exclusion, token source labels, per-host error and retry distinctions, proposal admission/withholding reasons, experiment selection results, and all authorizations. **Deliberately break** a status-code interpretation, missing cost, rule ceiling or staged target digest and confirm the judge fails. Verify no unapproved file writes or secrets in output. Existing tests under `tests/` were inventoried but not executed; mutation sensitivity is UNKNOWN.

## G5–G7 — Only after evidence

**Not run.** A plausible smallest pilot is one **read-only Cursor event adapter** with a stable normalized JSONL stream, only after full ingest/latency profiling shows a problem. Compare Python optimized collector versus TypeScript/Go/Rust under identical real/sanitized state.vscdb fixtures, batch sizes and checkpointing. Track event completeness, classification precision, RSS, CPU, speed, packaging, host version skew and dual-implementation cost. No write-stage changes during the pilot. Need version-skew and read-only source DB assurances.

**Gates:** G0 PASS; G1 BLOCK (no performance baseline), G2 PASS (qualitative alternatives), G3 BLOCK (external source+consumer census absent), G4 BLOCK (independent judge not verified), G5 NOT RUN, G6 NOT AUTHORIZED, G7 NOT RUN.

**Revisit when:** collector backlog or batch runtime exceeds operating window, memory cap is exceeded, version-specific SDK interoperability appears, or a measurable correctness/maintenance issue cannot be fixed in Python. Current direction: **STAY**.
