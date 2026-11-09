# B-cc-logger — Portability Gate field assessment

**Component:** cc-logger, the always-on Claude Code HTTP hook receiver (FastAPI + uvicorn + psycopg 3) on `127.0.0.1:8787`, writing to the Neon telemetry warehouse.
**Date:** 2026-11-09. **Assessor:** sub-agent, read-only.
**Pinned source:** `REPO/cc-logger` is its own git repo (ignored by the parent, `.gitignore:109`), HEAD `b9037c8` (2026-10-19), working tree clean. Parent repo HEAD `9190c0d0`.
**Running version:** launchd job `com.kaikarlstrom.cclogger`, process 1572 (child of `uv run`, pid 1571), started 2026-10-28 12:12:33, uptime 11 d 23 h. Running code = `b9037c8` (INFERRED: no commits after 2026-10-19, process started after). Runtime: uv-managed CPython 3.11.15, fastapi 0.136.1, uvicorn 0.47.0, starlette 1.0.0, psycopg 3.3.4, pydantic 2.13.4 (OBSERVED SOURCE, `.venv/.../METADATA`).
**Other live instances of the same code:** Fly app `kai-gtm-recorder` (iad, shared-cpu-1x 256 MB, started, 1/1 checks) pinned to `CC_LOGGER_REF=1c581cb` (2026-08-26), an older commit (`deploy/recorder-fly/Dockerfile:16`); engineers' laptops (REPORTED, memory `engineer-legacy-cleanup-kit.md`: one engineer never installed it; engineers' copies lack `agent_invocations.token_source`); and a forked copy inside `~/callusguard` (`callus record`).

Evidence grades: OBSERVED SOURCE / REPORTED RESULT / REPRODUCED / PRODUCTION OBSERVED / INFERRED / UNKNOWN. Hostnames, DSNs and lead data are omitted.

---

## Part 1 — Assessment

### Recommendation

- **Current action: OPTIMIZE (design change inside Python).** The receiver's hot path is fast and cheap. The defects are in the write path: one serial worker, one connection, one database round trip per row over a ~124 ms WAN link, an in-memory queue with no spill, a 60 s per-event cap that the transcript ingest regularly hits, and drop/failure counters that nothing reads. None of these is caused by Python, and a port that kept the design would reproduce them.
- **Migration readiness: BLOCKED.** No language-attributable pain (G1), no independent judge (G4), no pilot (G5). This is not a "we could not measure" block: the measurements below were taken and they point away from a language change.
- **Confidence: MEDIUM-HIGH** on the diagnosis (multiple independent measurements agree); MEDIUM on the size of the fix (pilot not run).

### Exit status 3 — cause (resolved question)

`launchctl print` shows `runs = 2`, `last exit code = 3`, current state running (PRODUCTION OBSERVED). uvicorn defines `STARTUP_FAILURE = 3` and calls `sys.exit(STARTUP_FAILURE)` when lifespan startup fails (`.venv/.../uvicorn/main.py:43,628`, OBSERVED SOURCE). The lifespan in `app.py:76` calls `db.get_pool()`, which opens the Neon connection eagerly. The err log shows, immediately before the current process (pid 1572) started, pid 1239 failing with `psycopg.OperationalError: failed to resolve host '<neon direct endpoint>'` and `Application startup failed. Exiting.` (PRODUCTION OBSERVED, `~/Library/Logs/cc-logger.err.log` lines 1842056–1842081). The same sequence appears at the previous boot (pids 1460 → 1567). Low pids indicate login/boot time; DNS was not ready yet; launchd restarted the job after `ThrottleInterval` 10 s and the second attempt succeeded.

So exit 3 is a **stale, benign-looking boot race** — but it shows a design choice worth fixing: a component whose job is to buffer events refuses to start without its database. Across the log's history there are 20 `Application startup failed` lines and 15 `address already in use` bind failures (PRODUCTION OBSERVED, grep counts). During each gap, hooks fail and Claude Code continues (REPORTED, `cc-logger/docs/HOOKS.md` "Disabling capture"), so events in the gap are lost without a count anywhere.

### Gate ledger

