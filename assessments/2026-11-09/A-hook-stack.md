# A-hook-stack: synchronous Claude Code hook stack

**Assessment ID:** PG-FIELD-A-hook-stack · **Date:** 2026-11-09 · **Author:** Claude (sub-agent, read-only)
**Pinned:** kai-gtm-agents `9190c0d0` (branch `feat/worker-runtime-fly`, dirty tree, hook files unmodified); coord `ae774c2e` (editable install from `/Users/kaikarlstrom/coord`); Claude Code 2.1.312 on the laptop (transcripts in the window also show 2.1.280).
**Machine:** Apple M5 Pro, 18 cores, 48 GB, macOS 27.0.1, load average ~3.5 during measurement.
**Raw artifacts:** `SCRATCH/A-hook-stack/` (bench.py, cpu.py, transcript_hook_timing.py, res_*.json, imptime_*.txt, transcript_timing_30d*.json, mut/).

Evidence grades: **OS** = OBSERVED SOURCE, **RR** = REPORTED RESULT, **REP** = REPRODUCED, **PO** = PRODUCTION OBSERVED, **INF** = INFERRED, **UNK** = UNKNOWN.

---

## Part 1 — Assessment

### Recommendation

- **Current action: OPTIMIZE** (in Python, mostly in hook configuration). No language change.
- **Migration readiness: BLOCKED** for any port. G3 has unresolved edges: the guard's Python-`re` rule language is shared with other consumers, and the Fly images are not inventoried. No pilot has been run. Readiness for the OPTIMIZE pilot itself: **ASSESSABLE**. It needs a small race judge (see Judge sketch) and Kai's approval, because it edits `~/.claude/settings.json`, which is shared context.
- **Confidence: MEDIUM-HIGH** on "do not port". The local timings and the production differential agree to within ~10 ms on every path where both exist. **MEDIUM** on the size of the OPTIMIZE gain, because `async: true` has not been tried here.

### What the stack is (OS)

Two settings files are merged. The project file `.claude/settings.json` holds the guard; the user file `~/.claude/settings.json` holds everything else. Claude Code runs every matching hook for one event **in parallel** (RR, Claude Code hooks docs, code.claude.com/docs/en/hooks: "When an event fires, its matching hooks run in parallel"). So the latency an event adds is the **maximum** over its hooks, not the sum.

| Event / tools | Command hooks (one process each per call) | HTTP hook |
|---|---|---|
| PreToolUse Bash | `python3 scripts/hooks/pretooluse-guard.py` (PATH resolves to framework 3.13, INF) + `COORD_DRIFT_MODE=warn <fw3.13> -m coord.drift.hook pre` | cc-logger :8787, 5 s timeout |
| PreToolUse Edit/Write/MultiEdit/NotebookEdit | guard + drift pre | cc-logger |
| PreToolUse mcp__Neon__* | guard | cc-logger |
| PostToolUse Bash | `coord.drift.hook post` | cc-logger |
| PostToolUse Read (Grep/Glob/NotebookRead are not tools in this harness) | `coord.client.hooks.session post-tool-use` + `coord.drift.hook post` | cc-logger |
| PostToolUse Edit/Write/MultiEdit | drift post + `sh -c '[ -f … ] && /usr/bin/python3 memory-index-hook.py'` | cc-logger |
| SessionStart | coord session-start (network register), peer-address-hook (POSTs to :8787), session-title-hook | cc-logger |
| SessionEnd | coord session-end (network close) | cc-logger |

