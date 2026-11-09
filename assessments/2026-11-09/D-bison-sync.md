# Portability Gate field run — D: Email Bison sync batch (D-bison-sync)

**Assessment ID:** PG-2026-11-09-D · **Date:** 2026-11-09 · **Author:** Claude (sub-agent), read-only
**Repo:** `kai-gtm-agents` @ `9190c0d0` (branch `feat/worker-runtime-fly`, dirty tree; this assessment changed nothing in it)
**Deployed:** Fly app `kai-gtm-emailbison-sync`, release v50, image `deployment-01M6ZCTR8P525F2MNR28QFYRV6` (digest `sha256:40ca244d…`), built from `e7be8651 +dirty` (fly-fleet history). `fly-fleet.py list` verdict: **stale** (807 closure files).
**Evidence scope:** source read end to end; production DB (`sync_log`, `gtm_ops.attention`, `eb_*`, 63 client DBs) via SELECT / EXPLAIN ANALYZE only; Fly `status`/`machine list`/`machine status`/`releases`/`logs --no-tail`; `/proc` reads on the already-running machine; local launchd logs (Jun–Aug); existing test judge run locally against fakes, plus three mutants. **Never called the Bison API; never ran the sync.**

Supporting raw files: `SCRATCH/d-bison/` (fly logs, /proc samples, client freshness, mutants, bench harness).

---

## Part 1 — Assessment

### Recommendation

- **Current action: OPTIMIZE** — and most of the optimization is operational, not code speed. Do not change language for performance.
- **Migration readiness:** cross-ecosystem port (Go / TypeScript / Rust): **BLOCKED — not justified** (no CPU constraint; wait time dominates). In-house consolidation of the bash phases into the existing Python module: **ASSESSABLE** (a language-neutral judge exists and runs; it needs one more sensitivity fix before a pilot). Nothing is approved.
- **Confidence:** MEDIUM. High on what is wrong (multiple production records agree). Low on how much of the wait time is Bison API latency versus connection setup, because that cannot be separated without calling the API.

**Why, in three sentences.** The sync now takes a median of 312 min (p90 380) against 157 min two months ago, and it ran past the 08:45 CET fleet-reconcile deploy on 3 of the last 18 scheduled weekdays. Each of those deploys restarted the machine mid-run and killed the sync, so client DBs, bounce-pause detection and the completeness audit were skipped those days. The process tree uses about 13% of one vCPU over the run, so the time goes to sequential waits (Bison API, a new Neon connection per page, fixed sleeps, 5 s retries on 404s), and a faster language would not change that.

### Component frame (G0)

| Field | Value | Grade |
|---|---|---|
| Entry | crontab `0 7 * * 1-5` (Europe/Berlin) → `cron-run.sh` → `emailbison-sync-run.sh` → `scripts/emailbison-sync-and-fanout.py` (Python orchestrator) → steps: allowlist auto-approve → approval email → `sync-all.sh` (bash, 948 lines, with ~6 inline `python3 -c` programs) → per workspace: campaigns (bash), `build-allowlist.py auto-approve`, `sync_campaign_emails.py` (Python, in-process), leads / replies / sent / steps (bash) → GTMOS allowlist push → retrieval-index refresh (OpenRouter embeddings) → `fanout-to-clients.py` (Python + psql COPY) → `detect-bounce-pauses.py` → `bison-completeness.py` | OBSERVED SOURCE |
| Context | Unattended batch on Fly `shared-cpu-2x`, 1024 MB, iad, wake mode (`run-due.py` starts jobs; `kai-gtm-ops` wakes the machine). Laptop launchd sync disabled (`…plist.disabled-fly-duplicate`). | OBSERVED SOURCE + PRODUCTION OBSERVED |
| Owner | Kai (sole). Last ~10 deploys/overlays by Kai's sessions or the laptop reconcile job (`fly-fleet.py history`). | PRODUCTION OBSERVED |
| Change rate | 22 commits to the component since June; 249 agent tool calls touching its files across 34 sessions in 60 days (36 Edit, 15 Write) — includes this session's reads. | PRODUCTION OBSERVED (git, telemetry) |
| Consumers' implicit SLO | Fanout + bounce detection should finish before the 9:30/9:40 digest (orchestrator comment re 2026-07-22 incident); client DBs fresh daily. No written SLO. | OBSERVED SOURCE (comments); SLO itself UNKNOWN |
| Measurable pain (dated) | (1) Median runtime 157 → 312 min between the 45–75-day and 0–30-day windows. (2) 3 of 18 weekday runs 10-14..11-06 killed mid-run. (3) `fanout-to-clients failed` on all 13 completed runs since 10-16. (4) Same completeness alert (one Five Star campaign, 736/739) every completed run since 10-14. | PRODUCTION OBSERVED |

