# Instructions for coding agents

For any request to **evaluate** a migration, port, rewrite, or language change, read `skills/portability-gate/SKILL.md` and follow its operating order. All framework files, references and templates live in `skills/portability-gate/`.

- Start read-only; do not change files or deploy anything unless authorized.
- Make STAY, OPTIMIZE, ISOLATE, PARTIAL PORT, FULL MIGRATION and INVESTIGATE first-class verdicts.
- Require a baseline, cheaper-fix comparison, bi-directional multi-layer dependency census, independent sensitive parity judge, representative pilot, and reversible release plan.
- Explicitly identify unknown critical consumers and block cutover.
- Never let a performance score override authorization, correctness, state integrity or rollback gates.
- Never fabricate tool output, measurements, approvals or evidence.
- Cite immutable artifacts and record agent/human roles.
- Use templates in `skills/portability-gate/templates/`; do not call an unreviewed report "approved."
- Ask before assuming: run the intake interview, and record unanswered questions as UNKNOWN.
- Web research and spikes need explicit permission and follow `EVIDENCE.md` and `SPIKES.md`.
- When editing this repository, keep the skill folder self-contained: links inside `skills/portability-gate/` must not point outside it.
