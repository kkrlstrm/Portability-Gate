# Portability Gate — Decision Standard v0.2

## Purpose and scope

Determine whether to **STAY**, **OPTIMIZE**, **ISOLATE**, **PARTIAL PORT**, **FULL MIGRATION**, or **INVESTIGATE**. This applies to Python, JavaScript/TypeScript, Go, Rust, Java, or any other source/target language. The target is not chosen in advance. Migration is not a synonym for optimization or modernization.

**Two separate outputs:** a **present-action recommendation** (which may be STAY with named evidence gaps) and **migration readiness** (BLOCKED / ASSESSABLE / PILOT APPROVED / ROLLOUT APPROVED). A negative recommendation does not claim the environment is fully verified; a migration authorization requires all applicable proof gates.

**Standing rule:** assess read-only. No edits, dependency installation, production calls, migration implementation, infrastructure mutation, or benchmark that changes persistent state without explicit authorization. A request to "assess migration" is not approval to migrate. Two activities are allowed only with their own explicit permission, usually given at intake: web research within a stated cap ([EVIDENCE.md](EVIDENCE.md)), and throwaway spikes outside the target repository ([SPIKES.md](SPIKES.md)).

## Decision rules: hard gates before trade-off scoring

- A failed safety gate is **not** offset by low latency, reduced cost, or fewer LOC.
- Evidence must identify a verifiable source (path + symbol + line, command output, trace, dashboard window, deployment manifest, named person, or cited URL). Grade every claim with the grades in [EVIDENCE.md](EVIDENCE.md): **PRODUCTION OBSERVED**, **REPRODUCED**, **OBSERVED SOURCE**, **REPORTED RESULT**, **OWNER STATEMENT**, **SPIKE RESULT**, **EXTERNAL REPORT**, **INFERRED**, **UNKNOWN**. Each grade states what it can and cannot support. Never treat published benchmark figures, forum claims or spike timings as reproduced measurements of the target workload.
- Keep *requirements* separate from *solution preference*. No "Python is slow", "Rust is safe", or "Go scales" without workload-level evidence.
- Prefer the smallest *reversible* change that solves a documented problem. Sunk cost is not a reason to stay; novelty is not a reason to leave.
- Don't conflate structural translation (same behavior/architecture) with redesign. Redesign invalidates simple line-for-line parity assumptions and requires separate acceptance criteria.
- Explicitly name what is **out of scope**, and preserve current invariants, consumer contracts, and incident procedures unless changes are approved.
- The agent proposing a change must not be the only party adjudicating its correctness. Human approval required at G6 and before production writes. The independent judge cannot be relaxed by the implementation agent.

## G0 — Frame the decision

**Start with the intake interview** ([INTERVIEW.md](INTERVIEW.md)). Round 1, before reading code, collects the trigger, direction and payback horizon, hard constraints, people and languages, known consumers, existing evidence, permissions for this assessment, and the matrix weights. Round 2, after reading code, asks about what was found: unlisted entry points, shared state, failure policies, untested promises. Answers are graded OWNER STATEMENT. Unanswered questions are recorded as UNKNOWN, never filled in by the assessor.

Record: component/surface; source language; operating context (local CLI / lib / service / batch / worker / SDK); owners; release frequency; environment and OS targets; SLAs/SLOs; deadline and why now; users and actual consumers. Document a measurable pain or credible requirement with a date, such as p99 > target, RSS above container limit, unsupported platform, a correctness problem, packaging requirement, or quantified maintenance drag.

**Early exit STAY** when incumbent meets current and credible forecast requirements, no costly risk is emerging, and migration has no demonstrated incremental value. Forecast risks can justify *INVESTIGATE*, not an invented urgency. Mandatory platform/security constraints may justify migration even without performance pain, but must be documented as requirements.

## G1 — Baseline before prescribing

Establish a reproducible representative baseline:
- workload definition, dataset size/distribution, concurrency and duration, traffic mix, hardware, language/runtime versions, dependency versions, region, external latency, cold vs warm conditions;
- latency p50/p95/p99, throughput, CPU, RSS/peak memory, startup, resource/cost per useful task, errors/timeouts, recovery, and correctness where relevant;
- operational cost: delivery speed, debugging, packaging, on-call burden, security support, development effort, and team/agent fluency;
- measurement quality: sample count, repeats, confidence/variance and measurement overhead.

