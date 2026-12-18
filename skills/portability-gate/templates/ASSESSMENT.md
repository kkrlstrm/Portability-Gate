# Portability Gate — Assessment

> Working paper. No change is authorized by filling this form. Label every claim with a grade from [EVIDENCE.md](../EVIDENCE.md) (**PRODUCTION OBSERVED / REPRODUCED / OBSERVED SOURCE / REPORTED RESULT / OWNER STATEMENT / SPIKE RESULT / EXTERNAL REPORT / INFERRED / UNKNOWN**) and provide the source.

## Identity and decision trigger

- Current-action recommendation (STAY / OPTIMIZE / ISOLATE / PARTIAL PORT / FULL MIGRATION / INVESTIGATE):
- Migration readiness (BLOCKED / ASSESSABLE / PILOT APPROVED / ROLLOUT APPROVED):
- Evidence scope (source only / tests reproduced / live observability) and gaps:
- Assessment ID/date/author:
- Target repo(s), pinned commit(s), branch and deployed version(s):
- Component, entry points, current language/runtime, boundary:
- Production/local context; user impact:
- Accountable engineering / operational / security / data owners:
- Decision trigger and observed symptom:
- Deadline and reason:
- Current requirement, quantified target, forecast requirement and confidence:
- In scope / explicitly out of scope:

## Intake

Method: [INTERVIEW.md](../INTERVIEW.md). Record answers as given; do not fill gaps from assumption.

- Interviewed (names/roles) and dates:
- Permissions given: run tests/benchmarks (yes/no) · web research (yes/no, cap) · spikes (yes/no, count, time box, installs allowed):
- Hard constraints stated:
- Direction (one to three years) and payback horizon:
- Wider goals stated openly (e.g. language standardization):
- Matrix weights: see [DECISION-MATRIX.md](DECISION-MATRIX.md)

| # | Round | Question | Answer | Who / date | Grade | Verified against code? |
|---|---|---|---|---|---|---|
| | 1 | | | | OWNER STATEMENT | |
| | 2 | | | | | |

**Open questions** (unanswered; each with who could answer it and what it could change):

-

## Gate status ledger

| Gate | Status (PASS / BLOCK / N/A) | Evidence | Owner | Reopen trigger |
|---|---|---|---|---|
| G0 Scope | | | | |
| G1 Baseline | | | | |
| G2 Alternatives | | | | |
| G3 Dependency census | | | | |
| G4 Independent judge | | | | |
| G5 Pilot | | | | |
| G6 Decision | | | | |
| G7 Rollout | | | | |

N/A requires a rationale. G4 or G5 may remain pending for a recommendation; they must be passed before authorizing a production change.

## Existing behavior and evidence

| Metric / invariant | Required | Observed baseline | Method/workload/platform | Date/source | Confidence |
|---|---|---|---|---|---|
| End-to-end latency p50/p95/p99 | | | | | |
| Throughput and workload concurrency | | | | | |
| CPU / peak RSS | | | | | |
| Startup / cold start | | | | | |
| Success/error/recovery | | | | | |
| Security and authority invariants | | | | | |
| Infrastructure / license / hosting cost | | | | | |
| Delivery and operational burden | | | | | |

Where no baseline exists, write UNKNOWN and prescribe a reproducible method.

## Alternative hypotheses

Always include incumbent and no-rewrite options. Do not score here: ratings belong in the [decision matrix](DECISION-MATRIX.md), where each one must cite reasons and evidence.

| Option | Hypothesized benefit and evidence | Build/verify cost | Operations/dual-stack cost | Risk and integration cost | How to falsify |
|---|---|---|---|---|---|
| STAY | | | | | |
| OPTIMIZE in current language | | | | | |
| ISOLATE hot path/replace dependency | | | | | |
| PARTIAL PORT to candidate(s) | | | | | |
| FULL MIGRATION to candidate(s) | | | | | |

- Workload type and constraints (I/O / CPU / latency / correctness / deployment / multi-tenant):
- Target language ecosystem/maturity/ABI/package/security support:
- Staff and coding-agent maintainability; debugger/observability support:
- Quantified expected benefit **range**, assumptions, break-even horizon:
- Cheaper fixes attempted, results, reasons not sufficient:
- Alternative intentionally not pursued and reason:

## External research and spikes

- External sources used (URL, author/org, published, retrieved, claim used), all graded EXTERNAL REPORT:
- Searches and page reads used / cap:
- Spike records ([SPIKE.md](SPIKE.md)) and the rating each one changed:

## Evidence risk and next action

- Dependency census file/reference:
- Critical unknowns and owners:
- Independent test judge and negative sensitivity test evidence:
- Pilot proposal and predeclared passing threshold:
- Rollback class R0/R1/R2/R3 and feasibility:
- Explicit non-performance contract risks:
- Decision matrix ([DECISION-MATRIX.md](DECISION-MATRIX.md)) reference, close-call result and confidence check:
- Preliminary verdict (STAY/OPTIMIZE/ISOLATE/PARTIAL PORT/FULL MIGRATION/INVESTIGATE):
- Confidence (LOW/MEDIUM/HIGH) and why:
- Smallest authorized next step **requested**, not assumed:
- Date/trigger to reassess:
