# Portability Gate

**Before you rewrite, know why.**

A system can need a redesign and still be written in the right language. Portability Gate helps you decide whether to rewrite, how much to replace, and whether switching languages is worth the cost.

It runs as a **skill for Claude Code, Codex, and other coding agents**. Your agent interviews you, reviews the code read-only, and compares a rewrite with smaller fixes. You get a recommendation, the evidence behind it, and **what would change the verdict**. You can also use the [framework](skills/portability-gate/FRAMEWORK.md) by hand for any language pair.

For example, in our [retrospective on Dropbox’s sync engine](assessments/retrospective/dropbox-nucleus.md), the old data model treated a file move as a delete followed by an add. A failure between the two could lose a file on another device. **That’s a strong case for a new data model. Is it a case for leaving Python?** The published evidence left that question open.

[Try it](#quick-start) · [See a field assessment](assessments/2026-11-07/callusguard.md) · [Explore a decision matrix](assessments/retrospective/discord-read-states.md#decision-matrix)

## What you get back

Here’s the short version of a [read-only review of callusguard](assessments/2026-11-07/callusguard.md), a Python hook that runs before a coding agent calls a tool.

> **Verdict — STAY in Python.** The hook uses only the standard library. The available measurements don’t show whether Python startup adds a delay users can feel.
>
> **What a port could break.** Claude Code and Codex expect different output and exit behavior. A faster binary could match every rule and still send the wrong signal to the host.
>
> **What would change the verdict.** If startup causes a measurable delay, test a compiled hook in isolation. Keep the rest of the CLI in Python.
>
> **Smallest next step.** Measure startup and rule evaluation separately on representative calls.

The full review separates **what to do now** from **whether a migration is ready to ship**. You can decide to stay today with open questions. Recommending a port takes more evidence, including a representative pilot and an independent test that catches deliberately broken behavior.

## Quick start

### Install

**Claude Code (plugin):**

```text
/plugin install portability-gate --marketplace kkrlstrm/Portability-Gate
```

On older Claude Code versions, add the marketplace first:

```text
/plugin marketplace add kkrlstrm/Portability-Gate
/plugin install portability-gate@portability-gate
```

**Manual install:** copy the whole [`skills/portability-gate/`](skills/portability-gate/) folder, not just `SKILL.md`, into your agent's skills directory:

- Claude Code: `~/.claude/skills/portability-gate/` (all projects) or `<repo>/.claude/skills/portability-gate/` (one project)
- Codex: `<repo>/.agents/skills/portability-gate/`
- Other agents: give the agent the folder and point it at `SKILL.md`. The skill reads its framework and templates from the same folder.

### Use

> Run Portability Gate on our API service. We’re considering a move from Python to Go because p99 latency has gone up. Interview me first, then review the repo read-only. Compare the port with the smallest fix in Python. Tell me what you recommend and what evidence would change your mind.

Substitute your component and the problem you’re trying to solve. You can leave the target language open. The assessment stays in the conversation unless you approve writing files. Tests, benchmarks, web research, and throwaway prototypes each need permission.

## How the review works

1. **Interviews you** about why this is being asked now, where the system is going, hard constraints, the languages your team works in, who calls the system from outside the repository, and what it is allowed to do during the assessment ([INTERVIEW.md](skills/portability-gate/INTERVIEW.md)).
2. **Reads the code** without changing it, then asks follow-up questions about what it found.
3. **Measures, researches and spikes** only with your permission: running existing tests, searching the web for ecosystem maturity and comparable migrations ([EVIDENCE.md](skills/portability-gate/EVIDENCE.md)), and building throwaway spikes outside your repository ([SPIKES.md](skills/portability-gate/SPIKES.md)).
4. **Maps dependencies** in both directions and specifies an independent parity judge and a pilot.
5. **Builds a decision matrix** ([DECISION-MATRIX.md](skills/portability-gate/DECISION-MATRIX.md)): hard gates first, then your weights, every reason for and against each option with its evidence grade, and a check for close calls.
6. **Returns a verdict** with confidence, the decisive reasons, what would reverse it, and the exact approval it needs for any next step.

## Six possible outcomes

| Verdict | When to use it |
|---|---|
| **STAY** | Existing system meets current and credible future requirements; migration has no proved net value |
| **OPTIMIZE** | Fix the problem in the current language: profiling, algorithms, data access, async, typing or deployment |
| **ISOLATE** | Replace one dependency or hot path, or put a native implementation behind the existing public interface |
| **PARTIAL PORT** | A pilot proves a worthwhile gain for a bounded slice and all consumers remain compatible |
| **FULL MIGRATION** | Narrow changes cannot meet a requirement; a broad port has verified net value, parity and recovery |
| **INVESTIGATE** | Missing evidence, unbounded dependency radius, no working judge, unsafe rollback, or a port that scores best but has not yet passed its gates |

If a port scores highest but still has a blocking issue, the verdict is **INVESTIGATE**. The review names the missing evidence and the cheapest way to get it.

## How the evidence changes the decision

| Review | What tipped the decision |
|---|---|
| [Three Python repositories](assessments/2026-11-07/README.md) · read-only field test | **STAY**, with targeted optimization if needed. In one service, the team’s own load test showed that changes in Python already met its simulated target. The review did not rerun those tests. |
| [Discord Read States](assessments/retrospective/discord-read-states.md) · retrospective | **INVESTIGATE → PARTIAL PORT** in the worked example. The Rust service eliminated latency spikes under load. In the illustrative matrix, the port only wins if the team also values trying Rust as a service language. |
| [Dropbox Nucleus](assessments/retrospective/dropbox-nucleus.md) · retrospective | **INVESTIGATE** pending a pilot. The case for rebuilding the sync engine was strong. A small experiment could help decide between Rust and a redesign in Python. |

The retrospectives apply the framework to public write-ups after the fact. We chose the [weights and ratings](assessments/retrospective/README.md) to illustrate the method. Neither team published those scores.

## The decision path

```mermaid
flowchart TD
    A["Intake interview"] --> B["Read code read-only, follow-up questions"]
    B --> C{"Reliable baseline?"}
    C -->|No| Z["INVESTIGATE or STAY"]
    C -->|Yes| D["Compare STAY, OPTIMIZE, ISOLATE and ports; optional research and spikes; draft matrix"]
    D --> E["Map incoming/outgoing code, runtime, data, ops dependencies"]
    E --> F{"Critical boundaries accounted for?"}
    F -->|No| Z
    F -->|Yes| G["Validate independent judge, incl. deliberately broken cases"]
    G --> H{"Judge detects divergence?"}
    H -->|No| Z
    H -->|Yes| I["Smallest representative pilot"]
    I --> J{"Matrix: material net benefit with safe rollback?"}
    J -->|No| K["STAY / OPTIMIZE / ISOLATE"]
    J -->|Yes| L["Human authorization: PARTIAL PORT / FULL MIGRATION"]
    L --> M["Canary, observe, rehearse rollback, then retire"]
```

**Non-negotiable:** a faster implementation that weakens a guarantee, corrupts state, or breaks an unobserved consumer is not an improvement. Gates on correctness, authority, dependency completeness and recovery are checked before the decision matrix, and no score can override them.

## What's in this repository

| Resource | Purpose |
|---|---|
| [skills/portability-gate/SKILL.md](skills/portability-gate/SKILL.md) | Agent instructions and operating order |
| [FRAMEWORK.md](skills/portability-gate/FRAMEWORK.md) | Normative G0–G7 decision gates, economics, verdict rules and sign-offs |
| [INTERVIEW.md](skills/portability-gate/INTERVIEW.md) | Two-round intake interview: question bank and rules |
| [EVIDENCE.md](skills/portability-gate/EVIDENCE.md) | Evidence grades and the rules for opt-in external research |
| [DECISION-MATRIX.md](skills/portability-gate/DECISION-MATRIX.md) | Gate screen, owner weights, graded reasons, ratings and close-call check |
| [SPIKES.md](skills/portability-gate/SPIKES.md) | Throwaway feasibility builds: what they may answer and the rules they follow |
| [DEPENDENCIES.md](skills/portability-gate/DEPENDENCIES.md) | Bidirectional code, runtime, data, deployment, security and ownership mapping |
| [VALIDATION.md](skills/portability-gate/VALIDATION.md) | Independent judge, failure sensitivity, pilot benchmarking, rollout and rollback |
| [templates/](skills/portability-gate/templates/) | Assessment, decision matrix, spike record, dependency census, parity and rollout, decision record |
| [examples/](skills/portability-gate/examples/DECISION-EXAMPLES.md) | Hypothetical stay, optimize, partial and investigate outcomes |
| [assessments/2026-11-07](assessments/2026-11-07/README.md) | First field test on three Python repositories |
| [assessments/retrospective](assessments/retrospective/README.md) | The gate applied to two published migrations: Discord (Go → Rust) and Dropbox (Python → Rust) |
| [PRIOR-ART.md](PRIOR-ART.md) | Sources, borrowed concepts and limitations |
| [AGENTS.md](AGENTS.md) / [CLAUDE.md](CLAUDE.md) | Instructions for agents working on this repository |

## Why this exists

Migration guidance often starts *after* a target language is chosen. Portability Gate tests the premise first. It takes inspiration from [Anthropic's Code Migration Kit](https://github.com/anthropics/code-migration-kit-with-claude-code) on feasibility and independent parity judging, [Grimp](https://github.com/python-grimp/grimp) for Python import investigation, and [Dropbox's account of its sync-engine rewrite](https://dropbox.tech/infrastructure/rewriting-the-heart-of-our-sync-engine) on when a substantial rewrite is warranted. Import scanning is necessary but insufficient: external consumers, events, schemas, IAM, jobs, secrets, runtime behaviour and recovery must be investigated separately, and the people who run the system are asked directly. See [PRIOR-ART.md](PRIOR-ART.md).

## Maturity

**v0.2 ships as Markdown instructions and templates for coding agents.** It has been field-tested read-only on three Python repositories (all STAY or OPTIMIZE) and applied retrospectively to two published migrations (one PARTIAL PORT, one rewrite supported pending a pilot). It does not yet provide automatic discovery scripts, CI enforcement or empirical migration benchmarks, and it has not been tested against a migration that failed. See [CHANGELOG.md](CHANGELOG.md).

MIT licensed.
