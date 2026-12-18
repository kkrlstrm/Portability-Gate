# Portability Gate

**Migrate when the evidence warrants it. Stay when it doesn't.**

A language-neutral decision framework for software migrations, focused on **observable benefit, dependency blast radius, behavioral parity, and reversibility**. It ships as an agent skill for Claude Code, Codex and other coding agents, and works equally as a checklist for human reviewers.

**This is a decision framework, not an automatic translator.** Its first job is to answer whether a migration should happen at all. Python, TypeScript/JavaScript, Go, Rust or any other candidate must earn its selection.

## Install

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

## Use

> Run Portability Gate on [component/repo]. Should it stay, be optimized, be isolated, be partially ported or be fully migrated? Start read-only and interview me first.

The agent then:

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

An agent must never silently treat **PARTIAL PORT** or **FULL MIGRATION** as the expected answer.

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

**v0.2: documentation-only framework, packaged as an agent skill.** It has been field-tested read-only on three Python repositories (all STAY or OPTIMIZE) and applied retrospectively to two published migrations (one PARTIAL PORT, one rewrite supported pending a pilot). It does not yet provide automatic discovery scripts, CI enforcement or empirical migration benchmarks, and it has not been tested against a migration that failed. See [CHANGELOG.md](CHANGELOG.md).

MIT licensed.