### G0–G7 gate ledger

| Gate | Status | Evidence | Reopen trigger |
|---|---|---|---|
| G0 Scope | **PASS** | Pain is dated and measured (above). Pain is correctness/operability first, speed second. | Scope widens to the allowlist loop or GTMOS mirror |
| G1 Baseline | **PARTIAL** | Run duration, completion rate, CPU fraction, RSS, spawn rate, DB query times, per-workspace phase times all measured (table below). **UNKNOWN:** Bison per-request latency, Bison rate-limit headroom, Fly→Neon connect cost. These need either an API call (forbidden here) or instrumentation the code does not have (inner-phase stdout goes to `/dev/null`). | Per-request timing logged for one full run |
| G2 Alternatives | **PASS (qualitative + measured levers)** | Table below. Five cheap levers have direct evidence. | Pilot result |
| G3 Dependencies | **PARTIAL** | 129 tracked code files reference `eb_*`; 20 DB views; 63 client DBs; outbound edges enumerated. Bison API contract is undocumented (page size 15, id-desc ordering inferred from tests/memory). Consumers outside the repo (GTMOS, client-platform API users) not enumerated. For an in-house port that keeps the same upsert statements, this is sufficient; for a schema change it is not. | Any change to written columns or upsert semantics |
| G4 Judge | **PARTIAL** | `scripts/tests/test_bison_sync_completeness.py`: fake HTTP Bison + throwaway Postgres, drives the production bash by sourcing it. REPRODUCED: 14/14 pass in 12.7 s. Mutation: pre-fix version (`ae8bf289~1`) fails 6; mutant M1 (ignore active-campaign walk) fails 1; **mutant M2 (cursor written at completion time) survives all 14**. No coverage of 404 cost, kill/restart, fanout, 5xx mid-walk truncation, concurrency. | Judge changes; any new phase |
| G5 Pilot | **NOT RUN** | Proposed below. | — |
| G6 Decision | **RECOMMENDATION ONLY** | OPTIMIZE; no migration authorized; Kai's sign-off required for any change. | — |
| G7 Rollout | **NOT RUN** | Rollback class **R1** for a bash→Python port: same tables, same idempotent `INSERT … ON CONFLICT (id)`; old script restorable by redeploy. Not R0, because a bad port can write wrong rows that the old code then reads as "held". | — |

### Baseline (measured)

