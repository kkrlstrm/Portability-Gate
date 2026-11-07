# Independent Judge, Pilot and Reversible Rollout

## Build the judge before translating

A **judge** is a runnable, independent method of deciding whether the incumbent and candidate honor the same externally observable contracts. It must not rely exclusively on imports from modules that disappear during migration.

- Create a stable interface for invocation in each language (CLI, protocol, network interface, or SDK adapter).
- Record neutral fixtures: input, expected output/invariant, environment, provenance and approved tolerances.
- Include normal, empty, malformed, large and boundary inputs; concurrency, cancellation, retries, timeouts, process restart, partial failure and data recovery.
- Verify authorization, default deny, actor attribution, tenant isolation, audit contents, credential handling, and side effects when applicable.
- Where exact output is impossible, explicitly define semantic equivalence (ordering, numeric tolerance, timestamps, IDs, nondeterminism).
- Confirm that the harness detects deliberate breakage (altered status, dropped events, changed types, missing auth check, wrong order, truncated output). A judge that cannot fail is invalid.
- Do not let porting or fixing agents change the judge, fixtures, acceptance thresholds, or security invariants without independent review.

## Pilot measurements

Pin source and candidate SHAs, workload datasets (with lawful sanitized fixtures), platforms, versions, dependencies, runtime flags, hardware and traffic conditions. Run warm and cold cases, several repetitions and report variance. Prefer side-by-side A/B or equivalent reproducible load over single anecdotal timings.

**Minimum evidence:** correctness parity; throughput and p50/p95/p99 latency as relevant; CPU peak and steady RSS; cold start; packaging/deploy/CI burden; operational costs; reliability/error modes; development and maintenance effort; integration and serialization overhead; difference under degraded dependencies.

A language rewrite that produces a local 5x speedup but takes 3x more time at the external service boundary is not a 5x system win. Record system-level outcomes.

## Rollout sequence

1. **Approve pilot:** source/target scope, budget cap, contracts, owners and success/abort conditions.
2. **Run in isolation:** no production side effects and no live secrets by default.
3. **Shadow or replay:** compare outputs safely. Never dual-send emails, payments, destructive writes, or externally visible actions merely to test parity.
4. **Canary:** limited live slice with explicit error budgets, guardrails, objective abort thresholds and independent observability.
5. **Expand gradually:** verify latency, errors, state integrity, security decisions, and operational impact at each stage.
6. **Rollback drill:** revert traffic and binaries; prove schema/state compatibility, queue replay, idempotency and credential/flag restoration.
7. **Retire legacy:** after an agreed observation window, explicit owner sign-off, consumer migration and documented state-retention requirements.

## Rollback feasibility classes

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
