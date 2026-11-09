# Portability Gate — Decision Standard v0.2

## Purpose and scope

Determine whether a system should keep its language, and what work it needs either way. This applies to Python, JavaScript/TypeScript, Go, Rust, Java, or any other source/target language. The target is not chosen in advance. Migration is not a synonym for optimization or modernization.

**Three separate outputs.** Every assessment states all three in its headline:

1. **Language decision:** `STAY | PARTIAL PORT | FULL MIGRATION | INVESTIGATE`, with **migration readiness** `NOT PURSUED | BLOCKED | ASSESSABLE | PILOT APPROVED | ROLLOUT APPROVED`. NOT PURSUED means no evidence justified assessing a port and its gates were not run; BLOCKED means a port was assessed and a gate fails.
2. **Engineering actions:** zero or more typed actions in the current language (see G2), each with its own readiness, predeclared threshold and rollback class. A STAY with an empty action list is a claim that nothing needs doing, and must meet the evidence sweep in G0.
3. **Fit note:** the language and architecture that best fit the workload if it were built today, and whether any gap to the incumbent is priced out by switching cost. This separates "Python fits" from "Python does not fit, but leaving costs more than staying".

A negative language decision does not claim the environment is fully verified; a migration authorization requires all applicable proof gates.

**Standing rule:** assess read-only. No edits, dependency installation, production calls that change state, migration implementation, infrastructure mutation, or benchmark that changes persistent state without explicit authorization. A request to "assess migration" is not approval to migrate.

## Decision rules: hard gates before trade-off scoring

- A failed safety gate is **not** offset by low latency, reduced cost, or fewer LOC.
- Evidence must identify a verifiable source (path + symbol + line, command output, trace, dashboard window, deployment manifest, or named human owner). Grade evidence as **OBSERVED SOURCE**, **REPORTED RESULT** (not rerun), **REPRODUCED** (actual command and artifacts; qualify as *in environment* or *off-site*), **PRODUCTION OBSERVED** (authorized operational record), **INFERRED**, **SEARCHED-NOT-FOUND** (state scope and time window), **BLOCKED (policy)** (looking was refused; name who can unblock) or **UNKNOWN** (nobody looked). Never treat published repository benchmark figures as independently reproduced.
- An end-to-end figure derived from micro-measurements is INFERRED. State the scaling assumption (linear in rows, bytes, calls) and cross-check it against at least one production observation where one exists.
- Keep *requirements* separate from *solution preference*. No "Python is slow", "Rust is safe", or "Go scales" without workload-level evidence.
- Prefer the smallest *reversible* change that solves a documented problem. Sunk cost is not a reason to stay; novelty is not a reason to leave.
- Don't conflate structural translation (same behavior/architecture) with redesign. Redesign invalidates simple line-for-line parity assumptions and requires separate acceptance criteria.
- Explicitly name what is **out of scope**, and preserve current invariants, consumer contracts, and incident procedures unless changes are approved.
- The agent proposing a change must not be the only party adjudicating its correctness. Human approval required at G6 and before production writes. The independent judge cannot be relaxed by the implementation agent.

## G0 — Frame the decision

**Decision object.** Record which of these is being assessed: `component` (one deployable unit), `stack` (several units that run together on one event, e.g. a hook chain), `deployment set` (one codebase running as several instances or versions), `packaging layer` (base images, runtimes and installers shared across units) or `fleet` (many units). Stacks, deployment sets, packaging layers and fleets use the matrix census in [templates/DEPENDENCY-CENSUS.md](templates/DEPENDENCY-CENSUS.md) and may carry per-member decisions.

Record: decision object and members; source language(s) and runtimes; operating context (local CLI / hook / lib / service / sidecar / batch / worker / SDK / packaging); owners; release frequency; **run frequency and who waits on the result**; environment and OS targets; SLAs/SLOs; deadline and why now; users and actual consumers; whether each deployed artifact can be mapped to a source SHA.

**Trigger verification.** Document a measurable pain or credible requirement with a date, such as p99 > target, RSS above container limit, unsupported platform, a correctness problem, packaging requirement, or quantified maintenance drag. A symptom stated in documentation, comments or tickets is REPORTED until it is REPRODUCED or PRODUCTION OBSERVED. If the trigger does not reproduce, record the contradiction as a finding and do not frame the assessment around it.

**Incident recurrence counts as a requirement.** Two or more incidents in 90 days from the same mechanism (an unpinned version, a missing dependency in one image, a deploy that interrupts a job), even if each was fixed locally, are a measurable correctness requirement.

**Minimum evidence sweep before a STAY with no actions.** The early exit "incumbent meets requirements, nothing to do" requires, for a deployed component:

1. the trigger, if any, verified as above;
2. one reconciliation of the component's output against an independent record of the same work (source files, upstream logs, a second system), with a match rate. A component whose only evidence of health is its own counters cannot early-exit;
3. at least 7 days of resource trend: CPU, memory high-water mark against its limit, network in and out;
4. one cost or load figure from each stateful dependency (database transfer and compute, API quotas, machine caps);
5. the incident-recurrence check above;
6. an answer to "how can this exit 0 with a wrong or incomplete result?" from reading the code.

If any item cannot be obtained, the result is **`STAY — unmeasured`** with the missing items listed. It is not a clean STAY. Mandatory platform/security constraints may justify migration even without performance pain, but must be documented as requirements.

## G1 — Baseline before prescribing

Pick the **workload profile** that matches the decision object and fill its required rows. A component can need more than one.

| Profile | Required rows |
|---|---|
| Request path (API, RPC) | server time vs network time, split; p50/p99 of server time; error rate; requests per day; cost per request in each dependency |
| Process per call (hooks, CLI wrappers, git hooks) | process spawn floor; interpreter or runtime startup; import cost; calls per day; **composition with siblings** (parallel → cost is the maximum; serial → the sum); critical-path gain per option |
| Always-on sidecar or recorder (logger, collector, shipper) | caller-blocking latency vs completion latency; **loss rate against an independent record**; freshness lag p50/p99 end to end; time to detect a failure; restart and startup dependencies |
| Batch | run-time trend over ≥30 days; completion rate; deadline and the next scheduled event it must finish before; **wall-time decomposition** by bound (network, DB server, client CPU, disk, external API, fixed sleeps); bytes moved per run, from where to where |
| Packaging layer / fleet | **runtime census**: which runtime executes code at run time vs only at build time; interpreter versions in production vs in the test gate; version determinism (same commit → same versions?); image size by layer; files touched per fleet-wide change; boot-to-work latency |

Every profile also records: memory against its limit, growth with accumulated state (what grows with time or history rather than load, current size, growth rate), cost imposed on dependencies, operational burden, and measurement quality (samples, repeats, variance).

**Measurement rules.**
- **Isolation and resolution.** For each metric, state how it isolates this component (control group, subtraction, direct instrumentation) and its resolution. A metric coarser than the effect being measured is UNKNOWN, not zero.
- **Where values are assigned.** For every timestamp or counter, record where it is assigned (client, receiver, worker, database default). A metric assigned downstream of a queue measures the queue's output, not its input.
- **Where latency is measured.** A client-side figure must carry server-side timing or be labelled "includes network round trip of X ms".
- **Flat across load means fixed or state-driven cost.** If a metric does not move across a large change in load, name it as such and find what it does scale with.
- **State the log window.** Any claim drawn from logs states the retention window it covers.

**Ceiling.** For any option that speeds up a slice, record `max achievable gain = share of wall time or critical path in that slice × runs per period`. An option whose ceiling is below the predeclared improvement threshold is not credible and is not carried into G5.

**Rule:** no universal language performance estimates. Compare on identical workloads, resource ceilings, and realistic deployment conditions. When identical workloads do not exist across alternatives (e.g. different apps), cross-comparisons are INFERRED and a same-unit A/B is required in G5 before any quantitative claim. If a proposed migration needs quantitative justification and the baseline cannot be reproduced, migration readiness is **BLOCKED/INVESTIGATE**.

## G2 — Competing alternatives: cheap fixes first

Evaluate a fair shortlist. The language decision and the engineering actions are assessed together, but recorded separately.

**Engineering action types (current language):**
1. **RECONFIGURE:** change the execution model through configuration only: synchronous to asynchronous, per-call process to resident daemon, merge or split hooks, schedule changes. Rollback class R0-config.
2. **OPTIMIZE:** profile-driven code changes: algorithms, data structures, queries and indexes, caching, batching, bounded concurrency, fewer round trips, lazy imports; **data movement** (move the computation to the data, materialize or incrementalize derived data, transfer only needed columns).
3. **REDESIGN:** same language, different architecture (e.g. spool to disk and batch to the database instead of writing row by row). Needs its own acceptance criteria and a judge (G4).
4. **REPACKAGE:** same language and code, different base image, runtime, installer, pinning or distribution.
5. **ISOLATE:** replace one dependency or provider, or put a native/compiled hot path behind the existing interface (e.g. a Rust extension built with maturin) while preserving consumers.
6. **HARDEN-JUDGE:** strengthen an existing regression, drift or contract check that failed seeded-mutant testing (G4).

**Language options:**
1. **STAY:** no language change; revisit at a named trigger.
2. **PARTIAL PORT:** move a module, service or CLI with an explicit contract; retain the incumbent around it.
3. **FULL MIGRATION:** only when partial approaches and in-language actions cannot meet requirements or total cost is demonstrably favorable.
4. **INVESTIGATE:** missing evidence, opaque dependency, unvalidated benefit, unavailable judge, or unresolved rollout.

For each credible option: name expected gain *and uncertainty* with its ceiling from G1, dependencies and compatibility, target libraries and maturity, packaging, deployment, support lifecycle, cross-platform portability, contributor/tool familiarity, debuggability, testing cost, change surface and long-term dual-stack cost.

Consider **TypeScript/Node.js** for evented I/O and JS integrations, **Go** for simple compiled service distribution and concurrency, **Rust** for resource-sensitive/native boundaries, **Python** for rapid, data- and evaluation-heavy workflows. These are prompts to investigate, **not verdicts**. A language prompt applies only when the constraint it addresses exists in the G1 baseline; cite the row.

**Economics:** Compare lifetime value, not LOC. Estimate:
`net value = operational savings + measurable capability/correctness benefit - build/verification cost - deployment/rollback cost - interoperability cost - continuing maintenance/training cost - expected regression/incident exposure`.
Show range and assumptions, horizon and break-even. When one option addresses every measured defect at the lowest cost and risk, a qualitative dominance argument is acceptable; require numbers only when options trade off. For non-financial safety requirements, use hard constraints rather than monetizing away safety. Don't claim precise ROI without data.

## G3 — Dependency radius and boundary closure (blocking for ports)

Run [DEPENDENCIES.md](DEPENDENCIES.md). Trace both directions at **code, runtime, data, deployment, build, distribution, and human-process** levels. Catalogue direct and transitive imports, call sites, consumers outside the repo, versioned APIs, queue producers/consumers, contracts, state formats, configuration, cron, deploy/build, credentials, dashboards, runbooks and owners. Enumerate dynamic/reflective uses (including imports by file path), plugins, shell calls, generated code, environment-dependent references, embedded languages (regex dialects, rule DSLs) and unknown production clients. Record every deployment instance and its version.

Every edge should have:
`source | target | direction | type | contract | discovery method | evidence | owner | compatibility risk | disposition`.

Classify each consumer as verified compatible, requires adaptation, retained via shim, deliberately retired with owner sign-off, or unknown. Static tools provide a **floor**, not completeness; Grimp is for Python imports, not a production-system dependency map.

Census depth follows the decision. For a STAY with actions, list the consumers each action could affect. For a port, the full census applies.

**Blocking for a port:** unknown high-consequence edges, unowned shared state, an unbounded consumer census, irreversible storage changes, or unverified rollback routes -> **INVESTIGATE**. A port that writes byte-identical rows to a shared store may close an unbounded reader census with a table-diff judge instead of a reader-by-reader census. Risk acceptance is explicit and human-owned; silence is not consent.

## G4 — Independent judge

A test suite is a valid judge **only when** it exercises the public boundary that will survive the change, is deterministic enough to make meaningful comparisons, and detects seeded failures.

**When a judge is required.** Any change that alters an observable contract: language, ordering, timing, concurrency, durability, failure behaviour, or output. This includes RECONFIGURE (e.g. synchronous to asynchronous), REDESIGN and query changes, not only ports. A change that alters none of these (e.g. a base image swap with identical versions) needs an environment-contract judge (see [VALIDATION.md](VALIDATION.md)).

**Existing checks are tested even for STAY.** If a binding contract relies on an existing regression, drift or contract check, run seeded-mutant sensitivity against it and report `detected / seeded`, plus every public output it does not cover. A check that misses seeded breaks is a finding and produces a HARDEN-JUDGE action.

Capture current behavior and approved contracts in a harness: golden fixtures, property/metamorphic tests, differential tests (including action-log differentials: same ordered side effects), schema checks, behavior under failure, idempotency/ordering, security/authorization and audit invariants, loss accounting, data migration, concurrent and restart behavior.

- Test the judge against the incumbent *and deliberately broken implementations*. If it passes broken behavior, tighten it.
- Account for intentional behavior changes with separate contract versioning and sign-off.
- Define equivalence: exact bytes when required; otherwise tolerances, canonicalization and explicit permitted differences.
- For a port, avoid only testing imported internals that will disappear; in-process tests of the incumbent are not a cross-language judge. Avoid mutating production resources while recording fixtures.
- Pin inputs, versions, test configuration, and evidence artifacts. Do not let implementing agents change the oracle inside their own fix loops.

Without a sensitive, independent judge -> **BLOCK any migration** and any action that changes an observable contract.

## G5 — Smallest valuable pilot

Choose one slice that is both **representative of the pain** and **bounded by a stable contract**. Don't pick a toy slice that hides cross-boundary overhead. Decide in advance: pilot duration/budget cap, candidate (language, configuration, design or package), quality threshold, measurable win needed, tests and rollback rehearsal. A pilot may be an infrastructure or data-path experiment (e.g. same code, run next to the data).

**Proportionality by rollback class and cadence:**

| Change | Required pilot evidence |
|---|---|
| R0-config (configuration only, instant revert) | before/after metric over a predeclared window, abort signal, revert step |
| R0 (stateless code or image swap) | judge pass, predeclared production thresholds, revert command |
| R1–R2 | full pilot as below, plus rollback rehearsal |
| Offline batch run monthly or less, nobody waiting | G1 decomposition and ceiling, G3 consumer list, judge on outputs; G5 canary and G7 rollout are N/A by rule |

For ports and R1–R2 changes, evaluate side-by-side using the same fixtures and deployment ceilings. Include cross-language call overhead, serialization, cold starts, memory, build/publish complexity, operational debugging, CI time, security surface, and behavior with queue backpressure, failures, retries and concurrency. Instrument the cost of writing and reviewing the new language. Keep the incumbent callable and validate both outputs. Record negative results.

## G6 — Decision and authorization

Apply hard gates first (G0–G5) **for any language-changing approval**. A *possible* win is insufficient. For a STAY with actions, mark port gates NOT PURSUED or BLOCKED rather than implying full certification. State: **(1) language decision and migration readiness; (2) engineering actions, each with readiness, threshold and rollback class; (3) fit note; (4) evidence gaps and revisit triggers.** Use [templates/DECISION-RECORD.md](templates/DECISION-RECORD.md).

| Language decision | Required logic |
|---|---|
| STAY | Requirements met or met by in-language actions; no evidence of material gain from a port, or cost/risk dominates; document revisit trigger. Without the G0 sweep: `STAY — unmeasured` |
| PARTIAL PORT | Representative pilot proves material net benefit above the G1 ceiling threshold and all boundaries are closed |
| FULL MIGRATION | Partial and in-language alternatives ruled out; entire migration verified as viable and total value supports it |
| INVESTIGATE | Missing baseline, unknown critical dependency, invalid judge, unmeasured pilot, disputed owner, unsafe rollback |

A recommendation is not permission to deploy. Sign-off needs: accountable owner, reviewer independent of implementation, deployment owner for production, date, evidence hashes/links, residual risk, expiration/review trigger and conditions. For high-consequence changes consider security/privacy/data owners. Reject "GO because agent says so."

## G7 — Deployment and post-cutover

Use [VALIDATION.md](VALIDATION.md). Scale the plan to the rollback class (G5 table). For R1 and above: progressive rollout, canary, shadow/differential mode where safe, frozen comparison windows, alerting, an on-call owner, rollout abort thresholds and **tested** rollback of binaries and state. For scheduled jobs and fleets the rollout unit is one job or one app at a time, with a per-unit abort rule. Data/schema migrations need expand-and-contract, backward compatibility and forward recovery; "roll back the git commit" is *not* enough. A deploy must not interrupt a running job unless the job is safe to interrupt and is re-run. Retire incumbent only after observation and explicit decommission decision. Track correctness, incidents, cost, regressions, build/release burden and drift. If upstream continues changing during a partial port, define a sync/dual-maintenance policy.

## Risks that forbid casual automation

Authorization, money movement, privacy/PII, destructive actions, credentials, multi-tenant separation, audit correctness and schema writes require negative/adversarial tests and person-owned sign-off. A performance win cannot weaken a system guarantee. Data that feeds the organisation's own measurement or guard loops is high-consequence: losing it silently biases other decisions.

## Artifacts and stop conditions

- Produce an assessment even when the decision is STAY; concisely document what was checked.
- Evidence is append-only for evaluations; corrections cite previous versions rather than silently replacing a benchmark.
- No implementation before a human-approved pilot; no cutover before an independent judge and rollback.
- Agents should finish with the three-part headline, reasons, uncertainties, blast radius, lowest-cost next step and exact authorization requested.
