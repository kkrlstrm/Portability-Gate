# Prior Art — Adopt Patterns, Not Unverified Claims

Portability Gate is an original, language-neutral decision standard, informed by existing engineering practice. It does **not** vendor or copy these projects. No stars/benchmarks are used as selection evidence, and this framework has not run those tools against a target repository.

| Reference | What we borrow | Where it stops |
|---|---|---|
| [Anthropic Code Migration Kit](https://github.com/anthropics/code-migration-kit-with-claude-code) | Feasibility first; "don't migrate"; independent judge, dependency/rules mapping, gates, human review | Focused on executing structure-preserving language migrations; this project decides among staying, optimizing, isolating and porting first |
| [Grimp](https://github.com/python-grimp/grimp) | Directed Python import edges and chains | Cannot show undocumented runtime cross-service, data or human consumers |
| [Dropbox: Rewriting the Heart of Our Sync Engine](https://dropbox.tech/infrastructure/rewriting-the-heart-of-our-sync-engine) (2020) | Whole-system justification; correctness as well as performance; its published rewrite checklist overlaps closely with G0–G2 | A single organization's experience, not a general benchmark. Assessed retrospectively in [assessments/retrospective](assessments/retrospective/dropbox-nucleus.md) |
| [Dropbox: Testing sync at Dropbox](https://dropbox.tech/infrastructure/-testing-our-new-sync-engine) (2020) | Deterministic, seeded randomized testing as an independent judge for a redesign | Describes Dropbox's systems; not a reusable tool |
| [Discord: Why Discord is switching from Go to Rust](https://discord.com/blog/why-discord-is-switching-from-go-to-rust) (2020) | A bounded single-service port after in-language tuning, load-tested and canaried | One service and one team's account. Assessed retrospectively in [assessments/retrospective](assessments/retrospective/discord-read-states.md) |
| [maturin](https://www.maturin.rs/) | A possible bounded Rust native extension under a Python API | Packaging tool, not a decision criterion or performance guarantee |
| [py2many](https://github.com/py2many/py2many) | Translation experiments and gap exploration | Generated code requires semantics/quality/reliability verification |
| [Nikolov et al., "How is Google using AI for internal code migrations?"](https://arxiv.org/abs/2501.06972) (arXiv 2501.06972, 2025) | Experience report on LLM-assisted code migrations across a range of migration cases in one enterprise; reports that LLMs reduced migration time and lowered the barrier to starting | The authors describe it as an experience report, not a research study with comparisons; its results are Google's and are not reproduced here |
| [Ou et al., "RustRepoTrans"](https://arxiv.org/abs/2411.13990) (arXiv 2411.13990) | Evidence that repository context (dependencies, cross-module references) makes translation markedly harder than isolated functions | A benchmark of model translation ability, not of migration decisions |

Earlier drafts listed further projects as review leads without verified sources. They have been removed; a source is added here only once its canonical URL, license and status are verified. This framework independently expresses the ideas of call-site census, cheapest fix first, leaf-to-root ordering, sync with active upstream, reversible replacement and translation stress testing.

**Attribution policy:** cite the exact source before adopting implementation code; verify its license. Conceptual techniques such as differential testing, canary rollout and dependency graphs are generic engineering methods. Do not claim Portability Gate is an Anthropic fork or certified integration.