What each hook does (OS):
- **guard** (`scripts/hooks/guard/*`): stdlib only. It matches 8 main-session regex rules and appends to a hash-chained `~/.gtm-daily/agent-guard/audit.jsonl` only when a rule fires. It makes no network call and fails open. The same entry point serves Codex (`.codex/hooks.json`) and hands off to the fail-closed `slack-agent-guard.py` when `GTM_SLACK_AGENT` is set.
- **drift pre/post** (`coord/drift/hook.py`, `capture.py`, `check.py`): runs `git` subprocesses and makes no network call. `post` writes the read file into the repo's object store (`git hash-object -w`), which is shared state, and appends to `~/.coord/drift/<sid>.jsonl`. `pre` reads that state and in warn mode only adds context.
- **coord session post-tool-use**: records reads to `~/.coord/reads/`. Every 120 s per repo root it sends a **network heartbeat** to `https://coord-plane.fly.dev` (httpx, 10 s timeout). `coord.client.api` imports `httpx` at module load on every call.
- **memory-index-hook**: does nothing unless the path is in the memory dir.

### Gate ledger

| Gate | Status | Evidence | Reopen trigger |
|---|---|---|---|
| G0 Scope | **PASS** (no dated pain) | Single owner (Kai). No SLO. No recorded complaint about hook latency. The trigger is this assessment. A credible non-performance risk: hooks hardcode `/Library/Frameworks/Python.framework/Versions/3.13/bin/python3` plus a user-site editable `coord` install. A Python upgrade or removal would break them, and the failure would show only as a non-blocking hook error (INF from the docs' timeout and error rules). | Python/OS upgrade; hooks start erroring; a fail-closed requirement appears |
| G1 Baseline | **PASS for the recommendation; PARTIAL for migration** | Local REP timings for every hook. A PO differential of post-hook overhead over 30 days of transcripts, using HTTP-only tools as the control group. PO call volume from `tool_calls`. Gaps: production pre-phase time for calls where no hook prints anything is not observable; guard cost inside Fly `claude -p` images is UNK; coord-plane heartbeat RTT is UNK (not called). | A new hook is added; tool volume changes by 3x or more |
| G2 Alternatives | **PASS** | Table below. Each option's gain is computed from measured numbers. | — |
| G3 Dependency census | **PARTIAL → BLOCK for port** | Edges below. Python-`re` dialect shared by the guard, `guard_replay.py` (agent-guard-review) and `slack-agent-guard.py` (lookahead `(?=`, `(?!`, backrefs `\1 \2`), which RE2/Go and Rust `regex` do not support. Codex shares the entry point. coord hooks fire in **every repo** on this laptop (user settings). 8 Fly images `COPY .claude/`; whether their `claude -p` loads the guard is UNK. | Census of Fly images; other machines running coord |
| G4 Independent judge | **PARTIAL** (guard yes; drift/coord not run) | `tests/hooks/test_guard.py`: 54 tests pass (REP, 0.86 s). Its FixtureReplay class drives the real entry scripts as subprocesses (stdin JSON → stdout/exit code), so it tests the process boundary and could judge a port. **Mutation sensitivity REP:** in a scratch copy, 4 seeded breaks were all detected: allow-all → 17 failures; block exits 0 → 11; precedence inverted → 1; `unless` ignored → 1. The last two are caught by one test each, which is thin coverage. The coord test suite (`test_drift.py`, `test_hook_refusals.py`, `test_heartbeat.py`…) exists (OS) but was not run. No judge exists for the ordering contract between drift post and drift pre, and the OPTIMIZE option would change that contract. | Before any async or port change |
| G5 Pilot | **NOT RUN** (proposal below) | — | Approval |
| G6 Decision | **RECOMMENDATION ONLY**; nothing authorized | — | — |
| G7 Rollout | **N/A for port**; OPTIMIZE rollback is R0 (remove one JSON field) | — | — |

### Baseline (measured)

**Interpreter startup**, fresh process, n=30 after 2 warm-ups, median / p90 ms (REP, `SCRATCH/A-hook-stack/bench.py spec_startup.json`):

| Command | Wall | CPU/run |
|---|---|---|
| `/usr/bin/true` (spawn floor) | 1.8 / 2.0 | 0.8 |
| `/usr/bin/python3 -c pass` (xcrun shim → CLT 3.9.6) | 17.3 / 19.4 | 14.0 |
| CLT 3.9.6 direct | 12.2 / 13.3 | 10.8 |
| framework 3.13 `-c pass` | **19.3 / 21.1** | 17.0 |
| framework 3.13 `-S` | 11.9 / 12.8 | 8.6 |
| framework 3.13 `-I` | 13.4 / 14.2 | 10.3 |

`-X importtime` (REP): `site` costs 6.5 ms in 3.13. Of that, 4.4 ms is `__editable___abeyance_0_1_0_finder`, an editable install of an unrelated package whose `.pth` runs at every framework-Python startup.

**Each hook on a synthetic payload**, n=20 (REP; `spec_hooks.json`). The guard audit was redirected to SCRATCH, `COORD_HOME` was set to SCRATCH, and every coord write path ran in a throwaway git repo in SCRATCH. I confirmed afterwards that `~/.coord`, `~/.gtm-daily/agent-guard` and REPO were untouched. No network hook was run end to end.

| Hook path | Wall med / p90 ms | CPU ms | Notes |
|---|---|---|---|
| guard, Bash, no rule fires | 24.1 / 25.9 | 21.2 | under 3.9: 28.9 / 37.2 |
| guard, nudge fires (audit append) | 23.4 / 24.0 | 21.1 | the append costs nothing measurable |
| drift pre, Bash not gated | 32.5 / 35.0 | 29.0 | import only |
| drift pre, Edit (REPO, no recorded reads) | 50.5 / 52.4 | 43.4 | + `git rev-parse` |
| drift pre, Bash `git commit` (REPO) | 52.3 / 57.7 | 44.6 | branch check **does not run in this repo**: `origin/HEAD` is unset (REP: `git symbolic-ref refs/remotes/origin/HEAD` rc=1). `~/.coord/drift/fired.jsonl` agrees: 94 firings since 2026-10-19, all `session` mode (PO). |
| drift post, Bash with no read paths (REPO) | 32.7 / 33.5 | 28.3 | |
| drift post, Read / `cat` (sandbox, repeat read) | 42.5 / 44.3 | 36.8 | |
| coord session post-tool-use, Read (sandbox, beat skipped) | **104.9 / 120.8** | 95.5 | import alone is 83.6 ms. `httpx` accounts for 44 ms cumulative and is needed only for the 120 s heartbeat. `rich.console` (via `coord.domain.git`) adds 8 ms. |
| memory-index-hook via `sh` wrapper | 27.6 / 29.8 | 24.0 | |
| session-title-hook (SessionStart) | 43.9 / 47.3 | 38.5 | once per session |
| `git rev-parse` on REPO | 9.8 / 10.6 | — | the floor a port keeps |

**Production differential** (PO; `transcript_hook_timing.py` over 1,557 transcript files modified in the last 30 days). A hook that prints output leaves an `attachment` record with its own timestamp. The `tool_result` record is written after all PostToolUse hooks finish. Tools whose only PostToolUse hook is the HTTP one (Agent, SendMessage, WebFetch, WebSearch, Skill, mcp) serve as the control group: their `result − post-HTTP` gap is 0–1 ms, n≈2,700. So the gap on the other tools is the command-hook overhead:

| Tool | PostToolUse command hooks | result − post-HTTP gap p50 / p90 / p99 ms | n |
|---|---|---|---|
| Bash | drift post | **32 / 56 / 95** | 49,477 |
| Read | coord session + drift post | **118 / 474 / 641** | 3,176 |
| Write (sdk-cli entrypoint) | drift post + memory-index | **52 / 55 / 65** | 100 |
| Write / Edit (claude-vscode entrypoint) | same | 1002 / 1004 / 1030 | 4,339 |

- The ~1,000 ms on VS Code Edit/Write is **not hook time**. The same hooks under the CLI entrypoint take 52 ms. This is INF to be the IDE-diagnostics wait. Without the control and the entrypoint split, this 1 s would have been charged to Python.
- Read gaps are bimodal: 2,540 of 3,176 fall in 80–200 ms, and 562 (17.7%) are ≥400 ms. INF: the 120 s coord-plane heartbeat makes the network round trip inside a synchronous hook.
- Pre-phase, measured only on calls where the hook printed something: the guard finishes p50 37 ms (p90 44) after the cc-logger HTTP hook on the same call (n=432). drift pre finishes p50 221 ms (p90 405) after it (n=95). That drift sample is biased toward calls with findings, which do extra git work.
- Local and production agree: drift post on Bash is 33 ms local vs 32 ms production; the Read post path is 105 ms vs 118 ms; the Write post path is 42 ms vs 52 ms.

**Whole tool call**, assistant `tool_use` record → `tool_result`, p50 (PO): Bash 2,148 ms (VS Code) / 631 ms (CLI); Read 149 ms; Write (CLI) 156 ms. So post hooks are **~79% of a median Read's wall time** and ~33% of a median CLI Write. On a median VS Code Bash call, the post hook is ~1.5% (INF; pre-phase share UNK, estimated at a similar size).

**Volume** (PO, `tool_calls`, 29 days with data, 2026-10-11 → 11-09): average per day Bash 1,938 (median 2,162, max 3,980), Read 112, Edit 73, Write 73. All tools: 2,304 per day, max 4,375. Peak minute (Bash/Edit/Write/Read) = 140.

**`duration_ms` cannot measure hooks** (OS, `cc-logger/src/cc_logger/handlers.py:189,206`). It is `EXTRACT(EPOCH FROM (now − started_at))::int * 1000`, i.e. receipt of the pre HTTP hook to receipt of the post HTTP hook, rounded to **whole seconds**. It also includes permission waits and tool execution.

**Derived daily totals** (INF = PO volume × REP per-process cost × the documented parallel execution):

| | Bash | Edit+Write | Read | Total |
|---|---|---|---|---|
| Python processes per day | 3 × 1,938 = 5,814 | 4 × 146 = 584 (+146 `sh`) | 2 × 112 = 224 | **≈ 6,600** |
| CPU per day | ~83 ms × 1,938 ≈ 161 s | ~125 ms × 146 ≈ 18 s | ~132 ms × 112 ≈ 15 s | **≈ 195 s (3.2 CPU-min, ~0.01% of 18 cores)** |
| Critical-path latency per day | (pre ≈ 33–50 + post 32) × 1,938 ≈ 126–159 s | (~50 + ~52) × 146 ≈ 15 s | ~118+ × 112 ≈ 13–20 s | **≈ 2.6–3.2 min/day, spread across all concurrent sessions** |

Peak-minute load: 140 calls × ~85 ms CPU ≈ 12 CPU-s per minute, about 0.2 of one core. Memory: ~21–38 MB max RSS per hook process (REP).

Effectiveness (PO): the guard audit holds 294 verdicts since 2026-10-26 (137 nudge, 156 allow/monitor, 1 block). Rows before 10-26 carry no timestamp. drift reported 94 findings, the last on 2026-11-04. Hook errors in 30 days: 27 `hook_non_blocking_error`, all on the HTTP hook (ECONNRESET / socket hang up), none on command hooks. A failed command hook would exit 0 silently by design, so "none" is a floor.

### Alternatives

| Option | Gain (measured or derived) | Cost / risk | Falsifier |
|---|---|---|---|
| **STAY** | 0 | Read calls keep ~100 ms of hook time (~79% of a median Read) and an 18% tail above 400 ms. The interpreter path is hardcoded. | — |
| **OPTIMIZE (recommended)** | (a) `async: true` on `coord.drift.hook post` and `coord.client.hooks.session post-tool-use`: the post gap should fall to the control's 0–1 ms. Saves ~32 ms per Bash, ~118 ms p50 and the ≥400 ms tail per Read, ~14 ms per Write. **≈ 75–80 s/day** (INF). Async is documented for PostToolUse command hooks (RR). (b) Lazy-import `httpx` (and `rich`) in coord → session hook ~105 → ~60 ms if kept sync (INF from importtime). (c) Run the guard with `-I` (stdlib only): −6 ms. Move the `abeyance` editable install out of the framework site: −4.4 ms on each of ~6,600 spawns per day (~29 CPU-s/day). | (a) changes an ordering contract: drift pre on the next write reads what drift post recorded, and async widens that race. Parallel tool batches already race today (INF). Async hooks have no enforced timeout (RR). A user-settings edit is shared context, so it goes through propose-then-apply. (b) is a change in the coord repo (another owner surface). | Bash p50 gap stays above 5 ms after (a); drift findings per 1k writes fall |
| **ISOLATE** — move guard decisions into the resident cc-logger as an HTTP hook (p50 ~10 ms, PO) | Removes one ~24 ms spawn per Bash. **≈ 0 critical-path gain** while drift pre (33–50 ms) runs in parallel. | Couples the guard to cc-logger uptime (27 HTTP errors in 30 days). The deny rules would fail open on an outage unless `onFailure: block` is set (RR, Claude Code ≥ 2.1.295). | — |
| **PARTIAL PORT** — guard to Go or Rust single binary | CPU −~20 ms per call (~44 CPU-s/day). **Critical path ≈ 0** because drift pre is longer and runs in parallel (INF). | Rule regexes are Python `re`. `slack-agent-guard.py` uses lookahead and backreferences that RE2 (Go) and Rust `regex` lack; Rust `fancy-regex` covers them, Go would need a different engine. `guard_replay.py` imports `engine.rule_fires`, so replay and runtime would drift apart unless the Python matcher is kept. Codex shares the hook. Adds a build artifact for 10 baked images. | A port that does not also move drift pre gains no latency |
| **PARTIAL PORT** — coord hooks to Go/Rust | Drift pre/post ~33–50 → ~12–15 ms (spawn ~2 ms + one 10 ms `git` call; INF, no binary built). Session hook ~105 → ~20 ms + network. **≈ 1.5–2 min/day** if every coord hook moved. | coord is a separate Python package (API client, symbol-level drift via `ast`, which a port must reimplement), owned and tested in its own repo. Most of the same gain is available from OPTIMIZE (a) without a rewrite. | (a) achieves ≥ 80% of this gain |
| **FULL MIGRATION** | ≤ ~3 min/day of distributed latency, ~3 CPU-min/day | Every cost above together. | Rejected |

### Dependency census (edges)

| ID | From → To | Dir | Layer | Contract | Evidence | Severity | Disposition |
|---|---|---|---|---|---|---|---|
| E1 | Claude Code (laptop) → guard, drift, coord session, memory-index | IN | runtime | stdin JSON, stdout `hookSpecificOutput`, exit 2 = block; parallel per event | settings files (OS); docs (RR) | High | preserved |
| E2 | Codex → guard | IN | runtime | same entry point and JSON | `.codex/hooks.json` (OS) | Medium | preserved / UNK runtime |
| E3 | Fly `claude -p` jobs → guard (8 images `COPY .claude/`, bullseye has its own `settings.json`) | IN | ops | the `on_fly()` branch skips laptop rules | Dockerfiles, `pretooluse-guard.py` (OS); whether loaded, and its cost, UNK | High | **UNKNOWN** |
| E4 | slack-agent / gtm-job-worker → `slack-agent-guard.py` via `GTM_SLACK_AGENT` | IN | security | fail-closed worker guard | `scripts/gtm-job-worker.py:94` (OS) | Critical | out of scope; must not regress |
| E5 | db-reader agent → `validate-readonly.py` (same engine) | IN | security | exit 2 hard block | `.claude/agents/db-reader.md` (OS) | Critical | preserved |
| E6 | `guard_replay.py` / agent-guard-review → `engine.rule_fires` | IN | code | the replay matcher equals the runtime matcher | OS | High | **blocks a non-Python engine** |
| E7 | guard → `~/.gtm-daily/agent-guard/audit.jsonl` (hash chain) ← agent-guard-review, `seat-extract.py`, tests | SHARED | data | chained JSONL format | `audit.py`, git grep (OS) | High | preserved |
| E8 | rules JSON (Python `re` dialect) | SHARED | data | regex semantics | `rules/*.json` (OS) | High | dialect pinned |
| E9 | drift post → repo `.git/objects` (`hash-object -w`) + `~/.coord/drift/*.jsonl` → drift pre, `coord drift report` | SHARED | data/ordering | read recorded before the next write's check | `capture.py` (OS) | High | **ordering contract, judge needed for async** |
| E10 | coord session → `https://coord-plane.fly.dev` (register/heartbeat/close) + `~/.coord/{sessions,beats,reads}` | OUT | network | fail-open, 10 s httpx timeout, 120 s beat throttle | `session.py`, `api.py`, `~/.coord/config.json` url (OS) | Medium | preserved |
| E11 | all coord hooks → framework 3.13 at a fixed path + user-site editable `coord` (+ `abeyance` .pth) | OUT | packaging | interpreter path and site | settings, `pip show coord` (OS/REP) | Medium | credible risk (G0) |
| E12 | memory-index → `scripts/memory_index.py` → `MEMORY.md`/hubs | OUT | data | regenerated index | OS | Medium | preserved |
| E13 | cc-logger HTTP hook runs in parallel on the same events | SHARED | runtime | 5 s timeout, `{"continue":true}` | settings (OS); attachments (PO) | — | component B |
| E14 | coord hooks fire in every repo on this laptop (user scope) | IN | runtime | — | `~/.claude/settings.json` (OS) | Medium | other repos' callers UNK |
| E15 | other machines/agents running coord hooks | IN | runtime | — | UNK | — | UNKNOWN |

### Judge sketch

- **Guard (exists):** `tests/hooks/test_guard.py` FixtureReplay drives entry scripts at the process boundary, so it can judge any implementation. Extend it before any port with: (1) a frozen corpus of real `tool_input`s from `tool_calls` (no PII) with expected verdicts captured from the incumbent; (2) a regex-dialect fixture set covering lookaround and backreferences from `slack-agent-guard.py`; (3) more precedence and `unless` cases, since those mutations were each caught by only one test.
- **Async drift (needed for OPTIMIZE):** a sandbox-repo harness that sends post(Read A) and then, after a delay of 0 / 5 / 50 ms, pre(Edit B, where B depends on A after a concurrent change to A), and asserts whether the finding fires. Seeded break: drop the read record, which must make the judge fail. Equivalence: findings identical for gaps ≥ the observed p01 of the inter-call gap. Measure that gap from transcripts first.

### Smallest pilot (not run; needs Kai's approval)

Add `"async": true` to the two coord PostToolUse hooks in `~/.claude/settings.json` for 7 days. Leave the guard, drift pre and memory-index synchronous.
- **Predeclared pass:** Bash `result − post-HTTP` p50 ≤ 5 ms and Read p50 ≤ 10 ms, measured with the same transcript script; drift findings per 1,000 Edit/Write calls not below the prior 7 days beyond Poisson noise; no new hook errors.
- **Abort:** any missed finding shown by the race judge at a delay ≥ the observed p01 inter-call gap.
- **Rollback:** R0, remove the field.
- **Cost:** about one hour, plus the judge.

### Revisit triggers

- A fourth synchronous Python hook per Bash call, or pre-phase p50 (from guard/drift attachments) > 100 ms.
- Tool volume ×3.
- Guard cost measured inside Fly `claude -p` exceeds 10% of job time.
- The framework 3.13 install or the user-site coord install changes.
- Claude Code stops running hooks in parallel.
- The guard needs fail-closed behaviour (`onFailure: block`) on a hot path, where interpreter start failures would then block work.

---

## Part 2 — Blank-slate fit

If this stack were built today for how it runs (~2,300 tool calls/day, peaks of 140/min, every call paying for its hooks before or after the tool runs, logic that is regex matching plus a few `git` calls plus a JSON reply):

1. **Decision hooks on PreToolUse** (guard, drift pre): a **compiled single binary** is the textbook fit for one process per call. Python's floor here is 19 ms per spawn (REP) against a 1.8 ms spawn floor; a Go or Rust binary would start in ~2–5 ms (INF, not built). **Rust** fits better than Go only because the rule language uses Python-style lookaround and backreferences (`fancy-regex`), which Go's RE2 cannot express. Equally good, and language-neutral: send the decision to an **already-resident local daemon** over the HTTP hook type (~10 ms p50, PO), provided its failure policy is explicit.
2. **Recording hooks on PostToolUse** (drift post, coord session, memory-index): the right design is **not synchronous at all**. Use `async: true` or the resident daemon. Once these are off the critical path, Python is fine for them. Language choice matters less here than the execution model.
3. **Packaging:** a binary would also remove the fixed interpreter-path and user-site dependency (E11), which is a real non-performance argument.

**Difference from the gate:** the gate concludes OPTIMIZE in Python; the blank-slate answer is a binary or daemon for the pre-hook path and async recorders. The gate **correctly priced the switching cost**:
- Porting the guard alone gives ≈ 0 critical-path gain while drift pre stays in Python, because hooks run in parallel.
- The rule DSL is Python `re`, shared with the replay tool and the fail-closed worker guard.
- coord is a separate package with symbol-level `ast` analysis.
- The whole prize is ~3 min/day of distributed latency and ~3 CPU-min/day.

But the gate **could not express the main fit question.** The largest measured win (async recorders, ~75–80 s/day and the removal of the Read network tail) is neither a language change nor a code optimization. It is a change of execution model done in configuration. I had to file it under OPTIMIZE by analogy. The framework's options list names "move work to a process/queue" under ISOLATE, which comes close but assumes code changes behind a contract.

---

## Part 3 — Framework friction log

**G0.** It helped by forcing "is there a dated pain?". There is none, and saying so early kept the analysis honest. It was ambiguous in three ways:
- For a single-owner personal system, the owner, SLO, deadline and consumer fields are mostly "Kai / none / none". The framework does not say whether "no SLO" counts as failing the frame or passing it.
- The early-exit STAY rule is qualitative: "no costly risk". There is no materiality field (absolute cost per day, per user operation), so I had to invent one: ~3 min/day, ~0.01% CPU.
- Credible non-performance risks (the hardcoded interpreter path) have nowhere to go except prose.

**G1.** It helped by pushing for a measured baseline. Without that push I would not have found that production differs from intuition: Read is 79% hook time, and Bash is only ~1.5–3%. It was silent on two things that decided the answer:
1. **Attribution.** The obvious production metric (`duration_ms`) is second-quantized and does not isolate hooks. The only valid production measurement was a differential against a control group (HTTP-only tools). Without the control and the entrypoint split, the framework's process would have accepted "Edit/Write hooks cost ~1 s", which is wrong by 20x. G1 lists metrics but never requires showing that a metric isolates the component.
2. **Topology.** Parallel versus serial execution changes the economics: critical path = max, not sum. That is why porting the guard alone is worthless. G1 has no field for "how does this component's cost combine with its neighbours'?"

The required metrics (p95/p99, throughput, RSS, cost per useful task) were partly disproportionate here: throughput and RSS are irrelevant for ~25 ms processes.

**G2.** It helped: forcing STAY and OPTIMIZE rows produced the async and lazy-import options with derived gains. It was ambiguous in two ways:
- The templates frame alternatives as languages, so there is no row for execution-model or configuration changes (sync→async, process-per-call→resident, parallel→merged).
- The economics formula wants monetized savings. Here the honest unit is seconds of distributed latency per day, and the formula has no guidance for "latency spread over concurrent sessions" against "latency on one user's critical path".

**G3.** It helped the most of any gate. Census by layer found the deciding edges:
- the Python-`re` dialect shared with `guard_replay.py` and the fail-closed slack guard (lookahead and backreferences);
- Codex sharing the entry point;
- coord hooks firing in every repo;
- an ordering contract (E9) between two hooks of the same tool, which an async change would weaken.

It was silent on two layers:
- **embedded-language semantics** (regex dialects, rule DSLs) as a dependency layer, which DEPENDENCIES.md does not list;
- **multi-owner stacks**: three code surfaces (this repo, the coord repo, cc-logger), two interpreters, two settings scopes. The templates assume one component, one source and one target language. I had to give per-member dispositions by hand.

**G4.** It helped. "Judge must detect seeded breaks" was cheap to apply: four mutations in a scratch copy, all detected, two by only one test each. That is a concrete finding. It was silent on one point: the framework says an unchanged implementation needs no judge, but says nothing about an **in-language OPTIMIZE that changes ordering or timing semantics** (async). That change needs a judge as much as a port does. I had to invent that rule.

**G5.** It was ambiguous. "Representative of the pain" assumes a pain exists. Here the pilot is a one-field configuration change with R0 rollback, and the template's required fields (CI time, build/publish, cross-language overhead) are disproportionate.

**G6/G7.** "Migration readiness" is defined only for migrations. For an OPTIMIZE verdict it is unclear whether readiness should describe the port (BLOCKED) or the recommended action (ASSESSABLE). I reported both. The G7 machinery (canary, expand/contract) is N/A for a settings toggle, and the framework has no short path for that case.

**Anything that would have produced a wrong verdict.**
- Following the template mechanically with `duration_ms` as the latency source would have shown no hook cost at all (1 s quantization).
- Using raw transcript Edit/Write timings without a control would have shown ~1 s of hook cost.
- Evaluating the guard in isolation would have recommended a Go/Rust guard (a ~20 ms win per call on paper) that saves nothing on the critical path because hooks run in parallel.

The framework guards against none of these three. A Go-curious reader of a "PARTIAL PORT: guard is 12x slower than a binary" table would have approved a useless port.

**Silent-success observation the framework had no slot for:** drift's branch-mode check has never fired in this repo because `origin/HEAD` is unset, and all 94 firings were session mode. The incumbent is partly not doing its job, and that is invisible because the hooks fail open. No gate asks "is the component doing what it claims?"

### Proposed changes, ranked by impact

1. **G1 attribution rule (new required field):** "For each baseline metric, state how it isolates this component: control group, subtraction, or direct instrumentation. State its resolution. A metric whose resolution is coarser than the effect being measured is UNKNOWN, not zero." This would have caught both the `duration_ms` problem and the 1 s VS Code artifact.
2. **G1/G2 composition field:** "How does this component's cost combine with co-scheduled components (parallel → max, serial → sum, shared resource)? Compute the critical-path gain of each option, not its local speedup." Add a rule: an option whose local gain is masked by a parallel sibling has a critical-path gain of 0.
3. **New alternative class EXECUTION MODEL / RECONFIGURE** (sync↔async, per-call process↔resident daemon, merge or split hooks, config-only), with its own rollback class (R0-config). Add it as a row in `templates/ASSESSMENT.md`.
4. **Materiality threshold in G0:** required fields "absolute cost per day / per user operation" and "threshold below which language change is not evaluated beyond G2", e.g. if total recoverable cost is below one engineer-hour per quarter, stop at STAY/OPTIMIZE.
5. **G4 scope rule:** "Any change that alters ordering, timing, concurrency, or failure behaviour of an observable contract needs a judge, whether or not the language changes."
6. **DEPENDENCIES.md new layer, embedded-language semantics:** regex dialect, template or rule DSLs, number and date formatting. Each entry records who else evaluates the same expressions (replay tools, other runtimes) and which target engines lack which features.
7. **Stack mode:** let one assessment cover N members with per-member verdicts and a shared composition section (proposal 2). Today the framework assumes one source and one target language.
8. **Effectiveness check in G1:** "Show the incumbent does what it claims: firings, blocks, findings over the window. Fail-open components need positive evidence of liveness." This makes silent success visible.
9. **Readiness scoped to the recommended action:** report `action_readiness` alongside `migration_readiness`.
10. **Proportionality table for G5/G7:** pilot and rollout fields required by rollback class. R0-config needs before/after metric, abort signal and revert step only.
