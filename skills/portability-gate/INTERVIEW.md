# Intake interview

Most of what G0 needs is not in the code: why this is being asked now, what the system is expected to become, how long a change has to pay back, which languages the team works in, and who calls the system from outside the repository. Only people know these things. The interview collects them before the assessment relies on guesses.

It runs in two rounds. Round 1 happens before reading code. Round 2 happens after reading it, so its questions are about what was actually found.

## Rules

- **Ask only questions whose answer could change the verdict, a gate status, or the matrix.** If no possible answer would change anything, don't ask.
- **Ask in small batches**, five questions at most per turn, grouped by topic. Offer answer formats where they help ("a number, a range, or 'don't know'").
- **"Don't know" is a full answer.** Record it as UNKNOWN, with the person who could answer it if one is named. Never fill in an answer from assumption.
- **Record answers as OWNER STATEMENT** with the person's name or role and the date. Answers about goals and constraints are authoritative. Answers about system facts are leads to verify (see [EVIDENCE.md](EVIDENCE.md)).
- **Record preferences as preferences.** "We want Rust" is a preference until someone states the requirement behind it. Ask what problem the preference is meant to solve.
- **Stop when the remaining unknowns would not change the verdict**, or when the person asks to stop. Write the unanswered questions into the assessment as open questions.
- **Non-interactive runs** (CI, headless agents): do not answer the questions yourself. Write them into the assessment as open questions, proceed with UNKNOWN, and lower confidence accordingly.

## Round 1: before reading code

Adapt the wording to the situation. Skip anything the request already answered.

### A. Trigger
1. What prompted this question now? What happened, or what is about to happen?
2. What is hurting, in numbers if you have them (latency, memory, cost, incidents, time to ship a change)? Where do those numbers come from?
3. What happens if nothing changes for the next 12 months?

### B. Direction and horizon
4. Where is this system going over the next one to three years: load, users, platforms, features, team size? Is it expected to be retired or replaced anyway?
5. Over what period should a change pay for itself?
6. Is there a wider goal behind the question, such as standardizing on one language across the organization or building experience with a new one? (This is a legitimate reason and belongs in the matrix as *direction fit*, stated openly rather than hidden inside a performance argument.)

### C. Hard constraints
7. Are there requirements that rule options in or out regardless of cost: target platforms, packaging or distribution, compliance, licensing, a vendor end-of-life, a mandated language?
8. Deadline and budget, if any.

### D. People
9. Who owns this system, who maintains it day to day, and who is on call?
10. Which languages do those people, and the coding agents they use, work in well? Who would maintain a second language?

### E. Consumers and shared state
11. What calls this system from outside this repository: other repos, services, scheduled jobs, hooks, scripts on people's machines, customers, partners?
12. What data does it share with other systems: databases, files, queues, caches, published formats?
13. Is there anything this system promises that is not written down (exit codes, error shapes, ordering, timing)?

### F. Existing evidence
14. Are there dashboards, profiles, benchmarks, incident reports or past attempts to fix this? Where are they?

### G. Permissions for this assessment
15. May I run the existing test suite and read-only benchmarks locally?
16. May I search the web for ecosystem maturity and comparable migrations? If yes, how many searches and page reads at most?
17. May I build throwaway spikes outside this repository ([SPIKES.md](SPIKES.md))? If yes, how many, how much time each, and may they install packages into a scratch environment?

### H. Matrix weights
18. Rate how much each criterion matters to you from 0 (irrelevant) to 3 (decisive). The list and definitions are in [DECISION-MATRIX.md](DECISION-MATRIX.md). These are fixed before any option is rated, and the assessor does not change them afterwards.

## Round 2: after reading code

Generate these from findings. Each question cites the file, line or artifact that prompted it. Typical shapes:

- **Unlisted consumer:** "`path/to/entry.py:12` registers a CLI command `foo`. Who runs it, and from where?"
- **Shared state:** "The service writes `data/state.db`. Does anything else read or write that file?"
- **Failure policy:** "`runner.py:88` fails open on unexpected errors, but `gate.py:40` fails closed. Are both deliberate?" A migration must preserve the intended policy per operation, not apply one blanket rule.
- **Untested promise:** "Tests cover the JSON output of `export` but not its exit codes. Do callers depend on the exit codes?"
- **Deployment:** "I found deployment configuration for one environment. Is that the only place this runs?"
- **Contradiction:** "You said nothing outside this repo calls the API, but `docs/integrations.md` describes a partner webhook. Which is current?"
- **Evidence gap:** "The README reports a load test. Was that run on the current version, and is the workload realistic?"

## Recording

Use the *Intake* section of [templates/ASSESSMENT.md](templates/ASSESSMENT.md): question, answer, who answered, date, grade, and whether the answer was verified against the code. Unanswered questions stay listed as open.
