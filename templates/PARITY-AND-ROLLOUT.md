# Portability Gate — Judge, Pilot and Rollout Plan

## Independent judge (before any contract-changing change)

- Change type (port / RECONFIGURE / OPTIMIZE / REDESIGN / REPACKAGE / ISOLATE) and judge pattern (VALIDATION.md):
- Existing checks relied on by a binding contract: seeded mutants detected / seeded; outputs not covered:
- Contract boundary and invocation adapter:
- Judge owner independent of implementer:
- Source version and expected outputs with fixture provenance:
- Test runner and exact reproducible commands:
- Allowed divergences (e.g. ordering, timestamps, numeric tolerance):
- Public API / CLI / event / persistence compatibility criteria:

| Test ID | Property or invariant | Fixture/seed | Incumbent pass evidence | Broken variant and detection evidence | Target pass evidence |
|---|---|---|---|---|---|
| P-001 | | | | | |

Required edge scenarios: malformed input, transient failure, retries, cancellation, concurrency, restart/recovery, schema/version skew, invalid authorization, identity/tenant isolation, duplicate/replayed events, side effects and observability/audit where applicable.

- Judge tamper protection (test changes reviewed separately):
- Remaining gaps and why they are acceptable / blocking:
- Approved intentional contract changes and consumer version plan:

## Smallest valuable pilot

- Component and rationale (representative, not toy):
- Candidates including incumbent and optimized incumbent:
- Predeclared success threshold and hard stop criteria:
- Pilot effort/time ceiling; human approver:
- Deployment topology and boundary overhead:
- Hardware/OS/region/runtime/dependencies pinned:
- Dataset/workload mix, concurrency, repeats, sample size and cold/warm definition:
- Safe shadow/replay approach avoiding real-world duplicate side effects:
- Cost of implementation, test authoring, packaging, maintenance:

| Metric | Incumbent | Optimized incumbent | Candidate | Source/run | Variance/notes |
|---|---|---|---|---|---|
| Parity/negative cases | | | | | |
| Throughput | | | | | |
| p50 / p95 / p99 | | | | | |
| CPU / RSS / startup | | | | | |
| Error/recovery | | | | | |
| Build / deploy | | | | | |
| Financial and operational cost | | | | | |

## Rollout / recovery

- Release owner, on-call and approvers:
- Rollback class (R0-config configuration only / R0 stateless / R1 compatible state / R2 compensating recovery / R3 no safe rollback); sections below scale to it (FRAMEWORK.md G5):
- For scheduled jobs: can a deploy interrupt a running job, and is an interrupted job re-run?
- Feature flags/traffic routing/version pinning:
- Canary cohort/percentage and duration (based on system requirements):
- Shadow/differential comparison and side-effect suppression:
- Error budgets, security checks and precise abort thresholds:
- Schema expand/contract, replay, snapshots, compatibility with old binaries:
- Restore procedure and dry-run evidence:
- Roll forward if state rollback not possible:
- Cutover freeze and change-window:
- Post-cutover observation window:
- Legacy retirement rules and upstream synchronization:
- Final owner acceptance:
