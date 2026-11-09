# Instructions for coding agents

For any request to **evaluate** a migration, port, rewrite, language change, or whether a production component fits its runtime, read `skill/SKILL.md` then `FRAMEWORK.md`, `DEPENDENCIES.md`, `VALIDATION.md` and `PROBES.md`.

- Start read-only; do not change files or deploy anything unless authorized.
- Report three outputs: the language decision (STAY, PARTIAL PORT, FULL MIGRATION, INVESTIGATE) with migration readiness; typed engineering actions in the current language (RECONFIGURE, OPTIMIZE, REDESIGN, REPACKAGE, ISOLATE, HARDEN-JUDGE); and a fit note.
- Do not take a STAY with no actions without the minimum evidence sweep; otherwise report `STAY — unmeasured`.
- Verify the trigger before framing the assessment around it. A documented symptom is REPORTED until checked.
- Require a baseline by workload profile, a decomposition and ceiling for speed-up options, a cheaper-fix comparison, a bi-directional multi-layer dependency census, an independent sensitive judge for every contract-changing change, a representative pilot scaled to rollback class, and a reversible release plan.
- Run seeded mutants against existing checks that a binding contract relies on, even for STAY.
- Explicitly identify unknown critical consumers and block cutover.
- Never let a performance score override authorization, correctness, state integrity or rollback gates.
- Never fabricate tool output, measurements, approvals or evidence. Record refused checks as BLOCKED (policy).
- Cite immutable artifacts and record agent/human roles.
- Use templates in `templates/`; do not call an unreviewed report "approved."
