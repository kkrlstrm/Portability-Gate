---
name: portability-gate
description: Evidence-first, language-neutral assessment of whether to keep, optimize, isolate, partially port, or fully migrate a codebase. Use before proposing language changes or substantial rewrites.
---

# Portability Gate agent skill

Read the repository's `FRAMEWORK.md`, `DEPENDENCIES.md`, and `VALIDATION.md` (use your installed copy paths). This is a **read-only assessment** unless the user explicitly authorizes an implementation or pilot.

## Operating order

1. **Discover** scope, owner, repository(s), deployed/runtime state and decision trigger. Identify branch/SHA and confidence of data. If no measurable constraint, consider STAY immediately; still record credible risks.
2. **Measure** with verifiable workload-level evidence; report unknown metrics as unknown, never guessed. Avoid benchmark writes or external calls without authorization.
3. **Compete** STAY, OPTIMIZE, ISOLATE, PARTIAL PORT, FULL MIGRATION and INVESTIGATE. Prefer small reversible solutions; fairly weigh Python, TypeScript/Node, Go, Rust, or other relevant options only when justified.
4. **Trace dependencies in both directions:** direct/transitive code imports, runtime callers, services, API/CLI/webhooks/queues, serialized formats/shared state, jobs, packaging, deployment, secrets, multi-tenancy, incident operations, owners. Grimp may assist Python import graph only. Check other repositories and production observability only with available authorized access. Treat absence of evidence as unknown.
5. **Specify independent judge** exercising stable public boundaries and deliberately broken cases. Record fixture provenance, semantics, negative tests and what cannot be verified.
6. **Design smallest valuable pilot:** same representative workloads, defined improvement threshold, total cost, risk, rollback, deployment and upstream-sync plan. Do not run it without approval.
7. **Issue verdict:** `STAY | OPTIMIZE | ISOLATE | PARTIAL PORT | FULL MIGRATION | INVESTIGATE`, with evidence, rejected alternatives, confidence, unknowns, next action, human sign-off and explicit stop triggers.

## Hard stops

Never execute a port just because a language was named. Do not install packages or make mutations during assessment. No cutover if critical dependencies are unknown, independent parity judge is absent/insensitive, state cannot be recovered, rollback is untested, or authority boundaries weaken. Do not change judge thresholds or rulebook in the same implementation loop. No invented numbers, output, approvals, dates, file contents, or operational access.

## Required deliverable

Fill `templates/ASSESSMENT.md`, `templates/DEPENDENCY-CENSUS.md`, `templates/PARITY-AND-ROLLOUT.md`, and `templates/DECISION-RECORD.md` in a proposed output directory (create only if approved; otherwise return proposed content in chat). Mark each claim OBSERVED / INFERRED / UNKNOWN. Cite exact artifact locations and immutable SHA or deployment version where possible. Clearly distinguish **recommendation** from **approval**.

Default concise close: **verdict; why; likely net gain; blast radius; blockers; smallest safe experiment; explicit approval needed.**
