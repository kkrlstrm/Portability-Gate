# Field assessment: callusguard

**Assessment:** PG-2026-002 · **Source:** [callusguard @ b5cd910](https://github.com/kkrlstrm/callusguard/tree/b5cd9105ad8a2e4b44020d3a6947f81a04f953d4) · **Date:** 2026-11-07  
**Current recommendation: STAY in Python.**  
**Migration authorization: BLOCKED (INVESTIGATE if proposed).** No executed benchmarks or migration.

## G0 — Architecture and constraints

**OBSERVED:** This is a distributed Python >=3.9 CLI package, version 0.6.0 with command entrypoints `callus` and `wroteonly` ([pyproject.toml](https://github.com/kkrlstrm/callusguard/blob/b5cd9105ad8a2e4b44020d3a6947f81a04f953d4/pyproject.toml)). Its core dependency list is **empty**, with optional FastAPI/Postgres telemetry deps, explicitly isolating the synchronous tool-call path. `callusguard/guard/engine.py` is pure stdlib rule matching and restrictive-action precedence; `runner.py` reads stdin hook JSON, selects host based on payload, emits host-specific text/JSON/exit codes, and logs redacted audit data best effort.

**Important nuance:** Unlike the private coordinator's push preflight ([case C](private-coordinator.md)), `runner.py` explicitly **falls open on unexpected errors** to avoid wedging agent sessions. Do not assume all governance components must fail closed; equivalence requires preserving each contract and understanding the security implications of this design. Migrating to a compiled binary might trade cold-start for distribution/ABI complexity and hook compatibility.

## G1 — Evidence status

**OBSERVED:** `tests/test_dependency_wall.py` enforces zero third-party runtime imports using Python `-S`, tests hook entry scripts, and asserts telemetry is not reachable from the enforcement path. `guard/engine.py` resolves block > deny > nudge > monitor, independent of severity between classes. `guard/runner.py` documents exact legacy message text, environment variables and exit behavior for Claude Code and Codex.

**REPORTED:** README describes production enforcement and telemetry measurements, but **none measure per-hook wall time, cold Python startup, memory or packaging-related incidents**. This assessment independently measured **nothing**. There is no evidence of a performance bottleneck that requires Rust or Go.

## G2 — Fair alternatives

| Option | Reason | Disposition |
|---|---|---|
| STAY | Python stdlib-only hook, cross-host shared code and existing CI dependency isolation | **Recommended** |
| OPTIMIZE | If hook latency rises: measure startup/import/read/regex match/audit separately; cache or precompile regex only if profiling justifies | First conditional response |
| ISOLATE | Small native engine behind identical stdin/stdout/exit contract, retaining Python CLI for learning/telemetry | Conditional only |
| PARTIAL PORT Rust/Go | Could reduce startup/footprint or ease standalone binary distribution; must preserve bytes, install paths and fall-open behavior | No proven gain |
| TypeScript/Node | Adds a runtime and dependency chain without current demonstrated benefit in the synchronous hook | Unjustified |
| FULL MIGRATION | Broad rewrite of successful evidence/learning + hook stack creates costly compatibility surface | Reject |

## G3 — Bidirectional dependency sample

| Edge | Direction | Contract / blast risk | Evidence | Confidence |
|---|---|---|---|---|
| Claude Code/Codex host and hook install scripts → `guard.runner` | IN | stdin JSON, host identification, environment prefix, stdout/stderr, exit 0 vs exit 2, exact nudge/block text | [runner.py](https://github.com/kkrlstrm/callusguard/blob/b5cd9105ad8a2e4b44020d3a6947f81a04f953d4/callusguard/guard/runner.py) | Observed; installed hooks unknown |
| `guard.runner` → `guard.engine`, `core.hosts`, `core.audit` | OUT | regex/glob order, most restrictive wins, redaction and error policy | [runner.py](https://github.com/kkrlstrm/callusguard/blob/b5cd9105ad8a2e4b44020d3a6947f81a04f953d4/callusguard/guard/runner.py), [engine.py](https://github.com/kkrlstrm/callusguard/blob/b5cd9105ad8a2e4b44020d3a6947f81a04f953d4/callusguard/guard/engine.py) | Observed |
| Guard ↔ JSON rule formats, env vars, audit files | SHARED | rule metadata/tier ceilings, bytes/encoding, paths, audit correlation | [engine.py](https://github.com/kkrlstrm/callusguard/blob/b5cd9105ad8a2e4b44020d3a6947f81a04f953d4/callusguard/guard/engine.py), [runner.py](https://github.com/kkrlstrm/callusguard/blob/b5cd9105ad8a2e4b44020d3a6947f81a04f953d4/callusguard/guard/runner.py) | Observed; other consumers UNKNOWN |
| Published package / scripts / user installations | IN | PyPI packaging, OS-specific interpreter paths, updates and uninstallation | [pyproject.toml](https://github.com/kkrlstrm/callusguard/blob/b5cd9105ad8a2e4b44020d3a6947f81a04f953d4/pyproject.toml) | Observed package; deployed consumers UNKNOWN |
| Telemetry and broader RunTune learning ecosystem | IN/OUT | Observed data/rule schemas and shared assumption of hook behavior | [README](https://github.com/kkrlstrm/callusguard/blob/b5cd9105ad8a2e4b44020d3a6947f81a04f953d4/README.md) | Documented conceptual linkage; actual API/dependency UNKNOWN |

**Stop condition:** without census of installed hook scripts, machine paths, supported host versions and emitted-event readers, no cross-language port may ship. A binary's small benchmark win can still break hook execution or an operator's log parser.

## G4 — Portability judge

A useful judge here is unusually concrete: a language-neutral subprocess golden harness that feeds recorded/sanitized hook JSON fixtures to **both** implementations and compares exact stdout, stderr, exit codes, rule ordering, env toggles and audit records after timestamp normalization. Seed mutations: swap `deny` and `block`, skip redaction, choose wrong host, change prefix or exit status, mishandle empty/malformed stdin. Preserve unexpected-error fallback and document the risk tradeoff separately.

**Existing tests:** Dependency-wall tests are observed in source but **not executed**; they do not establish a validated cross-language differential judge. Negative-mutation sensitivity remains **UNKNOWN**.

## G5–G7 — Conditional pilot

**Not run.** Only if measured hook overhead or packaging/support burden merits it: instrument representative tool calls on macOS/Linux/Windows where supported; consider an **isolated Rust or Go executable** with exact process/JSON behavior, while the learning/derivation pipeline stays Python. Include startup, RSS, p95/p99 wall time and binary release support in total cost. Rollback R0 might be possible if no persistent format changes, but installation and version reversal must be rehearsed.

**Gates:** G0 PASS; G1 BLOCK (no measured hook pain); G2 PASS (qualitative options); G3 BLOCK (installed/cross-repo consumer census absent); G4 BLOCK (independent judge unverified); G5 NOT RUN; G6 NOT AUTHORIZED; G7 NOT RUN.

**Revisit when:** hook p99/startup introduces measurable user-visible delay, interpreter packaging proves fragile, or host compatibility requires a portable executable. Until then, **STAY**.
