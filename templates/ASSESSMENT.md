# Portability Gate — Assessment

> Working paper. No change is authorized by filling this form. Grade every claim **OBSERVED SOURCE / REPORTED RESULT / REPRODUCED (in environment | off-site) / PRODUCTION OBSERVED / INFERRED / SEARCHED-NOT-FOUND (scope, window) / BLOCKED (policy) / UNKNOWN** and provide its source.

## Headline

- **Language decision** (STAY / STAY — unmeasured / PARTIAL PORT / FULL MIGRATION / INVESTIGATE):
- **Migration readiness** (NOT PURSUED / BLOCKED / ASSESSABLE / PILOT APPROVED / ROLLOUT APPROVED):
- **Engineering actions** (summary of the table below, or "none — G0 sweep complete"):
- **Fit note** (one sentence):

## Identity and decision trigger

- Assessment ID/date/author:
- Decision object (component / stack / deployment set / packaging layer / fleet) and members:
- Target repo(s), pinned commit(s), branch and deployed version(s); can each deployed artifact be mapped to a source SHA?
- Entry points, current language(s)/runtime(s), boundary:
- Operating context; run frequency; who waits on the result; user impact:
- Accountable engineering / operational / security / data owners:
- Evidence scope (source only / tests reproduced / live observability) and gaps:
- Decision trigger and observed symptom; grade of the trigger (REPORTED until checked) and result of checking it:
- Incident recurrence (≥2 incidents from one mechanism in 90 days):
- Deadline and reason:
- Current requirement, quantified target, forecast requirement and confidence:
- In scope / explicitly out of scope:

## Minimum evidence sweep (required for a STAY with no actions)

| Item | Result | Grade | Source |
|---|---|---|---|
| Trigger verified | | | |
| Output reconciled against an independent record (match rate) | | | |
| 7-day resource trend: CPU, memory HWM vs limit, network in/out | | | |
| Cost/load on each stateful dependency | | | |
| Incident recurrence | | | |
| How can this exit 0 with a wrong or incomplete result? | | | |

Any blank item makes the result `STAY — unmeasured`.

## Gate status ledger

| Gate | Status (PASS / PARTIAL / BLOCK / NOT PURSUED / N/A) | Evidence | Owner | Reopen trigger |
|---|---|---|---|---|
| G0 Scope and sweep | | | | |
| G1 Baseline | | | | |
| G2 Alternatives | | | | |
| G3 Dependency census | | | | |
| G4 Independent judge (incl. existing checks) | | | | |
| G5 Pilot | | | | |
| G6 Decision | | | | |
| G7 Rollout | | | | |

N/A and NOT PURSUED require a rationale. G4 or G5 may remain pending for a recommendation; they must be passed before authorizing a production change.

## Baseline

Workload profile(s) used (request path / process per call / always-on sidecar / batch / packaging layer): 

| Metric / invariant | Required | Observed | How it isolates this component; resolution | Where values are assigned | Method/window/platform | Grade |
|---|---|---|---|---|---|---|
| (profile-specific rows from FRAMEWORK.md G1) | | | | | | |
| Memory vs limit | | | | | | |
| Growth with accumulated state | | | | | | |
| Cost imposed on dependencies | | | | | | |
| Security and authority invariants | | | | | | |
| Delivery and operational burden | | | | | | |

### Wall-time or critical-path decomposition

| Phase / member | Share of wall time or critical path | Bound by (network / DB server / client CPU / disk / external API / fixed sleep / sibling) | Method | Grade |
|---|---|---|---|---|
| | | | | |

Where no baseline exists, write UNKNOWN and prescribe a reproducible method.

## Alternatives

Always include the incumbent. Do not assign imaginary scores.

### Engineering actions (current language)

| Type (RECONFIGURE / OPTIMIZE / REDESIGN / REPACKAGE / ISOLATE / HARDEN-JUDGE) | Change | Expected gain and ceiling | Build/verify cost | Risk | Judge needed? | Rollback class | Predeclared threshold | Readiness |
|---|---|---|---|---|---|---|---|---|
| | | | | | | | | |

### Language options

| Option | Hypothesized benefit, ceiling and evidence | Build/verify cost | Operations/dual-stack cost | Risk and integration cost | How to falsify |
|---|---|---|---|---|---|
| STAY | | | | | |
| PARTIAL PORT to candidate(s) | | | | | |
| FULL MIGRATION to candidate(s) | | | | | |

- Workload type and constraints (I/O / CPU / latency / correctness / deployment / multi-tenant):
- Which G1 row justifies each language candidate considered:
- Target language ecosystem/maturity/ABI/package/security support:
- Staff and coding-agent maintainability; debugger/observability support:
- Quantified expected benefit **range**, assumptions, break-even horizon:
- Alternative intentionally not pursued and reason:

## Fit note

- Best-fit language and architecture for this workload if built today, and why (graded):
- Gap to the incumbent: none / exists but priced out by switching cost (name the costs) / exists and not priced out:

## Evidence risk and next action

- Dependency census file/reference:
- Critical unknowns and owners:
- Existing checks: seeded mutants detected / seeded; outputs not covered:
- Independent judge for each contract-changing action or port:
- Pilot proposal and predeclared passing threshold:
- Rollback class (R0-config / R0 / R1 / R2 / R3) and feasibility:
- Explicit non-performance contract risks:
- Confidence (LOW/MEDIUM/HIGH) and why:
- Smallest authorized next step **requested**, not assumed:
- Date/trigger to reassess:
