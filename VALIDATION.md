# Independent Judge, Pilot and Reversible Rollout

## Build the judge before changing a contract

A **judge** is a runnable, independent method of deciding whether the incumbent and candidate honor the same externally observable contracts. For a port it must not rely exclusively on imports from modules that disappear during migration.

A judge is required for **any change to an observable contract**: language, ordering, timing, concurrency, durability, failure behaviour or output. That includes in-language actions such as making a synchronous step asynchronous, replacing row-by-row writes with a spool and batch shipper, or narrowing a query that a scheduler acts on. The candidate is then the changed incumbent.

**Test existing checks too.** When a binding contract (e.g. "the linter and the published report use the same features") relies on an existing regression or drift check, seed mutants into the implementation and count how many the check detects, even when no change is proposed. Report `detected / seeded` and list every public output the check does not compare. A miss is a finding.

- Create a stable interface for invocation in each language (CLI, protocol, network interface, or SDK adapter).
- Record neutral fixtures: input, expected output/invariant, environment, provenance and approved tolerances.
- Include normal, empty, malformed, large and boundary inputs; concurrency, cancellation, retries, timeouts, process restart, partial failure and data recovery.
- Verify authorization, default deny, actor attribution, tenant isolation, audit contents, credential handling, and side effects when applicable.
- Where exact output is impossible, explicitly define semantic equivalence (ordering, numeric tolerance, timestamps, IDs, nondeterminism).
- Confirm that the harness detects deliberate breakage (altered status, dropped events, changed types, missing auth check, wrong order, truncated output). A judge that cannot fail is invalid.
- Do not let porting or fixing agents change the judge, fixtures, acceptance thresholds, or security invariants without independent review.

### Judge patterns by workload

- **Action-log differential** (schedulers, reconcilers, controllers): run incumbent and candidate against the same seeded store and a fake runtime that records every side-effecting call. Equivalence is the same ordered list of calls and the same store writes, ignoring timestamps. Seed broken variants that drop each class of item the loop must act on.
- **Loss accounting** (loggers, collectors, queues, ETL, webhooks): every accepted unit is persisted, retried, or counted in a counter an operator sees. A drop path that only writes a log line fails the judge. Reconcile output against an independent record by ID and report missing rate and lag percentiles.
- **Feature-vector equality** (extractors, classifiers, linters): on a frozen sample, every public output field matches exactly. Seed one mutant per field.
- **Process contract** (hooks, CLIs): exact stdin → stdout, stderr, exit code, and side files, per host, with seeded wrong-exit, wrong-text, wrong-order and malformed-input variants. For a stack of hooks, include ordering contracts between members.
- **Environment contract** (packaging, base images, runtimes): assert on the built artifact, not code: runtime and tool versions, the user the job runs as, the authentication method, absence of unexpected credentials, and that every module the entrypoint imports is present. Seed broken artifacts (wrong version, wrong user, missing module, credential present).
- **Table diff** (batch writers to a shared store): for a port or redesign that must write identical rows, diff the output tables of incumbent and candidate on the same input window. This can close an unbounded reader census for unchanged rows.

## Pilot measurements

Pin source and candidate SHAs, workload datasets (with lawful sanitized fixtures), platforms, versions, dependencies, runtime flags, hardware and traffic conditions. Run warm and cold cases, several repetitions and report variance. Prefer side-by-side A/B or equivalent reproducible load over single anecdotal timings.

**Minimum evidence:** correctness parity; throughput and p50/p95/p99 latency as relevant; CPU peak and steady RSS; cold start; packaging/deploy/CI burden; operational costs; reliability/error modes; development and maintenance effort; integration and serialization overhead; difference under degraded dependencies.

A language rewrite that produces a local 5x speedup but takes 3x more time at the external service boundary is not a 5x system win. Record system-level outcomes. Compute the ceiling before the pilot (FRAMEWORK.md G1): a slice that is 10% of wall time cannot yield more than 10%, and a hook that runs in parallel with a slower sibling yields nothing on the critical path.

Scale the pilot to the rollback class and cadence (FRAMEWORK.md G5). A configuration-only change needs a before/after metric, an abort signal and a revert step, not a canary programme.

## Rollout sequence

1. **Approve pilot:** source/target scope, budget cap, contracts, owners and success/abort conditions.
2. **Run in isolation:** no production side effects and no live secrets by default.
3. **Shadow or replay:** compare outputs safely. Never dual-send emails, payments, destructive writes, or externally visible actions merely to test parity.
4. **Canary:** limited live slice with explicit error budgets, guardrails, objective abort thresholds and independent observability.
5. **Expand gradually:** verify latency, errors, state integrity, security decisions, and operational impact at each stage.
6. **Rollback drill:** revert traffic and binaries; prove schema/state compatibility, queue replay, idempotency and credential/flag restoration.
7. **Retire legacy:** after an agreed observation window, explicit owner sign-off, consumer migration and documented state-retention requirements.

For scheduled jobs and fleets, the rollout unit is one job or one app at a time, with a per-unit abort rule. A deploy must not interrupt a running job unless the job is safe to interrupt and is re-run.

## Rollback feasibility classes

- **R0-config**: configuration-only change (a flag, a hook setting, a schedule); revert is restoring the previous value; no state written in a new format.
- **R0**: stateless implementation swap; existing boundary and data untouched; rapid rollback tested.
- **R1**: backward-compatible data/dual-read/dual-write with replay and reconciliation; rollback tested.
- **R2**: stateful or externally visible migration requiring a forward-fix/compensating action; risk and recovery plan must be approved.
- **R3**: irreversible/missing recovery plan; **no production migration approval** until mitigated.

A database schema change can make old binaries unable to read new state. Reverting application code alone is insufficient. Prefer expand/contract, versioned payloads and preserved data until recovery is proven.

## When parity is not the goal

An intentional redesign requires **two sets** of tests: legacy compatible behaviors and explicitly approved changed behaviors. A better architecture does not authorize undocumented external breakage. Record any incompatibilities and a consumer transition plan.

## Stop or revisit triggers

Stop on critical behavioral divergence, unauthorized action, unowned state, new critical consumer, benchmark below predeclared improvement threshold, missing recovery route, poor reproducibility, or unacceptable ongoing maintenance. Re-run relevant gates when scope, revision, consumers, infrastructure, or runtime changes.

See [templates/PARITY-AND-ROLLOUT.md](templates/PARITY-AND-ROLLOUT.md) for the executable plan form.
