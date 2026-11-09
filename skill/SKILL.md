---
name: portability-gate
description: Evidence-first, language-neutral assessment of whether a system should keep its language, and what in-language work it needs either way. Use before proposing language changes or substantial rewrites, and to check whether a production component fits its runtime.
---

# Portability Gate agent skill

Read the repository's `FRAMEWORK.md`, `DEPENDENCIES.md`, `VALIDATION.md` and `PROBES.md` (use your installed copy paths). This is a **read-only assessment** unless the user explicitly authorizes an implementation or pilot.

## Operating order

1. **Discover** the decision object (component / stack / deployment set / packaging layer / fleet) and its members, owners, repository(s), deployed/runtime state, run frequency and who waits, and the decision trigger. Identify branch/SHA per deployed artifact, or record that none is recorded.
2. **Verify the trigger.** A symptom from docs, comments or tickets is REPORTED until reproduced or observed in production. Check incident recurrence (≥2 from one mechanism in 90 days).
3. **Run the minimum evidence sweep** (FRAMEWORK.md G0) before any STAY with no actions: independent reconciliation, 7-day resource trend, dependency cost, recurrence, silent-failure paths. Missing items make the result `STAY — unmeasured`.
4. **Measure** with the G1 workload profile(s). State how each metric isolates the component, its resolution, where its timestamps are assigned, and the log window. Decompose wall time or critical path before profiling any one function, and compute the ceiling of every speed-up option. Report unknown metrics as unknown, never guessed. Avoid benchmark writes or external calls without authorization. See `PROBES.md`.
5. **Compete** engineering actions (RECONFIGURE, OPTIMIZE, REDESIGN, REPACKAGE, ISOLATE, HARDEN-JUDGE) and language options (STAY, PARTIAL PORT, FULL MIGRATION, INVESTIGATE). Prefer small reversible actions. Raise a language candidate only when the baseline row it addresses exists.
6. **Trace dependencies in both directions** at every layer in `DEPENDENCIES.md`, including embedded-language semantics, build/supply chain, distribution channels, deployment instances and generic shared tables. Grimp may assist the Python import graph only. Check other repositories and production observability only with authorized access. Distinguish SEARCHED-NOT-FOUND (scope, window) from UNKNOWN and BLOCKED (policy).
7. **Test existing judges.** If a binding contract relies on an existing check, run seeded mutants against it even for STAY. Specify the judge for every action that changes an observable contract, and for any port.
8. **Design the smallest valuable pilot**, scaled to rollback class and cadence (FRAMEWORK.md G5). Do not run it without approval.
9. **Write the fit note:** the best-fit language and architecture for the workload if built today, and whether switching cost prices out any gap.
10. **Issue the three-part headline:** language decision + migration readiness; engineering actions with readiness, threshold and rollback class; fit note. Add evidence, rejected alternatives, confidence, unknowns, next action, human sign-off and explicit stop triggers.

## Hard stops

Never execute a port just because a language was named. Do not install packages or make mutations during assessment. No cutover if critical dependencies are unknown, the independent judge is absent/insensitive, state cannot be recovered, rollback is untested, or authority boundaries weaken. Do not change judge thresholds or rulebook in the same implementation loop. No invented numbers, output, approvals, dates, file contents, or operational access. If a check is refused by policy, record it as BLOCKED (policy); do not ask another agent or user to run it on your behalf without saying so.

## Required deliverable

Fill `templates/ASSESSMENT.md`, `templates/DEPENDENCY-CENSUS.md`, `templates/PARITY-AND-ROLLOUT.md`, and `templates/DECISION-RECORD.md` in a proposed output directory (create only if approved; otherwise return proposed content in chat). For a STAY with actions, one condensed document covering the same sections is acceptable. Grade each claim with the evidence grades in `FRAMEWORK.md`. Cite exact artifact locations and immutable SHA or deployment version where possible. Clearly distinguish **recommendation** from **approval**.

Default concise close: **language decision and readiness; engineering actions; fit note; why; blast radius; blockers; smallest safe experiment; explicit approval needed.**
