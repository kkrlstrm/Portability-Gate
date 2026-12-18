# Framework feedback from first real repository trial

This is a **method evaluation**, not a benchmark or validation of correctness.

## F1 — Dual verdict semantics (priority: high)

A report should distinguish **best present decision** from **readiness to implement an alternate-language solution**. Example: `STAY` may be justified by lack of pain; `FULL MIGRATION` requires a complete baseline and judge. Current G1 language "if baseline cannot be reproduced, INVESTIGATE" risks forcing an expensive investigation even when "do nothing" is the defensible choice.

**Proposal:** add fields `current_action` (STAY/OPTIMIZE/ISOLATE/...) and `migration_readiness` (BLOCKED/ASSESSABLE/PILOT_APPROVED/ROLLOUT_APPROVED). Allow a `STAY` recommendation with evidence gaps explicitly labelled, while never deeming it proof that system performance is good.

## F2 — Evidence grades (priority: high)

Add an evidence taxonomy:
- **OBSERVED SOURCE:** exact pinned code/config/test contents inspected.
- **REPORTED RESULT:** repo's published benchmark/test/evidence document, not independently rerun.
- **REPRODUCED:** test/benchmark actually rerun with commands, artifacts, platform.
- **PRODUCTION OBSERVED:** pinned logs/traces/deployment measurements within authorized scope.
- **INFERRED:** justified inference without direct trace.
- **UNKNOWN:** no reliable evidence.

No inference or reported result silently becomes a reproduced measurement.

## F3 — Strong no-migration gate (priority: medium)

Add an early exit: if there is no demonstrated problem and no externally imposed constraint, a read-only assessment may stop at STAY with named observability gaps and revisit conditions. Full dependency census/independent judge/pilot are **required to migrate**, not required to refrain from migrating.

## F4 — Cross-repo/runtime discovery completeness (priority: high)

All three examples reveal opaque consumers without deployment access. A static sample must be labelled **not exhaustive**. Future tooling should prompt for runtime inventories (CLI installations, hooks, job schedulers, service access logs, schema registries) and record unavailable visibility, rather than claim completeness.

## F5 — Explicit conflicting failure policies (priority: high)

The private coordinator (case C) deliberately blocks shared writes on insufficient confidence; `callusguard` runner falls open on unexpected errors. A blanket "always fail closed" migration instruction would break one system's contract. Judge must protect **specified policy by operation and fault class**, including intentional exceptions, rather than generic language/architecture dogma.

## F6 — Differential judge realism (priority: medium)

Preexisting unit tests are helpful but not a cross-language judge. Build test selection should include external surface, schema, exit codes, failure injection and deliberate mutations; mark "planned" until actually run.

## F7 — Tooling priorities (priority: medium)

First automate source inventory and an evidence ledger (pinned SHA, file paths, imports, public interfaces), not migration itself. Then integrate optional Grimp, language-specific build graphs, workload runners and report compilation. Runtime data needs authorized connectors/logs and human input; automation must not claim it discovered all consumers.

## F8 — Validation evidence

These evaluations **read GitHub source and existing reports** and **wrote this assessment only to Portability Gate**. They did not run a Python suite, a cross-language test, a performance experiment or a production rollout. Therefore they test the decision method's ability to distinguish stronger/weaker hypotheses, not its ability to predict migration performance or reliably prove complete dependency inventories.
