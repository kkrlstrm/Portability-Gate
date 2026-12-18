# Portability Gate field test — 2026-11-07

**Scope:** Read-only static/source-evidence trial on three existing Python repositories: [callusguard](callusguard.md), [runtune](runtune.md), and a private coordination service ([case C](private-coordinator.md)). Case C's source is private, so its published summary omits links, identifiers and measurements. Assessments were written into Portability Gate only. Source repositories were not changed.

**What was actually tested:** Applying G0–G7 to pinned GitHub source revisions, setup metadata, selected source files, test inventories and existing published test/benchmark reports. **What was NOT tested:** executing source tests, running new benchmarks, discovering production-only consumers, collecting telemetry, validating actual deployment, deliberate judge mutations, migration implementation or rollback rehearsals. Existing repo benchmark claims are **reported by their authors**, not independently replicated.

| Repo | Candidate boundary | Preliminary outcome | Language-change authorization? | Primary reason |
|---|---|---|---|---|
| [case C (private)](private-coordinator.md) | HTTP coordination service + SQLite concurrency | **STAY** current implementation; **OPTIMIZE** if a constraint emerges | **No** | The repository's own load test showed in-language fixes met its simulated target; deployed CPU/RSS and real multi-machine behaviour unmeasured |
| [callusguard](callusguard.md) | Synchronous PreToolUse hook and rule engine | **STAY**; optionally **INVESTIGATE** isolated compiled hook only after measurements | **No** | Dependency-free/std-lib design and host-specific byte/exit semantics already minimize integration overhead; no measured bottleneck |
| [runtune](runtune.md) | Event adapters/evaluation/approval pipeline | **STAY**; **OPTIMIZE** narrowly for a proven issue | **No** | Work is dominated by compatibility and evidence correctness constraints, with no current computational bottleneck demonstrated |

**Interpretation:** `STAY`/ `OPTIMIZE` are current recommendations, **not** an assertion all G0–G7 gates passed. G1, G3 cross-system completeness, G4 mutation sensitivity, G5 alternative-language pilots and G7 deploy/rollback remain unverified. If someone seeks production migration approval, outcome is **INVESTIGATE/BLOCKED** until those gates close. This separates a defensible *no rewrite now* decision from a fully certified migration candidate.

Later: [retrospective cases](../retrospective/README.md) apply v0.2 to two published migrations, including one where the gate reaches PARTIAL PORT.

## Framework stress-test findings

1. **Useful:** The framework prevented turning "Go might be faster" into a port recommendation for a system already optimized in Python.
2. **Useful:** Import-only dependency maps would have missed launch hooks, host JSON/exit code contracts, SQLite state, published CLI entrypoints, and version-specific Cursor/agent formats.
3. **Useful:** The correct dependency risk differs between a distributed coordinator, an inline guard hook, and a local telemetry tool even though each uses Python.
4. **Gap:** The framework should explicitly distinguish **assessment completeness** from **migration readiness**. A no-go recommendation needs less expensive proof than a production go decision, but must not disguise missing metrics. See [recommended amendment](FRAMEWORK-FEEDBACK.md).
5. **Gap:** Operational access limits and pre-existing benchmark reports need an evidence-grade designation; repository claims are not reproduced measurements.
6. **Gap:** Need automated but *non-authoritative* code/import census, contract identification, CI/parity gate runner, benchmark result capture, and policy to avoid over-counting test fixtures as actual consumers.
7. **Gap:** Define revisit triggers for "STAY" (e.g., verified p99 SLO breach, memory cap, packaging obstacle), without inventing thresholds.
8. **Gap:** The field test could not validate its hardest claim—completeness of cross-service runtime dependency discovery—from GitHub alone.

## Evidence boundaries

- Pinned source SHAs (public cases): `callusguard@b5cd9105ad8a2e4b44020d3a6947f81a04f953d4`, `runtune@e66f14c5c0f2838605775e0e9355c47df9e0cac3`.
- GitHub static source verified by direct file read. The code behind repo links may advance; use these SHAs for reproduction.
- No production secrets, machine access, external execution or network benchmarks were used.
- Evidence classification: **OBSERVED** means directly read in the pinned repository; **REPORTED** means a repository document says it measured something, not that this assessment independently reran it; **INFERRED** is reasoned from implementation; **UNKNOWN** requires a future measurement/inventory.
- Each report includes gate disposition, inbound/outbound/shared edges, test contract, cheapest-fix analysis, candidate pilot, cutover blockers and a revisit trigger.