| Gate | Status | Evidence |
|---|---|---|
| G0 Scope | PASS | Local always-on sidecar; single owner (Kai); consumers enumerated in G3. Pain is documented and dated, but it is **data loss and lag**, not speed (see baseline). |
| G1 Baseline | PASS for the incumbent (measured); N/A for candidates | RSS/CPU sampled, GET timings REPRODUCED, warehouse rates and lag PRODUCTION OBSERVED against an independent source (local transcripts). |
| G2 Alternatives | PASS | Five options compared below; OPTIMIZE dominates. |
| G3 Dependency census | PARTIAL | In-repo + `~/runtune`, `~/coord`, `~/callusguard` searched; Fly recorder inspected. Engineers' installs and the producer of `TranscriptUpload` are UNKNOWN. Shared schema across three live versions. |
| G4 Independent judge | BLOCK (for any port) / sketch below | Existing pytest suite imports internals (`tests/harness.py`), not a language-neutral boundary. No fault-injection or loss-accounting tests. |
| G5 Pilot | NOT RUN | Proposed below (batch transcript ingest). |
| G6 Decision | Recommendation only | No approval sought or implied. |
| G7 Rollout | N/A | Nothing to roll out. Rollback class for the proposed OPTIMIZE: R0/R1 (code change; one additive table). |

### Baseline (measured)

