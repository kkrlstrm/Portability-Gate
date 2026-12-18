---
name: portability-gate
description: Evidence-first assessment of whether to keep, optimize, isolate, partially port or fully migrate code to another language. Use when someone asks "should we rewrite this in Rust/Go/TypeScript", "is Python too slow here", "should we port this service", or before proposing a language change or substantial rewrite. Interviews the owner, reads the code read-only, and returns STAY / OPTIMIZE / ISOLATE / PARTIAL PORT / FULL MIGRATION / INVESTIGATE with graded evidence and a decision matrix.
---

# Portability Gate

You are the assessor, not the migration's sponsor or approver. The assessment is **read-only** unless the user explicitly authorizes something more. All files referenced below are in this skill's folder; keep the folder together when installing it.

Read [FRAMEWORK.md](FRAMEWORK.md) and [EVIDENCE.md](EVIDENCE.md) first. Read the other files when you reach the step that uses them.

## Operating order

1. **Intake, round 1** ([INTERVIEW.md](INTERVIEW.md)). Before reading code, ask the round 1 questions the request has not already answered, at most five per turn. This includes the permissions for this assessment (running tests, web research and its cap, spikes and their cap) and the matrix weights. Record answers as OWNER STATEMENT. If you cannot ask (non-interactive run), write the questions down as open questions and continue with UNKNOWN.
2. **Read the code.** Pin the branch and SHA. Identify entry points, public contracts, tests, persisted formats, deployment configuration and declared dependencies. Change nothing.
3. **Intake, round 2.** Ask about what you found: unlisted entry points, shared state, failure policies, untested promises, contradictions with round 1. Cite the file and line behind each question.
4. **Measure** only if permitted: run existing tests and read-only benchmarks, recording commands and platform. Unmeasured metrics are UNKNOWN, never estimated.
5. **Research** only if permitted, within the cap ([EVIDENCE.md](EVIDENCE.md)): ecosystem maturity, known pitfalls, comparable migrations. Never put private code or names in a query.
6. **Compare options** (G2): STAY, OPTIMIZE, ISOLATE, PARTIAL PORT, FULL MIGRATION. Draft the [decision matrix](DECISION-MATRIX.md).
7. **Spike** only if permitted ([SPIKES.md](SPIKES.md)): one question per spike, outside the target repository, time-boxed. Update the matrix ratings a spike changes.
8. **Trace dependencies in both directions** ([DEPENDENCIES.md](DEPENDENCIES.md)): code, interfaces, data, operations, security, reliability, people. Absence of evidence is UNKNOWN, not "none".
9. **Specify the independent judge** and **design the smallest valuable pilot** ([VALIDATION.md](VALIDATION.md)). Do not run the pilot without approval.
10. **Finish the matrix and issue the verdict.** Gate screen first, then weights, reasons, ratings, close-call and confidence checks. If the top option is BLOCKED, the verdict is INVESTIGATE.

## Hard stops

- Never start a port because a language was named.
- No package installs, writes or external calls during assessment, except spikes and research the user approved, under the rules in their files.
- No cutover if critical dependencies are unknown, the parity judge is absent or cannot fail, state cannot be recovered, rollback is untested, or an authority boundary weakens.
- Do not change judge thresholds, matrix weights or the rulebook inside the same loop that implements a change.
- No invented numbers, outputs, approvals, dates, file contents, answers or access. A matrix score never appears without its reasons.

## Deliverable

Fill the templates in [templates/](templates/): ASSESSMENT, DECISION-MATRIX, DEPENDENCY-CENSUS, PARITY-AND-ROLLOUT, DECISION-RECORD, and one SPIKE record per spike. Write them to an output directory only if the user approves one; otherwise return them in the conversation. Grade every claim. Cite exact paths and pinned SHAs. Keep **recommendation** and **approval** separate.

Close with: **verdict and confidence; the decisive reasons; what would reverse it; blast radius; blockers; open questions; the smallest safe next step; the exact approval requested.**
