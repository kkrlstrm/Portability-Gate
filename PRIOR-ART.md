# Prior Art — Adopt Patterns, Not Unverified Claims

Portability Gate is an original, language-neutral decision standard, informed by existing engineering practice. It does **not** vendor or copy these projects. No stars/benchmarks are used as selection evidence, and this framework has not run those tools against a target repository.

| Reference | What we borrow | Where it stops |
|---|---|---|
| [Anthropic Code Migration Kit](https://github.com/anthropics/code-migration-kit-with-claude-code) | Feasibility first; "don't migrate"; independent judge, dependency/rules mapping, gates, human review | Focused on executing structure-preserving language migrations; this project decides among staying, optimizing, isolating and porting first |
| [Grimp](https://github.com/python-grimp/grimp) | Directed Python import edges and chains | Cannot show undocumented runtime cross-service, data or human consumers |
| [Dropbox: Rewriting the Heart of Our Sync Engine](https://dropbox.tech/infrastructure/rewriting-the-heart-of-our-sync-engine) | Whole-system justification; correctness as well as performance; careful rewrite rationale | A single organization's experience, not a general benchmark |
| [maturin](https://www.maturin.rs/) | A possible bounded Rust native extension under a Python API | Packaging tool, not a decision criterion or performance guarantee |
| [py2many](https://github.com/py2many/py2many) | Translation experiments and gap exploration | Generated code requires semantics/quality/reliability verification |
| [Google AI-assisted migration research](https://research.google/pubs/) | Deterministic candidate selection and build/test verification with human review | Citation to a general research portal until a specific publication is verified; do not claim its details as independently validated here |

Additional projects named during discovery—`transform-my-repo`, `Oxidize`, a Rust Porting Playbook, and RustRepoTrans—are **review leads**, not asserted dependencies. Verify exact canonical repository/publication URLs, license and status before borrowing text, templates, or claiming statistics. This framework independently expresses the ideas of call-site census, cheapest fix first, leaf-to-root ordering, sync with active upstream, reversible replacement and translation stress testing.

**Attribution policy:** cite the exact source before adopting implementation code; verify its license. Conceptual techniques such as differential testing, canary rollout and dependency graphs are generic engineering methods. Do not claim Portability Gate is an Anthropic fork or certified integration.