| Metric | Observed | Method | Grade |
|---|---|---|---|
| Hot-path HTTP latency (FastAPI stack, no DB) | p50 0.59 ms, p90 0.68 ms, max 21.2 ms (n=25) | `curl -w %{time_total}` on `GET /openapi.json` ×25 | REPRODUCED |
| `/hook` latency seen by Claude Code | UNKNOWN; handler only parses JSON and `put_nowait` (`app.py:118–126`), so INFERRED ≈ the row above unless the event loop is blocked | POST forbidden by brief | INFERRED |
| Hook errors Claude Code recorded (Stop hook) | Transcripts modified in the last 30 days hold ≥3,611 `stop_hook_summary` records for the cc-logger URL with `hookErrors: []` and 2 with `"socket hang up"`; no timeout errors seen. The grep was coarse (records grouped by their first 280 characters), so treat these as lower bounds. Only Stop is summarised this way; Pre/PostToolUse hook errors were not counted. | `grep` over `~/.claude/projects/**/*.jsonl`, `-mtime -30` | PRODUCTION OBSERVED (lower bound) |
| Worst sync event-loop block | 398 ms (`_iter_text_blocks`) + 385 ms (`scan_transcript_stats`) on the largest local transcript (144.8 MB, 6,948 text blocks); 2 MB file: 4.4 ms | `.venv/bin/python`, `time.perf_counter`, read-only | REPRODUCED |
| DB round trip (`/healthz` = `SELECT 1` on the shared connection) | p50 124 ms, p90 267 ms, max 395 ms (n=25) | `curl` ×25 | REPRODUCED |
| RSS / footprint | python 33.7 MB RSS (stable over 6 samples, 25 s), `uv` wrapper 5.0 MB; `footprint` 54 MB | `ps -o rss`, `footprint -p 1572` | PRODUCTION OBSERVED |
| CPU | 23 min 05 s cumulative over 11 d 23 h ≈ 0.13 % average; samples 0.0–0.6 % | `ps -o time,%cpu` | PRODUCTION OBSERVED |
| Startup (import only) | 0.14 s median (n=10); `fastapi` import 72 ms of 113 ms | `/usr/bin/time`, `-X importtime` | REPRODUCED |
| Events processed / failed, current lifetime | 50,043 processed, 142 failed (≈4,170/day); queue depth 0 | `/healthz` counters | PRODUCTION OBSERVED |
| Captured tool calls / day (30 d) | median 2,476, max 4,375, 66,723 total (29 days with rows) | SQL on `tool_calls`, `source IS NULL` | PRODUCTION OBSERVED |
| Arrival rate (independent of the worker) | per active minute p50 4, p99 35, max 94 tool uses (≈188 Pre+Post hook events) | transcript `tool_use` timestamps, 338 files, last 10 days | PRODUCTION OBSERVED |
| Worker output rate | max 145 rows/min, max 5 rows/s | SQL on `started_at` (worker-assigned, so this is the **cap**, not the load) | PRODUCTION OBSERVED |
| **Write lag** (transcript `tool_use` time → `tool_calls.started_at`) | n=20,570: p50 0.17 s, p90 7.2 s, **p99 497 s**, max 1,621 s; 14.5 % > 1 s, 472 (2.3 %) > 60 s, 261 > 300 s | `scratchpad/b/lag.py` (read-only join) | PRODUCTION OBSERVED |
| **Missing tool-call rows** | 119 of 20,689 transcript tool uses (0.58 %) have no row; a few of today's may still be queued | same script | PRODUCTION OBSERVED |
| **Narration coverage** (`messages` vs transcript text blocks, 300 largest transcripts) | ≤400 blocks: 81.9 %; 401–1,000: 52.9 %; >1,000: **7.5 %** (e.g. 6,948 blocks → 204 rows) | venv parse + SQL | PRODUCTION OBSERVED |
| Stop/SessionEnd ingests killed by the 60 s cap, current lifetime | 135 `Stop` + 1 `SessionEnd` `TimeoutError` (≈136 min of serial worker time blocked) | err log since pid 1572 | PRODUCTION OBSERVED |
| Token totals stale on long sessions | 2 of 5 finished large sessions under-counted by 0.7 % and 6.2 % vs transcript | `scan_transcript_stats` vs `agent_invocations` | PRODUCTION OBSERVED |
| Lifetime drops at the receiver | 189,939 `503 queue full` of 872,615 HTTP requests (21.8 %) since 2026-05-13; 181,577 of them in one process lifetime during a DNS/network outage | `cc-logger.out.log` status counts; per-lifetime split of err log | PRODUCTION OBSERVED |
| DiskFull incident | 35,926 `DiskFull` tracebacks in one lifetime (memory reported 32,811 as of 2026-09-11; drops continued until the 2026-09-16 migration) | err log; `cc-logger-db-full.md` | PRODUCTION OBSERVED / REPORTED |
| `duration_ms` resolution | 0 of 256,462 live rows have a sub-second part. `EXTRACT(EPOCH …)::int * 1000` casts to whole seconds before multiplying (`handlers.py` post-tool-use) | SQL + source | PRODUCTION OBSERVED + OBSERVED SOURCE |
| `received_at - started_at` | p50 7 µs, max 24 ms: both are set by the worker in the same INSERT, so this column cannot show lag. `docs/TROUBLESHOOTING.md` tells operators to use it to diagnose a slow DB | SQL + source | PRODUCTION OBSERVED |
| Warehouse size | 1,592 MB (paid tier; limit not checked) | `pg_database_size` | PRODUCTION OBSERVED |
| Failure visibility | `/healthz` `failed` excludes queue-full drops (`app.py` QueueFull path does not increment). No probe of the laptop instance found in `morning-digest.py`, `config/heartbeats.json` or a repo-wide grep for `8787/healthz` (only the Fly recorder has a heartbeat). Err log has no timestamps and is 134 MB unrotated, so incidents cannot be dated. | source + grep | OBSERVED SOURCE (not-found ≠ absent) |

**Where the time goes (INFERRED from the REPRODUCED 124 ms RTT and the source):** a root-level `PreToolUse` costs 3 statements (`sessions` upsert, root `agent_invocations` upsert, `tool_calls` insert), a `PostToolUse` 1, so a captured tool call costs ≈4 round trips ≈ 0.5 s of single-worker time → ≈120–160 tool calls/min capacity, which matches the observed 145 rows/min ceiling. A `Stop` re-reads the whole transcript and issues one `INSERT … ON CONFLICT DO NOTHING` per text block, already-stored blocks included; at 124 ms per block the 60 s cap is reached at ≈480 blocks, the remaining blocks are never reached, and the token/model update after the loop never runs. Each such Stop then blocks every other event for 60 s. This explains the p99 lag, the narration coverage curve (sessions stall at 200–460 stored blocks), and the stale token totals. CPU is not a factor (0.13 %).

### Alternatives

| Option | Expected benefit (evidence) | Cost / risk | How to falsify |
|---|---|---|---|
| STAY | None; known loss continues (0.58 % rows, 7.5 % narration on long sessions, p99 lag 8 min) | Zero build; RunTune, agent-guard-review and knowledge-effect keep reading incomplete data | — |
| **OPTIMIZE in Python (recommended)** | (1) Incremental transcript ingest: store per-file byte offset; insert new blocks in one batch (psycopg pipeline mode / `executemany` / multi-row VALUES). (2) Drain the event queue in batches inside one transaction. (3) Separate the transcript ingest from the event queue (second task + connection) so a slow Stop cannot stall tool-call rows. (4) Lazy DB connect so startup never exits 3. (5) Count queue-full drops on `/healthz`; log with timestamps; rotate logs. (6) Fix `duration_ms` to ms; set a true receive time in `/hook`. (7) Laptop `/healthz` + warehouse size into `attention.enqueue()`. | Days, not weeks; one additive table/column (R1); all consumers unchanged except `duration_ms` precision (versioned note) | Pilot below: 6,948-block ingest must complete and match row-for-row |
| ISOLATE | (a) Local durable spool (SQLite WAL or JSONL) written in `/hook`, shipped to Neon by a batch shipper — removes WAN and outages from the loss path. (b) Drop hook-time ingest of transcripts and ingest them on a timer, as `codex-logger` already does every 300 s. | Moderate; new state on disk; recorder on Fly needs its own answer (transcripts are remote there) | Fault-injection judge: DB down 30 min → zero loss after recovery |
| PARTIAL PORT — Go (or Rust) receiver + spool, Python ingest kept | Single static binary, no `uv run`/venv at boot, footprint likely ~10–20 MB (INFERRED, not measured), easier install on engineers' laptops (the one REPORTED distribution pain) | Two languages for one small tool; the shared schema/redaction rules duplicated; callusguard/RunTune ecosystem is Python; gains only RSS and packaging, none of the measured defects unless the redesign is also done | Measure engineer install failures; compare footprint on identical spool design |
| PARTIAL PORT — TypeScript/Node | Same runtime as Claude Code; no measured benefit | Same dual-stack cost | — |
| FULL MIGRATION | None measured | Rewrites redaction, linking, transcript parsing (≈2,600 LOC), tests, three deployments | Rejected |

Net value (qualitative, no invented ROI): the OPTIMIZE items address every measured defect at the lowest cost; a port addresses none of them by itself.

### Dependency census (edges)

