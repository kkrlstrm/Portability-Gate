# Changelog

## v0.2 — 2026-12-18

Changes prompted by early reader feedback and by gaps the 2026-11-07 field test found.

- **Intake interview** ([INTERVIEW.md](skills/portability-gate/INTERVIEW.md)). Two rounds: before reading code (trigger, direction and payback horizon, constraints, people and languages, consumers, permissions, matrix weights) and after (questions about what the code shows). Addresses field-test finding F4: consumers outside the repository cannot be found from code alone.
- **Decision matrix** ([DECISION-MATRIX.md](skills/portability-gate/DECISION-MATRIX.md)). Gate screen first (ELIGIBLE / BLOCKED / OUT), owner-set weights fixed before rating, graded reasons for and against every option, ratings relative to STAY, close-call and confidence checks. A blocked option that scores best yields INVESTIGATE, not a port.
- **Spikes** ([SPIKES.md](skills/portability-gate/SPIKES.md)). Opt-in, time-boxed throwaway builds outside the target repository, each answering one feasibility question. Graded SPIKE RESULT; never pilot evidence; never promoted into the port.
- **Evidence grades** ([EVIDENCE.md](skills/portability-gate/EVIDENCE.md)). Adds OWNER STATEMENT, SPIKE RESULT and EXTERNAL REPORT, with what each grade can and cannot support, plus rules for opt-in web research (primary sources first, cite and date, no private data in queries, survivorship bias).
- **Packaging.** The skill folder is now self-contained (`skills/portability-gate/` holds the framework, references and templates) and the repository is a Claude Code plugin marketplace. `FRAMEWORK.md`, `DEPENDENCIES.md`, `VALIDATION.md`, `templates/` and `examples/` moved from the repository root into the skill folder.
- **Retrospective cases** ([assessments/retrospective](assessments/retrospective/README.md)). Discord Read States (Go → Rust) reaches PARTIAL PORT after its pilot; Dropbox Nucleus (Python → Rust) supports a rewrite and flags the language choice as a close call.
- **Field test.** One assessed repository is private; its published summary now omits links, identifiers and measurements.
- **Prior art.** Replaced a generic research-portal link with the specific paper and removed leads that had no verified source.

## v0.1

Initial documentation-only framework: gates G0–G7, six verdicts, dependency census, independent judge, templates, and a read-only field test on three repositories.