**Rule:** no universal language performance estimates. Compare on identical workloads, resource ceilings, and realistic deployment conditions. If a proposed migration needs quantitative justification and the baseline cannot be reproduced, migration readiness is **BLOCKED/INVESTIGATE**. This does **not** preclude a low-cost **STAY** recommendation where there is no credible reason to change: record the evidence gaps and a revisit trigger.

## G2 — Competing alternatives: cheap fixes first

Evaluate a fair shortlist, including all relevant **non-migration** options:
1. **STAY:** no change, monitoring, revisiting at a named trigger.
2. **OPTIMIZE:** profile; algorithm/data-structure improvements; better queries, indexes, caching, batching; bounded async concurrency; fewer network roundtrips; typing, tests, packaging and deployment fixes.
3. **ISOLATE:** swap a library/provider, native/compiled hot path behind existing API, move work to a process/queue, adjust runtime or infrastructure, use FFI (e.g. Rust extension with maturin) while preserving consumers.
4. **PARTIAL PORT:** move a module/service/CLI with explicit contract; retain incumbent around it.
5. **FULL MIGRATION:** entire application or service; only when partial approaches cannot meet requirements or total cost is demonstrably favorable.
6. **INVESTIGATE:** missing evidence, opaque dependency, unvalidated benefit, unavailable judge, or unresolved rollout.

For each credible option: name expected gain *and uncertainty*, dependencies and compatibility, target libraries and maturity, packaging, deployment, support lifecycle, cross-platform portability, contributor/tool familiarity, debuggability, testing cost, change surface and long-term dual-stack cost. Consider **TypeScript/Node.js** for evented I/O and JS integrations, **Go** for simple compiled service distribution and concurrency, **Rust** for resource-sensitive/native boundaries, **Python** for rapid, data- and evaluation-heavy workflows. These are prompts to investigate, **not verdicts**.

**Economics:** Compare lifetime value, not LOC. Estimate:
`net value = operational savings + measurable capability/correctness benefit - build/verification cost - deployment/rollback cost - interoperability cost - continuing maintenance/training cost - expected regression/incident exposure`.
Show range and assumptions, horizon and break-even. For non-financial safety requirements, use hard constraints rather than monetizing away safety. Don't claim precise ROI without data.

**External research (opt-in).** With permission, research each candidate target's ecosystem: equivalents for the slice's dependencies, maintenance and license, platform support, known pitfalls for this source → target pair, and published write-ups of comparable migrations. Grade findings EXTERNAL REPORT. They inform ratings and questions; they never pass a gate or establish a baseline. Rules in [EVIDENCE.md](EVIDENCE.md).

**Spikes (opt-in).** With permission, build throwaway spikes to answer single questions that could change a rating: does the target have the library, what does the boundary cost, what does one representative function look like reimplemented, does the obvious in-language fix move the hot path. Spikes run outside the target repository, are time-boxed, are graded SPIKE RESULT, and never become the port. Rules in [SPIKES.md](SPIKES.md).

**Decision matrix.** Draft the [decision matrix](DECISION-MATRIX.md) here and finish it at G6: screen each option against the gates (ELIGIBLE / BLOCKED / OUT), apply the owner's weights fixed at intake, list every reason for and against with its grade, rate options from −2 to +2 relative to STAY, and test the result for close calls and weak evidence. The preliminary verdict comes from this draft.

## G3 — Dependency radius and boundary closure (blocking)

Run [DEPENDENCIES.md](DEPENDENCIES.md). Trace both directions at **code, runtime, data, deployment, and human-process** levels. Catalogue direct and transitive imports, call sites, consumers outside the repo, versioned APIs, queue producers/consumers, contracts, state formats, configuration, cron, deploy/build, credentials, dashboards, runbooks and owners. Enumerate dynamic/reflective uses, plugins, shell calls, generated code, environment-dependent references and unknown production clients.

Every edge should have:
`source | target | direction | type | contract | discovery method | evidence | owner | compatibility risk | disposition`.

Classify each consumer as verified compatible, requires adaptation, retained via shim, deliberately retired with owner sign-off, or unknown. Static tools provide a **floor**, not completeness; Grimp is for Python imports, not a production-system dependency map.

**Blocking:** unknown high-consequence edges, unowned shared state, an unbounded consumer census, irreversible storage changes, or unverified rollback routes -> **INVESTIGATE**. Risk acceptance is explicit and human-owned; silence is not consent.

## G4 — Build an independent judge before translating