| ID | From → To | Dir | Layer | Contract | Evidence | Severity |
|---|---|---|---|---|---|---|
| E1 | Claude Code (every laptop session) → `POST /hook` | IN | interface | 13 HTTP hook entries in `~/.claude/settings.json` (SessionStart, UserPromptSubmit, Pre/Post/PostFailure for 11 tools + `mcp__.*`, SubagentStart/Stop, Stop, SessionEnd), `timeout: 5`; response body `{"continue": true}`; 503 on queue full | settings.json (OBSERVED SOURCE) | High: in the path of every captured tool call |
| E2 | `peer-address-hook.py` (SessionStart command hook, `/usr/bin/python3`) → `/hook` | IN | interface | Synthetic `PeerAddress` event; `urlopen(timeout=2)`, errors swallowed, exit 0 | `scripts/peer-address-hook.py:54–63` | Medium |
| E3 | `ship-transcript.py` (remote machines) → `/hook` `TranscriptUpload` | IN | interface | Writes files under a mirror of `~/.claude/projects`, 64 MB cap | `handlers.py`; no caller found in REPO | UNKNOWN producer |
| E4 | launchd `com.kaikarlstrom.cclogger` → `uv run … cc-logger serve` | IN | ops | KeepAlive, ThrottleInterval 10, logs to `~/Library/Logs/cc-logger.{out,err}.log` | plist | Medium |
| E5 | cc-logger → Neon telemetry warehouse | OUT | data | Tables `sessions`, `agent_invocations`, `tool_calls`, `artifacts`, `messages`, `peer_messages`, `peer_notices`, `session_peer_addresses`, `workflow_runs`; `vw_*` views; schema owned by `migrations/001–006` | migrations; `.env` host == repo `NEON_TELEMETRY_URL` host (checked by comparison, not printed) | Critical (shared schema) |
| E6 | cc-logger → local transcripts `~/.claude/projects/**` | OUT | data | JSONL format owned by Claude Code, not versioned | `transcripts.py` | High (external format) |
| E7 | `cc-logger/.env` (`NEON_CC_LOGGER_URL`, legacy name) | OUT | secrets | Second copy of the warehouse DSN beside the repo `.env` | `.env` key names | Medium (drift) |
| E8 | Fly `kai-gtm-recorder` (commit `1c581cb`) → same tables | SHARED | data/ops | Second writer, older schema expectations; senders gtm-slack-agent, gtm-bullseye via `curl … || true`, 3 s cap | `deploy/recorder-fly/*` | High (version skew) |
| E9 | Engineers' cc-logger installs → team telemetry project (per-engineer schema) | SHARED | data/people | Unqualified table names + pinned `search_path` | `scripts/provision-team-telemetry.py`; memory (REPORTED) | UNKNOWN count/versions |
| E10 | codex-logger, `openrouter-activity-sync.py` → same database | SHARED | data | Different tables, same project and size budget | CLAUDE.md "Telemetry warehouse" | Medium |
| E11–E19 | Readers: `scripts/agent-guard-review-gather.py`, `scripts/guard_replay.py`, `scripts/knowledge-effect.py`, `scripts/dial-browser-queue.py`, `.claude/skills/self-review/review.py` (+ `.agents` mirror), `deploy/abeyance-ops/ops_history.py` (on Fly), `scripts/runtune-weekly.py` / `runtune-handoff.py` → `~/runtune/runtune/sources/claude.py`, `~/coord/research/replay/gather.py`, cc-logger's own CLI + `queries/*.sql` | IN (data) | data | Column names, `status` values, `duration_ms` semantics, `started_at` meaning | git grep (static floor) | High: a `duration_ms` or `started_at` semantic change reaches all of them |
| E20 | Forked copy in `~/callusguard` | SHARED | code | Diverging implementation of the same recorder | directory listing | Medium (drift) |

Unknowns that would block a port (not the OPTIMIZE): number and versions of engineer installs (E9); the `TranscriptUpload` producer (E3); whether any reader depends on `duration_ms` being whole seconds.

### Judge sketch (language-neutral)

Boundary: `POST /hook` + the resulting table contents in an **isolated local Postgres** (never Neon), with a latency-injecting proxy set to 124 ms.

- Fixtures: event streams synthesized from real local transcripts (sanitized, no lead data), including one 6,948-block session, a 20-way parallel sub-agent fan-out, failures, orphans, and malformed payloads (the log shows 30 real `parse failed: PreToolUse`).
- Canonical comparison: rows of each table sorted by key, timestamps dropped or bucketed, JSONB canonicalized; redaction output byte-exact.
- Invariants: (1) **loss accounting** — every accepted request is either persisted or counted in a visible drop counter; (2) `/hook` p99 < 50 ms during a 10,000-event burst; (3) a 7,000-block transcript ingests completely; (4) DB unreachable at start → service starts and recovers; (5) DB down 30 min → no silent loss; (6) DiskFull → counter and alert, not only a log line; (7) restart mid-queue → declared behaviour (spooled or counted).
- Negative variants the judge must fail: the current per-row ingest under 124 ms latency (fails 3); the current QueueFull path (fails 1); eager connect at startup (fails 4).

### Smallest pilot

Batch + incremental transcript ingest only (no protocol change, no new language). Workload: the 6,948-block transcript and the 30-day event mix replayed against a local Postgres with 124 ms injected latency. INFERRED incumbent: ≈6,948 × 124 ms ≈ 14 min (killed at 60 s). Pre-declared pass: full ingest < 10 s, row-for-row identical `messages`, token totals equal `scan_transcript_stats`, no change to any reader query. Effort cap: 1 day. Rollback R0 (code) / R1 if an offsets table is added (additive).

### Revisit triggers

- Engineer installs need to be a one-file download (repeat install failures, Windows support) → evaluate a Go receiver against the same spool design.
- After OPTIMIZE, RSS > 200 MB or CPU > 5 % sustained, or `/hook` p99 > 50 ms measured.
- Claude Code changes HTTP hooks to fire-and-forget or adds a native OTLP exporter (the receiver might not be needed).
- Warehouse growth approaches the plan limit (1,592 MB today; no size check exists).

---

## Part 2 — Blank-slate fit

The production workload is: one user per machine, ≈4,000 events/day, peaks of ≈3 hook events per second, a database 124 ms away across the Atlantic, a hard requirement not to slow a tool call, and an implicit requirement not to lose events without saying so. CPU is 0.13 % and HTTP handling takes under 1 ms (REPRODUCED). Nothing in this workload needs a fast language.

Built today, the right **design** is: a receiver that appends each event to a local durable log and returns; a shipper that sends batches to Postgres; transcript ingest run incrementally from a file offset (or on a timer, as codex-logger does). The right **language** is whichever is already used for the parsing and the readers, which is Python. Go is the one credible alternative, and only for the receiver: a single static binary would remove the `uv run`/venv dependency at login (the process that exits 3 is the one that has to resolve the venv and connect before listening), cut the footprint (INFERRED, not measured), and simplify installs on engineers' machines, where one engineer never got it installed and others run an older schema (REPORTED). That benefit is about distribution, not speed.

This differs from the gate's verdict only in emphasis. The gate says OPTIMIZE in Python; the blank-slate answer says "spool + batch design; Python acceptable; Go optional for distribution." The gate priced switching cost correctly: the transcript parser, redaction rules, linking logic, tests and three deployments are Python, and a port would double them for a packaging gain. Where the gate fell short is that it frames the choice as a language question, so the main finding — the design is wrong in any language — has no named verdict and had to be expressed as OPTIMIZE.

---

## Part 3 — Framework friction log

**G0 (frame).** Helped: "a correctness problem" is listed as a valid pain, so reliability work is admissible. Hurt: the early-exit STAY rule ("incumbent meets current requirements") would have fired on first look. `/healthz` says `ok: true`, `failed: 142` of 50,043, CPU 0.13 %, HTTP 0.6 ms. Only a comparison against an independent record (the local transcripts) showed 0.58 % missing rows, 7.5 % narration coverage on long sessions and an 8-minute p99 lag. The framework gives no instruction to check a component's self-reported health against an outside source before taking the early exit. The 2026-11-07 runs all landed STAY; for this component that would have been wrong.

**G1 (baseline).** Helped: the evidence grades worked well and forced the DiskFull count discrepancy (35,926 observed vs 32,811 reported) to be stated rather than reconciled by guess. Hurt: (a) the baseline table is speed-shaped — latency, throughput, CPU, RSS, startup — with one "success/error/recovery" row. The defects here are loss rate, completeness, freshness lag and time-to-detect; I had to invent rows for all four. (b) The framework does not warn that a component's own telemetry can be self-referential. `started_at` is assigned by the worker, so "peak events per minute" from the warehouse measures the worker's ceiling (145/min), not the load, and `received_at - started_at` is always ~0. I would have reported both as load and lag if I had not read the handler first. (c) Logs without timestamps made it impossible to date the largest incident (181,577 drops); the framework has no guidance on evidence quality of logs.

**G2 (alternatives).** Helped: OPTIMIZE explicitly lists batching, fewer round trips and moving work to a queue, and ISOLATE lists moving work to a process/queue, so the right answer was expressible. Ambiguous: there is no verdict for "redesign in place" (same language, different architecture: spool + batch shipper + offline ingest). OPTIMIZE reads like profiling-level tuning; the change proposed here alters failure semantics and needs its own judge, which the framework only requires for language changes. The economics formula is reasonable but I could not fill it with numbers without inventing them; it should say that a qualitative dominance argument is acceptable when one option fixes every measured defect at the lowest cost.

**G3 (census).** Helped: the layers table (data, operations, people) made me look for the Fly recorder, engineer installs and the callusguard fork, which a code-import census would miss. Hurt: the template assumes one component at one version. Here the same code runs as three live writers at different commits (`b9037c8`, `1c581cb`, engineers' unknown) into one shared schema. There is no field for "deployment instances and their versions". The severity scale also lacks a class for "the component's output is the input to the organisation's own measurement and guard loops" (RunTune, agent-guard-review, knowledge-effect): data loss here silently biases other decisions, which is more consequential than its "internal logger" status suggests.

**G4 (judge).** Helped: "test the judge against deliberately broken implementations" mapped directly onto the current defects (the per-row ingest and the silent QueueFull path become the broken variants). Silent: the judge requirements list "behavior under failure" generically. For a fire-and-forget recorder the core invariant is loss accounting — every accepted event is persisted or counted where someone will see it. The framework should name that invariant class. Also, G4 says an unchanged implementation need not commission a judge; but an in-language redesign that changes failure behaviour does need one, and the framework only ties judges to migrations.

**G5 (pilot).** Proportionate here. The pilot is small (one day) and has a clear numeric pass. The framework's pilot template assumes an incumbent vs candidate language; I used it for incumbent vs optimized incumbent, which works because the template already has that column.

**G6/G7.** Fine for a recommendation. G7's rollback classes fit (R0/R1). Nothing to add.

**Does the framework handle a case where the real problem is reliability/silent failure rather than speed?** Partly. It allows it (G0 "correctness problem", risk list "audit correctness"), and its evidence discipline is what surfaced the problem. But every structured artefact — baseline table, pilot table, economics — is built around speed and resource use, the early exit rewards a component that reports itself healthy, and the verdict set has no slot for "fix the design, keep the language." An agent following the templates literally would measure the 0.6 ms hot path, find no CPU or memory pressure, and return STAY.

### Proposed changes, ranked by impact

1. **Ground-truth check before early exit (G0/G1).** New rule: "Before STAY by early exit, compare the component's claimed output with one independent record of the same work (source files, upstream logs, a second system). Record the reconciliation rate. A component whose only evidence of health is its own counters cannot early-exit." Add a field `independent_reconciliation: source | matched | missing | rate`.
2. **Reliability rows in the baseline template.** Add: `Data completeness / loss rate (vs independent source)`, `Freshness lag p50/p99 (end-to-end, not internal)`, `Failure visibility (who is alerted, time to detect)`, `Silent-failure paths found in source`. Split latency into `caller-blocking latency` and `completion latency` for any sidecar, queue or async writer.
3. **Self-reference warning for metrics (G1).** Rule text: "For every timestamp or counter used as evidence, record where it is assigned (client, receiver, worker, database default). A metric assigned downstream of a queue measures the queue's output, not its input."
4. **Verdict `REDESIGN (same language)`** or an `OPTIMIZE` sub-type `design`, with a mandatory judge when failure semantics, ordering or durability change. Tie the G4 requirement to "observable contract change", not to "language change".
5. **Deployment-instance field in the census.** `instances: [{where, version/SHA, writer|reader, owner}]`, plus a severity bump when several versions write one shared schema.
6. **Named invariant class "loss accounting"** in VALIDATION.md for loggers, queues, ETL and webhooks: "every accepted unit is persisted, retried, or counted in an operator-visible counter; a drop path that only logs fails the judge."
7. **Evidence grade `SEARCHED-NOT-FOUND (scope)`** to replace prose like "no probe found", which today has to be written as OBSERVED with a caveat.
8. **Log-quality note in G1:** if logs lack timestamps or rotation, record that as an operational finding and as a limit on incident dating, rather than leaving the incident undated silently.
9. **Allow qualitative dominance in G2 economics** when one option addresses every measured defect at the lowest cost and risk; require numbers only when options trade off.
10. **Tooling:** a small, framework-supplied "reconcile" helper pattern (join component records to an independent source by ID, report missing rate and lag percentiles) would have made the most important measurement here routine instead of improvised (`scratchpad/b/lag.py`).