| Metric | Value | Method / source | Grade |
|---|---|---|---|
| Run duration, scheduled weekday runs, last 30 d | p50 **312 min**, p90 380, max 388 (n=15 completed) | `sync_log` started→completed, `sync_type='emailbison_incremental'`, hour 5–6 UTC | PRODUCTION OBSERVED |
| Same, 45–75 d ago | p50 **157 min**, p90 187 (n=21) | same query, earlier window | PRODUCTION OBSERVED |
| Same, Jun–Aug (laptop launchd) | ~56 min (sum of per-workspace medians; 34 runs) | `~/Library/Logs/gtm-emailbison-sync.out.log` parse | REPRODUCED (from logs) |
| Step changes in duration | ~155 → ~185–200 min from 09-18 (allowlist became auto-approve: 730 campaigns added in 60 d) → ~280–390 min from 10-14/16 (campaign-feed phase + walk-all fixes) | `sync_log` vs `git log` dates | INFERRED (correlation) |
| Workload size | 1,398 allowlisted campaigns / 57 workspaces; 223 in live statuses; master `eb_sent_emails` 2,162 MB (337,242 rows on 11-05), `eb_leads` 738 MB, `eb_replies` 380 MB | SELECTs | PRODUCTION OBSERVED |
| Completion | 20 scheduled weekdays 10-12..11-06: **15 completed, 3 killed mid-run (10-30, 11-04, 11-06), 2 failed at start (10-12, 10-13, wake-mode cutover)** | `sync_log` rows stuck at `running`; `gtm_ops.attention` | PRODUCTION OBSERVED |
| Cause of the 3 kills | Fly releases v45/v47/v49 at 07:51–07:53 UTC on exactly those days; `fly-fleet.py history` labels them `overlay terminal on MacBook-Pro.local`; launchd `com.kaikarlstrom.gtm-fly-reconcile` runs Mon–Fri 06:30 and **08:45** local; `run-due.py` docstring: a job killed by a deploy restart "is not re-run" | releases + history + plist + source | PRODUCTION OBSERVED (3/3 coincidence) + OBSERVED SOURCE → INFERRED cause, high confidence |
| Feedback loop | The two longest runs (380, 388 min) each follow a killed run; a killed run does not move the cursor, so the next run's window is wider | `sync_log` | INFERRED (n=2) |
| Downstream freshness today | Freshest client `eb_sent_emails.last_synced_at` across all client DBs = 2026-11-05 (4 days) | SELECT on 63 client DBs | PRODUCTION OBSERVED |
| Fanout failures | `fanout-to-clients failed` (exit 1) on 13/13 completed runs since 10-16. 5 client endpoints answer "The endpoint has been disabled" (club-hub, enterprisehealth, mission, nido, simpliworks). The alert detail points to `~/Library/Logs/gtm-emailbison-sync.err.log`, a laptop path not written since July. | attention items; `SELECT 1` per client DB | PRODUCTION OBSERVED; disabled endpoints as the cause is INFERRED |
| CPU | sync-all process tree: utime+stime+cutime+cstime = 2,313 CPU-s over 18,333 s wall = **12.6% of one vCPU**. Machine since boot: 6.5% of 2 vCPUs busy; an 8 s window: 1.4%. loadavg 0.10–0.21. Steal 0.25%. | `/proc/692/stat`, `/proc/stat`, `/proc/loadavg` (CLK_TCK=100 assumed) | PRODUCTION OBSERVED |
| Memory | ~232 MB in use of 987 MB at sample; 30-day peak 313 MB | `/proc/meminfo`; fly.toml comment | PRODUCTION OBSERVED; peak REPORTED |
| Process spawn rate | ~9–10 new PIDs/s during bash phases (PID 11407→14750 in 337 s, including ~3 PIDs per probe ssh call); bash `voluntary_ctxt_switches` 155,982 → roughly **150k child processes per run** | `/proc` | PRODUCTION OBSERVED rate; per-run total INFERRED |
| Per-spawn cost | `python3 -c pass` 17–19 ms; SQL generation for one 15-row page 20–22 ms spawned vs **0.41 ms in-process** (≈98% is interpreter start) | `SCRATCH/d-bison/bench.py`, laptop (M-series), synthetic fixture, n=30/200 | REPRODUCED (laptop; Fly shared-cpu is slower, UNKNOWN by how much) |
| New psql connection vs in-connection query | 757 ms vs 105 ms p50 from the laptop (≈7 round trips per connect). bash path opens one connection per page and per check query. Fly→Neon absolute values UNKNOWN (same region; far lower RTT). | laptop timing, n=12/30 | REPRODUCED (laptop) |
| DB server time per check | `have_leads` 24–56 ms; `stale_leads` 207–994 ms; per-lead sent selection (ws 51) 153–166 ms; `held_count` 0.4–10 ms | `EXPLAIN ANALYZE` on master | REPRODUCED |
| Per-workspace phase times today | campaign-feed (Python, in-process): **1.3–6.5 s per allowlisted campaign even with zero new rows**; bash phases: 1.8–31 s per campaign | fly logs × allowlist counts | PRODUCTION OBSERVED |
| 404 cost | HighPoint: 17 allowlisted campaigns, all 404 in the feed phase; bash phases took 383 s = **22.5 s per dead campaign**. Code: `eb_get_to_file` retries any non-2xx 3 times with 5 s sleeps, in two phases (leads, steps) = 20 s of sleep. Python path treats 404 as final. Fleet-wide count of 404ing allowlisted campaigns UNKNOWN (≥21 in today's partial log; memory reported 26 on 09-07). | source + logs | OBSERVED SOURCE + PRODUCTION OBSERVED |
| API requests per run | ~15k–30k | ~150k spawns ÷ 5–6 processes per page | INFERRED |
| Fixed sleeps | `RATE_DELAY` 0.1 s per request → ~25–50 min per run | from request estimate | INFERRED |
| Bison latency / rate limit | UNKNOWN. Zero "Rate limited (429)" lines in 34 laptop runs — **but that log line goes to stdout, which every sync phase redirects to `/dev/null`**, so the zero is not evidence. Python `fetch()` retries are unlogged. | grep + source | UNKNOWN |
| Infra cost | UNKNOWN (Fly machine ~5–6.5 h/weekday + hourly wake; Neon master compute active the whole run; OpenRouter embeddings per run) | — | UNKNOWN |

**Where the wall time goes (INFERRED from the rows above):** CPU ≈13%; fixed 0.1 s sleeps ≈8–16%; 404 retry sleeps ≥7 min; DB server time on per-campaign checks ≈5–25 min (1,398 × 0.2–1 s for `stale_leads` alone); the remaining ~55–70% is Bison response time plus connection setup, which cannot be split further without per-request timing. **Classification: wait-bound (network and fixed delays), not CPU-bound, not DB-write-bound.** Writes are one transaction per 15-row page and are not the bottleneck at this volume.

### Correctness and operability findings (not language-dependent)

| # | Finding | Grade |
|---|---|---|
| C1 | Fleet reconcile overlay deploy at 08:45 CET kills the sync mid-run (3/18). `heartbeat-check` does report "did not run on schedule" (attention items 10-30, 11-04, 11-06), but the alert does not name the deploy as the cause. | PRODUCTION OBSERVED + INFERRED |
| C2 | `refresh-retrieval-index.sh … || warn "… (non-fatal)"` — `warn()` increments `SQL_ERRORS`, which makes `sync-all.sh` exit 1, which makes the orchestrator skip fanout, bounce-pause detection and the completeness audit. An OpenRouter embeddings outage therefore blocks client DB fanout. Elsewhere the same file deliberately uses `log()` to avoid exactly this. Whether it has fired: UNKNOWN (sync-all failed on 10-12, 10-13; cause not recorded). | OBSERVED SOURCE; impact INFERRED |
| C3 | Silent truncation: in the bash phases an API failure after retries does `break` (stops pagination) and logs to stdout → `/dev/null`; a JSON parse failure of `current_page`/`last_page` reads as page 1 of 1 and stops; a failed `python3 -c` SQL-gen yields no SQL and no warning. The completeness audit (meta.total) backstops leads and campaign-level sends, not sequence steps. | OBSERVED SOURCE |
| C4 | Alert precision: fanout "failed" every day (5 disabled endpoints, most for churned clients per memory `bison-workspace-rename-drift`) and the same one-campaign shortfall every day. A real new fanout failure would look identical to the daily one. | PRODUCTION OBSERVED |
| C5 | Master DSN including password is hard-coded as a default in two tracked files (paths withheld from this repository). Value not reproduced here. | OBSERVED SOURCE |
| C6 | Cursor advances over a run that had SQL errors (`complete_sync_log … "completed"` is called regardless of `SQL_ERRORS`). Per-lead phases partly compensate via "API stats > held rows". | OBSERVED SOURCE |
| C7 | Known data-semantics defect downstream (`HUMAN_REPLY` counts Sent-folder replies, 931/5,258) is a consumer issue, not a sync issue; a port must not "fix" it silently. | REPORTED (memory) |

### Alternatives

| Option | Hypothesized benefit and evidence | Build/verify cost | Ops / dual-stack cost | Risk | How to falsify |
|---|---|---|---|---|---|
| **STAY** | None. Runtime doubled in ~60 days and auto-approve adds ~12 campaigns/day; the run already overlaps the reconcile window. | 0 | Ongoing killed runs, stale client DBs, daily false alerts | Rising | A month of runs finishing before 08:45 CET without changes |
| **OPTIMIZE (ops + in-place)** — (a) reconcile must skip or defer an app with a running job (or move the 08:45 slot); (b) stop retrying 404 in `eb_get_to_file`, and mark deleted campaigns so leads/steps phases skip them; (c) `warn`→`log` for the retrieval refresh; (d) classify disabled/churned client endpoints out of fanout, fix the alert's log pointer, dedupe unchanged completeness alerts; (e) skip finished campaigns (non-live and complete) in leads/steps phases as the feed phase already does; (f) send inner-phase logs to stderr and record per-phase seconds in `sync_log.summary` | (a) removes 3/18 kills directly (PRODUCTION OBSERVED cause). (b) saves ~20 s per dead campaign (HighPoint alone 6 min). (e) removes most of the 1,175 non-live campaigns' per-run calls; size UNKNOWN until (f) exists. | Small; each change is a few lines; existing judge covers (b)/(e) after adding cases | None (same language) | Low; reversible | Run duration and completion over 10 runs after each change |
| **OPTIMIZE — bounded concurrency** across workspaces (each has its own API key) | If Bison limits per key, 2–4 workers could cut wall time roughly 2–4×. | Moderate (DB connection per worker, shared cursor semantics) | Low | Rate-limit headroom UNKNOWN; 429 logs currently invisible | Pilot at 2 workers with 429 logging on |
| **ISOLATE / internal consolidation: bash phases → existing Python module** (`sync_campaign_emails.py` pattern: one psycopg connection, keep-alive HTTP, `execute_values`, 404 = final, structured errors) | Removes ~150k process spawns and one TLS connect per page; makes C3 failures recordable; enables concurrency safely. The feed phase written this way already runs on the same data. | Medium: ~600 lines of bash logic; judge exists and drives a fake API | Shrinks the stack (bash + Python → Python) | R1; row-level parity required | Differential table diff on the judge's fakes + a Neon branch shadow |
| **PARTIAL PORT to Go** (single binary, goroutines) | Same wait-bound gains as Python-with-concurrency; no CPU gain to collect (12.6% of a core). | High: re-implement upserts, fakes reuse possible | Adds a third language to a Python/bash/Node fleet; no Go elsewhere in this component | Medium | Pilot would have to beat consolidated Python on wall time at equal concurrency — no mechanism identified that would |
| **PARTIAL PORT to TypeScript/Node** (Node already in the image for `claude -p`) | Evented I/O fits; same as above. | High | Splits ETL logic away from `ttt`, psycopg tests, `bison-report.py` | Medium | As above |
| **Rust** | None for this workload. | High | High | — | Reject |
| **FULL MIGRATION** | None. | — | — | — | Reject |

Economics: not monetized; no Fly/Neon cost figures were measured. Expected benefit of the ops changes is a completion rate back to ~100% and same-day client freshness; of consolidation, shorter runs (range UNKNOWN until per-request timing exists).

### Dependency census (edges)

| ID | From → To | Dir | Layer | Contract | Severity | Evidence |
|---|---|---|---|---|---|---|
| E1 | sync → Bison REST (`send.tamtotarget.com`) | OUT | API | 15 rows/page, id-desc order, `meta.total/current_page/last_page`, 404 for deleted, per-workspace Bearer key; rate limit UNKNOWN | High | source, tests, memory |
| E2 | sync → master Neon `eb_campaigns/leads/sent_emails/replies/sequence_steps`, `sync_log` | OUT/SHARED | data | `INSERT … ON CONFLICT (id) DO UPDATE` with identical SET lists in bash and Python paths; `last_synced_at` is the fanout watermark | Critical | source |
| E3 | `eb_allowed_campaigns` ← `build-allowlist.py auto-approve` → sync | SHARED | data | allowlist gates which rows are written | High | source |
| E4 | `workspaces.json` (secret `BISON_WORKSPACES_JSON`, written by entrypoint) → sync | IN | config/secret | id/name/api_key; names drift (memory) | High | Dockerfile, secrets.txt |
| E5 | sync → `~/.gtm-daily/emailbison-{shortfalls,send-coverage}.jsonl` on `/data` → `bison-completeness.py` | SHARED | file | truncated each fleet run | Medium | source |
| E6 | sync → GTMOS allowlist mirror (`gtmos-push`) | OUT | API | admin-scope key | Medium | source |
| E7 | sync → `refresh-retrieval-index.sh` → OpenRouter embeddings → master | OUT | API/data | paid; failure currently fails the sync (C2) | Medium | source |
| E8 | `fanout-to-clients.py` → 63 client Neon `client_data` DBs (`eb_*` slices) | OUT | data | COPY + upsert by watermark; 5 endpoints disabled | High | source + SELECT |
| E9 | master `eb_*` → 129 tracked code files (69 in `scripts/`, `scripts/lib/{ttt,metrics,brain_outcomes,dials_report,reply_clean}`, `deploy/{client-platform,tammy-api,work-research,abeyance-*}`, `gtm-data-query-mcp`, `bench/*`) and 20 DB views (`metrics.*`, `gtm_ops.vw_*`, `public.*_clean`) | IN | data | column names/semantics; e.g. `metrics.HUMAN_REPLY` | Critical (shared schema) | `git grep`, `information_schema.view_table_usage` |
| E10 | cold-email corpus/guide + `lint.py` regression (component E) | IN | data | measurement corpus | High | CLAUDE.md |
| E11 | scheduler: crontab → `run-due.py` (wake mode) ← `kai-gtm-ops` `wake-due.py`; `heartbeat-check` | IN | ops | a deploy restart kills the job, no re-run | High | source |
| E12 | `gtm-fly-reconcile` (laptop launchd 06:30/08:45) → Fly releases of this app | IN | ops | overlay deploy restarts the machine | **High — causes C1** | plist + releases |
| E13 | laptop launchd `gtm-emailbison-allowlist-apply` AND Fly hourly apply both poll the same Gmail threads | SHARED | ops/state | separate state dirs; `already_executed` guard; double-act risk UNKNOWN | Medium | plist + crontab |
| E14 | secrets: `EMAILBISON_DATABASE_URL` (owner role), per-client DSNs, `OPENROUTER_API_KEY`, `GTMOS_ADMIN_API_KEY`, `CLAUDE_CODE_OAUTH_TOKEN`; hard-coded owner DSN default in source (C5) | OUT | security | owner credentials | Critical | secrets.txt, source |
| E15 | `detect-bounce-pauses.py` (Slack DM) gated on sync success | IN | ops | skipped on a failed/killed sync — a missed pause is permanent (orchestrator comment) | High | source |

Unknowns: external consumers of client DBs (client-platform API users); whether any reader depends on `sync_log.status='running'` semantics; Bison rate limits.

### Judge sketch

Extend the existing `test_bison_sync_completeness.py` (keep it language-neutral: fake HTTP server + temp Postgres; the code under test is invoked as a process).

- **Differential mode:** run incumbent bash phase and candidate on the same fake corpus into two fresh databases; compare `eb_*` dumps canonicalized (drop `last_synced_at`, sort by id). Exact equality required for every other column, including `raw_data` JSON and NULL-for-empty-string.
- **Add scenarios:** 404 campaign (must cost no retries and be recorded); 429 burst then success; 5xx on page k of n (must be recorded as an error, not a clean truncation — an intentional behavior change needing Kai's sign-off); malformed JSON page; workspace name with an apostrophe; job killed after workspace k then rerun (cursor + coverage files); two workers on different workspaces (if concurrency is piloted).
- **Fix the surviving mutant:** assert that `complete_sync_log` does not modify `started_at` (M2 passed all 14 tests).
- **Mutants to keep in CI:** pre-fix version, M1, M2, "no retry on 429", "drop one column from the ON CONFLICT SET list".
- **Production judge** (already exists, keep): `bison-completeness.py` meta.total coverage; add per-phase timings and a "same alert N days running" counter.

### Smallest valuable pilot (proposed, not run)

1. **Ops slice first (no language change):** reconcile defers apps whose `run-due` has a running job; `eb_get_to_file` treats 404 as final; `warn`→`log` on the retrieval refresh; per-phase seconds into `sync_log.summary`. Success: 10 consecutive weekday runs complete; no run killed by a release. Abort: any judge failure. R0/R1.
2. **Consolidation slice:** port `sync_sequence_steps` + `sync_leads` (largest page count, most spawns, carries the early-exit logic) into the Python module; run it in shadow against a **Neon branch** of master for 3 workspaces chosen to cover a dead-campaign workspace (HighPoint), a high-volume one (BrainPOP), and a many-campaign one (KCT). Same Bison reads doubled for those 3 workspaces only, scheduled outside the production run (rate limit UNKNOWN). Predeclared pass: table diff empty; leads+steps phase wall time for those workspaces at least 40% lower at concurrency 1 (proposed threshold — Kai to confirm). Stop otherwise and record the negative result.

### Revisit triggers

- Median runtime crosses 6 h, or any run ends after 12:00 UTC (overlaps digest/consumers).
- Any release lands during a sync after the reconcile fix (fix did not hold).
- Per-request timing shows Bison latency per call rising, or 429s appear once logged.
- CPU fraction of the run exceeds ~50% of one core (would reopen the language question).
- Allowlist passes ~2,000 campaigns.

---

## Part 2 — Blank-slate fit

**Workload as it runs in production:** a daily batch that makes roughly 15–30k paginated HTTPS GETs (INFERRED) across 57 independently keyed tenants, filters and upserts the results into one Postgres, then copies slices to 63 tenant databases. CPU is 12.6% of one core (PRODUCTION OBSERVED); memory ~230–313 MB; the run is sequential and waits on the network for most of its 5+ hours.

**Best fit today: a single Python process** (asyncio + httpx, or a small thread pool) with one pooled psycopg connection per worker, bounded per-tenant concurrency, batch upserts (`execute_values`/COPY), 404 as a terminal state, structured per-request timing and error records, and scheduling that refuses to be restarted mid-run. Reasons:

- The constraint is waiting, not computing (PRODUCTION OBSERVED). Any language with good HTTP keep-alive, connection pooling and bounded concurrency fits. Python has those, and the team already writes this exact pattern in `sync_campaign_emails.py` (OBSERVED SOURCE).
- Everything around it is Python: `ttt`, `bison-report.py`, `bison-completeness.py`, `fanout-to-clients.py`, the judge, the cold-email feature extractors that read the same tables (OBSERVED SOURCE). Go would fit the workload equally well (goroutines, single binary) but buys nothing measurable here and adds a language (INFERRED).
- **Bash is the misfit.** It forces a process per step (~150k per run), a new TLS database connection per page, string-built SQL, and makes partial failures look like clean ends of pagination (C3). It also cannot run tenants concurrently without becoming harder to reason about. (OBSERVED SOURCE + PRODUCTION OBSERVED.)

**Does this differ from the gate's conclusion?** Only in framing. The gate's recommendation (OPTIMIZE; consolidate bash into Python later; no cross-ecosystem port) is the same answer. But the gate reached it awkwardly: its alternative set assumes one source language and asks "port to which target?", so "remove the shell layer inside a Python component" had to be filed as either OPTIMIZE or PARTIAL PORT, and neither describes it. The gate did correctly price the switching cost of Go/TS (new language, no CPU gain). It could not express the more important fit question for this component: "is the *execution model* (sequential, fork-per-page, restartable-by-deploy) right?" — which is a runtime/scheduling question, not a language one. The biggest problem found (deploys killing the run) would be identical in any language.

---

## Part 3 — Framework friction log

### G0 — Frame
- **Helped:** "Document a measurable pain … a correctness problem" let the run-kill and fanout failures count as triggers.
- **Silent:** no field for *interaction* failures, where the pain is caused by a neighbor (the reconcile job) rather than the component. I had to add an "ops edge causes pain" row myself.
- **Silent:** no field for trend. A static snapshot at 157 min (September) would have passed; the decision depends on the slope (157 → 312 min in ~60 days) and on a deadline (the 08:45 deploy, the 9:30 digest).

### G1 — Baseline
- **Wrong shape for batch:** the required metrics are request latency p50/p95/p99, throughput, RSS, cold start. For a batch ETL the useful baseline is run-duration distribution and trend, completion rate, finish-by deadline, freshness per downstream consumer, completeness against the source of truth, CPU-time ÷ wall-time, and alert precision. I invented all of these.
- **Impossible evidence:** the single most important decomposition (Bison latency versus connection setup versus sleeps) needs per-request timing that neither exists in logs (inner-phase stdout is `/dev/null`) nor may be produced (calling Bison is forbidden). The framework's rule "baseline cannot be reproduced → BLOCKED/INVESTIGATE" would block the ops fixes, which need none of that evidence.
- **Helped:** "no universal language performance estimates" pushed me to measure CPU fraction on the live machine before saying "I/O-bound". That number (12.6%) settles the language question by itself.
- **Missing:** a rule that absence of a log line is evidence only if the log channel reaches a reader. The "0 rate-limit events" finding was false comfort until I checked where the line is written.

### G2 — Alternatives
- **Ambiguous:** the component is bash + Python. Is moving the bash phases into the existing Python module OPTIMIZE ("in current language") or PARTIAL PORT? The framework has no notion of a polyglot component or of consolidating onto a language the component already uses.
- **Disproportionate:** the economics formula asks for lifetime value, break-even and incident exposure. No cost data exists for Fly/Neon/OpenRouter per run; I left ranges and UNKNOWN. A batch component needs "minutes of wall time and completion rate" as its economic unit, not dollars.
- **Helped:** "cheap fixes first" surfaced five levers with direct evidence (404 retries, reconcile window, warn/log coupling, finished-campaign skip, alert dedup), none of which change language.

### G3 — Dependencies
- **Helped:** the layer table (ops, reliability, people) found the edge that matters most (E12, reconcile deploy) and the double-polling apply tick (E13). An import graph would have found neither.
- **Disproportionate / would mislead:** 129 code files, 20 views and 63 client DBs read the output tables. Read literally, "unbounded consumer census → INVESTIGATE" blocks even a port that emits byte-identical rows through the same SQL statements. The right rule is: if the write boundary is unchanged (same statements, same rows, proven by table diff), the consumer census is not on the critical path.
- **Silent:** credentials in source (C5) fit the "Security" row, but the framework has no instruction for what to do with a security finding unrelated to the migration question.

### G4 — Judge
- **Helped most:** requiring deliberately broken implementations made me run mutants. The existing judge caught the pre-fix version and M1 but **missed M2** (cursor moved to completion time — a fault that silently skipped leads in production before 10-15). Without the framework's insistence I would have reported "14/14 pass" as a sensitive judge.
- **Silent:** for a correctness-dominant component, the judge that matters day to day is the production audit (`bison-completeness.py`), and its precision (same alert 13 runs in a row). The framework only treats the judge as a parity tool for a port.
- **Request:** report mutation results as a number (detected/total) with surviving mutants listed, so "PARTIAL" has content.

### G5 — Pilot
- **Silent on external-API load:** "shadow or replay … never dual-send" covers side effects but not the cost of doubling reads against an external API with unknown rate limits. For ETL the right shadow is a database branch plus a recorded-response replay, so the external API is read once.
- **Helped:** "representative, not toy" stopped me from proposing `sync_sequence_steps` alone (one call per campaign, not where time goes).

### G6 — Verdict
- **Missing verdict:** "the problem is not language-addressable; fix operations". OPTIMIZE is stretched to cover rescheduling a neighbor's deploy job. Followed literally, this component's ledger (G1 PARTIAL, G3 PARTIAL) would produce **INVESTIGATE**, while three of eighteen runs were being killed. STAY-with-gaps exists; OPTIMIZE-with-gaps does not, and that is the verdict this component needed.

### G7 — Rollout
- **Helped:** the R0–R3 classes are clear; R1 fits (idempotent upserts, same tables).
- **Silent:** nothing about deploys interrupting long-running jobs, which is the actual production failure here.

### Evidence grades
- Several key claims are chains: a production timing (PRODUCTION OBSERVED) plus a mechanism in code (OBSERVED SOURCE) gives a cause (INFERRED). The grades have no way to say "corroborated by two independent records". I wrote out the chain each time.

### Tooling note (my own near-miss, reported for completeness)
- A compound `/proc` scan passed through `fly ssh console -C "sh -c …"` was re-split by the remote side, and parts of process command lines were executed as commands; all failed with "not found" and nothing ran. I switched to single `cat /proc/<pid>/…` calls. The framework (or the brief) should ship a vetted read-only probe so assessors do not improvise shell through a remote exec.

### Proposed framework changes, ranked by impact

1. **Pain triage before G1 (rule text):** "Classify the pain as compute, wait/I/O, correctness, operability, scheduling/interaction, or cost. Only compute and packaging constraints route to language alternatives. For the others, record the evidence and route to OPTIMIZE/ops; G1's language-comparison baseline is not required." This alone would have prevented an INVESTIGATE verdict here.
2. **Add OPTIMIZE-with-gaps** alongside STAY-with-gaps: an in-language, reversible change with an existing judge may be recommended with named UNKNOWNs and a revisit trigger.
3. **Batch/ETL baseline profile (new G1 fields):** run-duration p50/p90 and slope over 60–90 days; completion rate; finish-by deadline and the consumer that sets it; freshness per downstream; completeness ratio against the source's own count; CPU-seconds ÷ wall-seconds; process-spawn rate; alert repeat count. Provide a template query for a run-log table and a `/proc` sampler.
4. **Write-boundary rule for G3:** "If the candidate emits identical rows through identical statements (proven by a canonicalized table diff on fixtures), consumers of the store need not be enumerated individually. Any column, type, or semantic change reinstates the full census."
5. **Polyglot components:** define the component's language as a set; add "internal consolidation" (moving code onto a language the component already uses) with lighter gates than a cross-ecosystem port.
6. **G4 mutation score field:** "detected/total, surviving mutants named"; and a "production judge" field (online audit, its precision and repeat rate) for correctness-dominant components.
7. **Observability check (new G1 sub-gate):** do logs reach a reader; do alerts point to paths that exist on the host where the job runs; are per-phase timings recorded. Absent log lines count as UNKNOWN unless the channel is verified.
8. **G5 shadow mechanisms for ETL:** DB branch (copy-on-write) and recorded-response replay; require a statement of external-API rate-limit uncertainty before any doubled reads.
9. **G0 interaction field:** "Which neighboring jobs, deploys or schedules can interrupt or race this component?"
10. **Evidence chain notation:** allow `PRODUCTION OBSERVED + OBSERVED SOURCE → INFERRED (n=3/3)` as a recognized compound grade.

**Should the author trust the framework's recommendations?** For "should we port to another language", yes: its insistence on measuring before prescribing and on mutation-testing the judge produced the right answer and caught a real judge gap. For components whose problems are correctness, scheduling or operability, no, not as written: a literal reading yields INVESTIGATE and misses the urgent fixes, because the gate has no verdict or evidence profile for non-language pain.