A test suite is a valid judge **only when** it exercises the public boundary that will survive migration, is deterministic enough to make meaningful comparisons, and detects seeded failures.

Capture current behavior and approved contracts in a language-neutral harness: golden fixtures, property/metamorphic tests, differential tests, schema checks, behavior under failure, idempotency/ordering, security/authorization and audit invariants, data migration, concurrent and restart behavior.

- Test the judge against the incumbent *and deliberately broken implementations*. If it passes broken behavior, tighten it.
- Account for intentional behavior changes with separate contract versioning and sign-off.
- Define equivalence: exact bytes when required; otherwise tolerances, canonicalization and explicit permitted differences.
- Avoid only testing imported internals that will disappear. Avoid mutating production resources while recording fixtures.
- Pin inputs, versions, test configuration, and evidence artifacts. Do not let implementing agents change the oracle inside their own fix loops.

Without a sensitive, independent judge -> **BLOCK any migration**, not an unguarded port. An unchanged implementation need not commission a new judge merely to remain unchanged.

## G5 — Smallest valuable pilot

Choose one slice that is both **representative of the pain** and **bounded by a stable contract**. Don't pick a toy slice that hides cross-boundary overhead. Decide in advance: pilot duration/budget cap, target languages, quality threshold, measurable win needed, tests and incident rollback rehearsal.

Evaluate side-by-side using the same fixtures and deployment ceilings. Include cross-language call overhead, serialization, cold starts, memory, build/publish complexity, operational debugging, CI time, security surface, and behavior with queue backpressure, failures, retries and concurrency. Instrument the cost of writing and reviewing the new language. Keep the incumbent callable and validate both outputs. Record negative results.

## G6 — Verdict and authorization

Apply hard gates first (G0–G5) **for any language-changing approval**. A *possible* win is insufficient. For a STAY/OPTIMIZE recommendation with no migration authorized, mark gates not performed or blocked rather than implying full certification. State separately: **(1) current recommendation; (2) migration readiness; (3) evidence gaps and revisit triggers.** The recommendation comes from the completed [decision matrix](DECISION-MATRIX.md): the top ELIGIBLE option is the verdict; if the top option is BLOCKED, the verdict is INVESTIGATE with the gates to close; the matrix's close-call and confidence results are reported with it. Use [templates/DECISION-RECORD.md](templates/DECISION-RECORD.md).

| Verdict | Required logic |
|---|---|
| STAY | Requirements met, no evidence of material gain or cost/risk dominates; document revisit trigger |
| OPTIMIZE | Existing language can meet need with smaller, safer work |
| ISOLATE | Constraint can be resolved behind existing contract without broad port |
| PARTIAL PORT | Representative pilot proves material net benefit and all boundaries are closed |
| FULL MIGRATION | Partial/in-language alternatives ruled out; entire migration verified as viable and total value supports it |
| INVESTIGATE | Missing baseline, unknown critical dependency, invalid judge, unmeasured pilot, disputed owner, unsafe rollback |

A recommendation is not permission to deploy. Sign-off needs: accountable owner, reviewer independent of implementation, deployment owner for production, date, evidence hashes/links, residual risk, expiration/review trigger and conditions. For high-consequence changes consider security/privacy/data owners. Reject "GO because agent says so."

## G7 — Deployment and post-cutover

Use [VALIDATION.md](VALIDATION.md). Progressive rollout, canary, shadow/differential mode where safe, frozen comparison windows, alerting, an on-call owner, rollout abort thresholds and **tested** rollback of binaries and state. Data/schema migrations need expand-and-contract, backward compatibility and forward recovery; "roll back the git commit" is *not* enough. Retire incumbent only after observation and explicit decommission decision. Track correctness, incidents, cost, regressions, build/release burden and drift. If upstream continues changing during a partial port, define a sync/dual-maintenance policy.

## Risks that forbid casual automation

Authorization, money movement, privacy/PII, destructive actions, credentials, multi-tenant separation, audit correctness and schema writes require negative/adversarial tests and person-owned sign-off. A performance win cannot weaken a system guarantee.

## Artifacts and stop conditions

- Produce an assessment even when verdict is STAY; concisely document what was checked, the intake answers and open questions, the decision matrix, and any spike records.
- Evidence is append-only for evaluations; corrections cite previous versions rather than silently replacing a benchmark.
- No implementation before human-approved pilot; no cutover before independent judge and rollback.
- Agents should finish with a concise verdict, reasons, uncertainties, blast radius, lowest-cost next step and exact authorization requested.
