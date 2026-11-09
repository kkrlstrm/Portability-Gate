# Portability Gate

**Migrate when the evidence warrants it. Stay when it doesn't. Either way, say what the system needs.**

A language-neutral decision framework for software migrations, focused on **observable benefit, dependency blast radius, behavioral parity, and reversibility**. Works with Claude Code, Codex and human reviewers, across local repositories, production systems and multi-repo platforms.

**This is a decision framework, not an automatic translator.** Its first job is to answer whether migration should happen at all. Python, TypeScript/JavaScript, Go, Rust, or any other candidate must earn its selection.

## Three outputs

Every assessment states three things in its headline:

| Output | Values |
|---|---|
| **Language decision** and migration readiness | **STAY** (or **STAY — unmeasured**), **PARTIAL PORT**, **FULL MIGRATION**, **INVESTIGATE**; readiness NOT PURSUED / BLOCKED / ASSESSABLE / PILOT APPROVED / ROLLOUT APPROVED |
| **Engineering actions** in the current language | **RECONFIGURE** (execution model, config only), **OPTIMIZE** (code, queries, data movement), **REDESIGN** (same language, different architecture), **REPACKAGE** (base image, runtime, pins, distribution), **ISOLATE** (one dependency or hot path behind the existing interface), **HARDEN-JUDGE** (an existing check that missed seeded breaks) |
| **Fit note** | the best-fit language and architecture for the workload if built today, and whether switching cost prices out the gap |

An agent must never silently treat **PARTIAL PORT** or **FULL MIGRATION** as the expected answer. A **STAY** with no actions is a claim that nothing needs doing, and must pass the minimum evidence sweep (FRAMEWORK.md G0); otherwise it is **STAY — unmeasured**.

## The decision path

```mermaid
flowchart TD
    A["Frame the decision object; verify the trigger"] --> S{"Minimum evidence sweep complete?"}
    S -->|No| U["STAY — unmeasured (list gaps)"]
    S -->|Yes| B["Baseline by workload profile; decompose; compute ceilings"]
    B --> C["Compete in-language actions and language options"]
    C --> T["Seeded-mutant check on existing judges"]
    T --> D["Map code, runtime, data, build, distribution and ops dependencies"]
    D --> E{"Port credible and critical boundaries accounted for?"}
    E -->|No| J["STAY + engineering actions"]
    E -->|Yes| F["Independent contract judge, incl. deliberately broken cases"]
    F --> G{"Judge detects divergence?"}
    G -->|No| Z["INVESTIGATE"]
    G -->|Yes| H["Smallest representative pilot, scaled to rollback class"]
    H --> I{"Material net benefit above ceiling threshold, safe rollback?"}
    I -->|No| J
    I -->|Yes| K["Human authorization: PARTIAL PORT / FULL MIGRATION"]
    K --> L["Canary, observe, rehearse rollback, then retire"]
```

Engineering actions that change an observable contract (ordering, timing, durability, failure behaviour, output) need their own judge and pilot, scaled to their rollback class.

**Non-negotiable:** A faster implementation that weakens a guarantee, corrupts state, or breaks an unobserved consumer is not an improvement. Gates on correctness, authority, dependency completeness and recovery cannot be overridden by a performance score.

## What's in this repository

| Resource | Purpose |
|---|---|
| [FRAMEWORK.md](FRAMEWORK.md) | Normative G0–G7 decision gates, evidence sweep, workload profiles, economics, decision rules and sign-offs |
| [DEPENDENCIES.md](DEPENDENCIES.md) | Bidirectional code + runtime + data + build + distribution + deployment + security + human ownership mapping |
| [VALIDATION.md](VALIDATION.md) | Independent judge (incl. judge patterns by workload), failure sensitivity, pilot benchmarking, rollout and rollback |
| [PROBES.md](PROBES.md) | Read-only measurement methods for the evidence sweep and baseline |
| [skill/SKILL.md](skill/SKILL.md) | Portable agent instructions for Claude/Codex-compatible workflows |
| [AGENTS.md](AGENTS.md) / [CLAUDE.md](CLAUDE.md) | Agent operating constraints |
| [templates/ASSESSMENT.md](templates/ASSESSMENT.md) | Headline, evidence sweep, baseline, decomposition, alternatives, fit note and G0–G7 status |
| [templates/DEPENDENCY-CENSUS.md](templates/DEPENDENCY-CENSUS.md) | Edge register, deployment instances and matrix census |
| [templates/PARITY-AND-ROLLOUT.md](templates/PARITY-AND-ROLLOUT.md) | Judge, pilot, metrics, canary and tested recovery |
| [templates/DECISION-RECORD.md](templates/DECISION-RECORD.md) | Signed decision, actions and evidence |
| [examples/DECISION-EXAMPLES.md](examples/DECISION-EXAMPLES.md) | Hypothetical stay, optimize, partial and investigate outcomes |
| [assessments/](assessments/) | Field runs: 2026-11-07 (source only, three repositories) and 2026-11-09 (six production components, measured) |
| [PRIOR-ART.md](PRIOR-ART.md) | Sources, borrowed concepts and limitations |

## Getting started

In a target repository, install/copy the skill to the appropriate agent skill directory or give the agent the contents of [skill/SKILL.md](skill/SKILL.md). Then ask:

> Run Portability Gate for [component/repo]. Decide whether it should keep its language, and what work it needs either way. Start read-only. Run the minimum evidence sweep and measure with the matching workload profile. Inspect upstream and downstream call sites, runtime consumers, persisted formats, build and distribution, operations and ownership. Do not implement anything until I explicitly approve a pilot.

Use the templates to assemble a reviewable report. **Do not claim an assessment is an approved migration.** The evaluator should provide the three-part headline with confidence and exact evidence, including unresolved unknowns. Human approval is required for execution and production rollout.

## Examples of sound decisions

A Python API orchestrator that spends almost all its time waiting on upstream APIs may warrant **STAY** with an **OPTIMIZE** action rather than a Node.js rewrite. A proven CPU-intensive leaf routine with a stable Python API could merit a **PARTIAL PORT** to Rust via an extension. A distributed authorization engine with untracked callers or irreversible schema changes should return **INVESTIGATE**, regardless of its projected Go/Rust speed. These are illustrative scenarios; see [assessments/2026-11-09](assessments/2026-11-09/README.md) for measured ones.

## Why this exists

Migration guidance often starts *after* a target language is chosen. Portability Gate instead tests the premise. It takes inspiration from [Anthropic's Code Migration Kit](https://github.com/anthropics/code-migration-kit-with-claude-code) on feasibility and independent parity judging, [Grimp](https://github.com/python-grimp/grimp) for Python import investigation, and [Dropbox's account of its sync-engine rewrite](https://dropbox.tech/infrastructure/rewriting-the-heart-of-our-sync-engine) on when a substantial rewrite is genuinely warranted. Import scanning is necessary but insufficient: external consumers, events, schemas, IAM, jobs, secrets, runtime behavior and recovery must be investigated independently. See [PRIOR-ART.md](PRIOR-ART.md).

## Maturity

**v0.2: documentation-only, repository-neutral framework, revised after one measured production field run.** It does not yet provide discovery or probe scripts, numeric scoring, CI enforcement or empirical migration benchmarks. Its "do not migrate" answers have held up under measurement in nine components; **its "migrate" answers are uncalibrated**, because no assessed component has yet warranted a port. No external dependencies are required to read/apply it.

MIT licensed.
