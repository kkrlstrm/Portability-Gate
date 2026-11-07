# Portability Gate

**Migrate when the evidence warrants it. Stay when it doesn't.**

A language-neutral decision framework for software migrations, focused on **observable benefit, dependency blast radius, behavioral parity, and reversibility**. Works with Claude Code, Codex and human reviewers, across local repositories, production systems and multi-repo platforms.

**This is a decision framework, not an automatic translator.** Its first job is to answer whether migration should happen at all. Python, TypeScript/JavaScript, Go, Rust, or any other candidate must earn its selection.

## Six possible outcomes

| Verdict | When to use it |
|---|---|
| **STAY** | Existing system meets current/credible future requirements; migration has no proved net value |
| **OPTIMIZE** | Fix the problem in the current language through profiling, algorithms, data access, async, typing or deployment |
| **ISOLATE** | Replace one dependency/hot path or hide a native implementation behind the existing public interface |
| **PARTIAL PORT** | Pilot proves a worthwhile gain for a bounded slice and all consumers remain compatible |
| **FULL MIGRATION** | Narrow changes cannot meet a requirement; broad port has verified net value, parity and recovery |
| **INVESTIGATE** | Missing evidence, unbounded dependency radius, insufficient test judge or unsafe rollback |

An agent must never silently treat **PARTIAL PORT** or **FULL MIGRATION** as the expected answer.

## The decision path

```mermaid
flowchart TD
    A["Document actual constraint"] --> B{"Reliable baseline?"}
    B -->|No| Z["INVESTIGATE or STAY"]
    B -->|Yes| C["Compare STAY, OPTIMIZE, ISOLATE and ports"]
    C --> D["Map incoming/outgoing code, runtime, data, ops dependencies"]
    D --> E{"Critical boundaries accounted for?"}
    E -->|No| Z
    E -->|Yes| F["Validate independent contract judge, incl. deliberately broken cases"]
    F --> G{"Judge detects divergence?"}
    G -->|No| Z
    G -->|Yes| H["Smallest representative pilot"]
    H --> I{"Material net benefit with safe rollback?"}
    I -->|No| J["STAY / OPTIMIZE / ISOLATE"]
    I -->|Yes| K["Human authorization: PARTIAL PORT / FULL MIGRATION"]
    K --> L["Canary, observe, rehearse rollback, then retire"]
```

**Non-negotiable:** A faster implementation that weakens a guarantee, corrupts state, or breaks an unobserved consumer is not an improvement. Gates on correctness, authority, dependency completeness and recovery cannot be overridden by a performance score.

## What's in this repository

| Resource | Purpose |
|---|---|
| [FRAMEWORK.md](FRAMEWORK.md) | Normative G0–G7 decision gates, economics, verdict rules and sign-offs |
| [DEPENDENCIES.md](DEPENDENCIES.md) | Bidirectional code + runtime + data + deployment + security + human ownership mapping |
| [VALIDATION.md](VALIDATION.md) | Independent test judge, failure sensitivity, pilot benchmarking, rollout and rollback |
| [skill/SKILL.md](skill/SKILL.md) | Portable agent instructions for Claude/Codex-compatible workflows |
| [AGENTS.md](AGENTS.md) / [CLAUDE.md](CLAUDE.md) | Agent operating constraints |
| [templates/ASSESSMENT.md](templates/ASSESSMENT.md) | Baseline, alternatives, requirements and G0–G7 status |
| [templates/DEPENDENCY-CENSUS.md](templates/DEPENDENCY-CENSUS.md) | Inbound, outbound and shared dependency edge register |
| [templates/PARITY-AND-ROLLOUT.md](templates/PARITY-AND-ROLLOUT.md) | Judge, pilot, metrics, canary and tested recovery |
| [templates/DECISION-RECORD.md](templates/DECISION-RECORD.md) | Signed verdict and its evidence |
| [examples/DECISION-EXAMPLES.md](examples/DECISION-EXAMPLES.md) | Hypothetical stay, optimize, partial and investigate outcomes |
| [PRIOR-ART.md](PRIOR-ART.md) | Sources, borrowed concepts and limitations |

## Getting started

In a target repository, install/copy the skill to the appropriate agent skill directory or give the agent the contents of [skill/SKILL.md](skill/SKILL.md). Then ask:

> Run Portability Gate for [component/repo]. Assess whether its existing implementation should stay, be optimized, be isolated, partially ported or fully migrated. Start read-only. Inspect upstream and downstream call sites, runtime consumers, persisted formats, operations and ownership. Use measurable evidence. Do not implement anything until I explicitly approve the pilot.

Use the templates to assemble a reviewable report. **Do not claim an assessment is an approved migration.** The evaluator should provide a preliminary verdict with confidence and exact evidence, including unresolved unknowns. Human approval is required for execution and production rollout.

## Examples of sound decisions

A Python API orchestrator that spends almost all its time waiting on upstream APIs may warrant **STAY** or **OPTIMIZE** rather than a Node.js rewrite. A proven CPU-intensive leaf routine with a stable Python API could merit a **PARTIAL PORT** to Rust via an extension. A distributed authorization engine with untracked callers or irreversible schema changes should return **INVESTIGATE**, regardless of its projected Go/Rust speed. These are illustrative scenarios, not measured case studies.

## Why this exists

Migration guidance often starts *after* a target language is chosen. Portability Gate instead tests the premise. It takes inspiration from [Anthropic's Code Migration Kit](https://github.com/anthropics/code-migration-kit-with-claude-code) on feasibility and independent parity judging, [Grimp](https://github.com/python-grimp/grimp) for Python import investigation, and [Dropbox's account of its sync-engine rewrite](https://dropbox.tech/infrastructure/rewriting-the-heart-of-our-sync-engine) on when a substantial rewrite is genuinely warranted. Import scanning is necessary but insufficient: external consumers, events, schemas, IAM, jobs, secrets, runtime behavior and recovery must be investigated independently. See [PRIOR-ART.md](PRIOR-ART.md).

## Maturity

**v0.1: documentation-only, repository-neutral framework.** It does not yet provide automatic discovery scripts, numeric scoring, CI enforcement or empirical migration benchmarks. It makes no claim to have validated a target repo. No external dependencies are required to read/apply it.

MIT licensed.
