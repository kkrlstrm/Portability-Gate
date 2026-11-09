# Portability Gate field run — C: kai-dials-api on Fly (C-dials-api)

**Assessment date:** 2026-11-09 · **Author:** Claude (sub-agent, read-only) · **Framework:** Portability Gate v0.1 (`SCRATCH/pg/`)

**Pinned state**

| What | Value | Grade |
|---|---|---|
| Repo SHA read | `9190c0d0` on `feat/worker-runtime-fly` (branch active in another session; read only) | OBSERVED SOURCE |
| Abeyance (runtime + store library) | `~/abeyance` at `a1d5abc`, branch `main`, clean | OBSERVED SOURCE |
| Deployed API | Fly app `kai-dials-api`, release v75 (2026-11-02 12:12 UTC), image `registry.fly.io/kai-dials-api:v68`, digest `sha256:1a20fc6b…5a69`, API version 1.15.2 (`GET /v1/meta`) | PRODUCTION OBSERVED |
| Worker image | `registry.fly.io/kai-work-research:v68` (env `DIALS_IMAGE`) | PRODUCTION OBSERVED |
| Source-to-image link | **None recorded.** `stage.py` builds from the working tree and a wheel of `~/abeyance` as it is on disk, and records no git SHA of either. `docs/dials-api.md` says v67 was rebuilt from "v66's files (read back from the live machine)". | OBSERVED SOURCE + REPORTED |

Evidence grades used throughout: OBSERVED SOURCE / REPORTED RESULT / REPRODUCED / PRODUCTION OBSERVED / INFERRED / UNKNOWN.

---

## Part 1 — Assessment

### Recommendation and readiness

- **Current recommendation (language): STAY in Python.**
- **Engineering action recommended: OPTIMIZE the job-store access pattern** (one query change), then **ISOLATE the API into its own slim Python image** (packaging only). Neither changes language.
- **Migration readiness: BLOCKED.** No cross-language judge exists, three critical shared-code/shared-state edges (below) would have to be re-implemented, and the measured costs come from an access pattern that a port would carry over unchanged.
- **Confidence: HIGH** for "language is not the constraint" (production metrics plus a reproduction agree within 2%). MEDIUM for the size of the image-split benefit (cause of one 134 MB layer UNKNOWN).

### The main finding (why this run differs from the source-only runs)

The API machine **receives about 50 GB a day from Neon** whether or not anyone uses it. On 2026-11-08 it served **8 requests** and still received **50.4 GB**. The cause is in the source: every 20 seconds `reconcile()` calls `dj.jobs()`, which is `PostgresStore.items("dials-api:job")` — a `SELECT key, doc` over **every job ever submitted** (1,848 rows, 11.8 MB of JSON), on a fresh connection, to act on the **0** jobs that are not yet finished and reaped. The cost grows with job history, not with load. It is a query shape, not a language property: a Go or Rust port doing the same scan would pull the same bytes.

| Evidence | Value | Grade |
|---|---|---|
| Reconcile cadence and query | `RECONCILE_S = 20`; `reconcile()` → `dj.jobs()` → `store().items(JOB)` → `SELECT key, doc … WHERE kind=%s ORDER BY key`, new `psycopg.connect` per call (`abeyance/adapters/stores.py` `_run`) | OBSERVED SOURCE (`dials_api.py:449-529`, `scripts/lib/dials_jobs.py:60`) |
| Rows and bytes per scan | 1,848 rows, 11,787,108 bytes of JSON text; 1,644 already `reaped`, 0 non-terminal | REPRODUCED (`SCRATCH/c_reconcile_read.py`, `c_q.py`, SELECT only) |
| Implied transfer | 11.8 MB × 4,320 scans/day ≈ **51 GB/day** | INFERRED from the two rows above |
| Measured transfer into the API machine | **50.4, 50.4, 51.2, 49.8, 47.5, 45.2, 41.0, 40.4, 39.2, 40.0 GB/day** (last 10 days), rising with job count; 335 GB in the last 7 days | PRODUCTION OBSERVED (Fly Prometheus `fly_instance_net_recv_bytes`, `increase[1d]`) |
| Independence from load | Day −1: 8 requests, 50.4 GB. Day −4: 3,747 requests, 47.5 GB | PRODUCTION OBSERVED |
| Neon side | Research project (aws-us-east-1): `data_transfer_bytes` 1.41 TB for 2026-11-01 → 11-09 (≈167 GB/day, so the API is ≈30% of it); compute active 730,383 s of the ≈730,000 s elapsed, i.e. the compute never suspends | PRODUCTION OBSERVED (Neon API `GET /projects/{id}`, read only). Share of compute keep-alive caused by the API: INFERRED (a 20 s loop alone prevents any 5-minute suspend; other consumers also exist) |
| Other full scans | `dj.jobs(user)` also loads every job and filters in Python: `/v1/me`, `/v1/jobs`, `email_offer`, `gtmos_source` | OBSERVED SOURCE (`dials_api.py:261, 1034, 1233, 1838`) |
| Dollar cost | Neon plan and transfer allowance not read | UNKNOWN |

### G0–G7 gate ledger

| Gate | Status | Evidence | Reopen trigger |
|---|---|---|---|
| **G0 Scope** | PASS | Component: always-on FastAPI/uvicorn service (`deploy/work-research/dials_api.py`, 2,300 lines) plus in-process scheduler thread; dispatches one coordinator machine per job into per-user Fly pools via Abeyance `FlyRuntime`. Users: 6 (user A 529 jobs, user B 376, user C 322, user D 294, user E 208, owner 119), plus `gtm-slack-agent`, `kai-dm-worker` and the client-platform gateway as callers. No stated SLO. **No pain was reported**; the trigger is this assessment. Owner: Kai (all 25 visible releases by the owner). | New SLO, new consumer class, a second API machine needed |
| **G1 Baseline** | PASS for the API (live metrics + reproduction). PARTIAL for workers (cold start, per-worker RSS UNKNOWN; Fly retained no pool logs). | See baseline table | Job count ×3; any 5xx; memory used > 400 MB |
| **G2 Alternatives** | PASS | Table below. Cheapest credible fix found and its expected effect quantified. | Pilot result |
| **G3 Dependency census** | PASS for a STAY/OPTIMIZE decision; **BLOCK for any port**: 3 critical edges (shared auth contract, dynamic imports of pipeline rules, Abeyance grant semantics) and 2 unknown consumers | Census below | New service importing `dials_keys`/`dials_jobs`; new reader of `research.worker_state` |
| **G4 Independent judge** | N/A for STAY. For OPTIMIZE: in-language suite exists (223 tests pass, REPRODUCED) but has no reconcile differential test. For a port: **BLOCK** — every test is in-process (`fastapi.testclient` + `MemStore` + monkeypatch), so none can judge another language. Mutation sensitivity not run. | `scripts/tests/test_dials_*.py` | Before any merge of the OPTIMIZE change |
| **G5 Pilot** | Proposed, not run (OPTIMIZE pilot below) | — | Approval |
| **G6 Decision** | STAY (language) + OPTIMIZE recommended; **no sign-off**, recommendation only | — | — |
| **G7 Rollout** | N/A for language. For OPTIMIZE: R0 rollback exists (`stage.py --deploy-api --label v68`, image immutable in registry). Gap: the app is **not tracked by `fly-fleet.py`** ("no recorded deploys yet for kai-dials-api") and builds record no source SHA. | `fly-fleet.py history --app kai-dials-api` | — |

### Baseline (measured)

| Metric | Observed | Method / window | Grade |
|---|---|---|---|
| Request volume | 19,183 edge responses in 30 days (≈640/day; daily range 8–3,910); 13,604 in the last 7 days | Fly Prometheus `fly_edge_http_responses_count` | PRODUCTION OBSERVED |
| Errors | 0 responses with 5xx in 30 days. 4xx: 404 ×22, 409 ×9, 400 ×7, 401 ×1, 405 ×1 | same | PRODUCTION OBSERVED |
| Edge latency (includes edge → iad hop) | p50 0.345 s, p95 0.669 s, p99 1.126 s (7 days) | `fly_edge_http_response_time_seconds` histogram | PRODUCTION OBSERVED |
| Server-side time, `GET /v1/jobs/{id}` | p50 119 ms, p90 157 ms, max 403 ms (n=100, one user polling) | app log `-> 200 NNNms` lines, `fly logs --no-tail` (buffer held ~2.5 h) | PRODUCTION OBSERVED |
| What that time is | 2 store reads per request (key, job), each a new TLS connection to Neon; plus a write at most once a minute per key (`_touch`) | `dials_keys.py:234-273`, `stores.py:_run` | OBSERVED SOURCE; the split between connect and query on Fly: UNKNOWN |
| `/healthz` from Berlin | median 0.231 s, p90 0.398 s, max 0.710 s (n=12); TCP connect to edge ≈35 ms | `curl -w` | REPRODUCED. Measures the network, not Python |
| CPU | avg 3.2% of one shared vCPU (7 d), max 9.0% (5-min window). `/proc/595/stat`: 17,776 CPU-s over 600,636 s uptime = 2.96%; idle interval 0.57 CPU-s per 24 s | Fly `fly_instance_cpu`; `/proc` via `fly ssh console -C` | PRODUCTION OBSERVED (unit of `fly_instance_cpu` assumed centiseconds; matches `/proc`) |
| Memory | VM 512 MB (MemTotal 472,556 kB). Python RSS 264,804 kB steady (3 samples), **VmHWM 410,120 kB**. Machine memory used max 318.7 MB over 30 d | `/proc/595/status`, `/proc/meminfo`, Fly `mem_total − mem_available` | PRODUCTION OBSERVED |
| Memory held by one reconcile scan | ≈36 MB of Python heap for the 1,848 parsed job docs | `SCRATCH/c_mem.py` (tracemalloc, laptop, Python 3.13.5, psycopg 3.3.3) | REPRODUCED (off-site; same library path) |
| JSON parse cost of one scan | 39 ms median (laptop) | `c_reconcile_read.py` | REPRODUCED. On shared-cpu-1x: UNKNOWN |
| Network into the API | ≈50 GB/day (see main finding) | Fly Prometheus | PRODUCTION OBSERVED |
| Startup | Framework imports (fastapi, uvicorn, pydantic, psycopg) 136–207 ms, median ≈140 ms on the laptop. Irrelevant in practice: one machine always on, restarts only on deploy | 10 runs | REPRODUCED (laptop) |
| Restarts | Uptime 6.95 days = time since the last deploy; one machine, no crash restarts visible in machine events | `/proc/uptime`, `fly machine status` | PRODUCTION OBSERVED (Fly keeps only recent events: earlier crashes UNKNOWN) |
| Job volume | 1,848 jobs 2026-09-28 → 11-06; 360–541/week since 10-19; 532 list jobs done (126,695 rows), median list 157 rows, p90 581, max 2,054 | `research.worker_state` SELECT | PRODUCTION OBSERVED |
| Job duration (done) | list (`dial-enrich`) p50 838 s, p90 2,289 s, max 7,469 s; preview p50 49 s; emails p50 92 s; push p50 94 s | same | PRODUCTION OBSERVED |
| Queue wait (created → started) | p50 2 s, p90 64 s, max 2,275 s | same | PRODUCTION OBSERVED |
| Peak concurrent jobs | 8 (caps: 24 total, 4/user) | interval sweep over started/finished | PRODUCTION OBSERVED |
| Job failures | 33 of 1,848 (1.8%): deadline ×9, GTM OS 401 ×8, provider 429 ×10, other ×6. None traceable to the API runtime | `doc->>'error'` | PRODUCTION OBSERVED |
| Image | 13 layers, 505.7 MB compressed; **258.0 MB is `npm install -g @anthropic-ai/claude-code`**, 134.1 MB is `chown -R worker:worker /app /home/worker`, Python apt 23.1 MB, pip 23.1 MB, app 0.6 MB. The API runs the worker image and never runs Node or `claude` | registry manifest + config history (GET) | PRODUCTION OBSERVED; why the chown layer is 134 MB: UNKNOWN (INFERRED: the CLI install wrote into `$HOME=/home/worker`, so chown copies it) |
| Release churn | 75 Fly releases since 2026-09-28 (25 visible: 2026-10-15 → 11-02); 56 commits touch `dials_api.py` | `fly releases --json`, `git log` | PRODUCTION OBSERVED / OBSERVED SOURCE |
| Agent edit volume | 16 Claude Code Edit/Write calls on `dials_api.py` in 45 days, 0 errors (does not reconcile with 56 commits: Codex or other tools likely; UNKNOWN) | `tool_calls` | PRODUCTION OBSERVED |
| Test suite | 223 tests pass in 8.92 s | `pytest -p no:cacheprovider` on 5 API test files | REPRODUCED |
| Security surface | 56 secrets on the app: 43 StarBridge keys, 6 Fly deploy tokens (one per pool), `NEON_RESEARCH_URL`, `SDR_LAUNCH_TOKEN`, `CLICKUP_TOKEN`, admin token, 3 config values | `fly secrets list` (names only) | PRODUCTION OBSERVED |

**Side observation (not language-related):** for the whole 2.5 h log window, user `user B` polled `GET /v1/jobs/dj-20261103-131229-6c7dbc` every ~31 s. That job (`dial-emails`) finished on 2026-11-03 13:18. Some client loop is polling a six-day-old finished job. Which program it is: UNKNOWN (no user agent is logged). PRODUCTION OBSERVED.

### Alternatives

| Option | Benefit and evidence | Build / verify cost | Ops / dual-stack cost | Risk | How to falsify |
|---|---|---|---|---|---|
| **STAY** | Meets every observed need: 0 5xx/30 d, 3% CPU, p50 server time 119 ms, queue wait p50 2 s. | none | none | Transfer and memory grow with job history: 40 → 50 GB/day in 9 days; HWM already 410 MB of 472 MB. At the current ≈450 jobs/week, the scan doubles in ≈4 weeks (INFERRED, linear). | Watch `net_recv` and HWM |
| **OPTIMIZE in Python (recommended)** | Reconcile reads only jobs that need action (`reaped` not true, or state `queued`): today 0–8 rows instead of 1,848. Expected: transfer from ≈50 GB/day to well under 1 GB/day; reconcile heap from ≈36 MB to near zero; idle CPU lower (INFERRED from the reproduction). Also filter `dj.jobs(user)` by user and `LIMIT 50` in SQL. | Small: a filtered query in `dials_jobs` (Abeyance `PostgresStore` has no filter method, so either a new store method in the other repo or a direct SELECT in `dials_jobs`) plus a differential test. | None new | Missing a job the old scan caught (e.g. a terminal, unreaped job whose coordinator must be destroyed). Covered by the judge below. | Pilot thresholds below |
| **ISOLATE: API-only image** | Drop Node, the Claude CLI and the 134 MB chown layer from the always-on machine: ≥258 MB of 506 MB compressed (OBSERVED); removes an unused Node runtime from a public-facing machine (relevant to the Node2Shell sweep in memory, INFERRED). Decouples API deploys from worker builds. | Medium: a second Dockerfile + closure list in `stage.py`. The API imports pipeline scripts by path (`gtm-job-worker.py`, `email-enrich.py`, `phoneburner-convention.py`) so those must stay in the API image. | Two images to build and keep in step | A closure miss shows up only at request time (the `fly-fleet.py preflight` problem). | Image size, cold deploy time, the 223 tests run against the staged API tree |
| **PARTIAL PORT: API service to Go (or TypeScript)** | Smaller RSS and image are likely (INFERRED, not measured). No measured latency or CPU constraint to remove: 3% CPU; server time dominated by per-request Neon connections, which are language-independent. | Re-implement 2,300 lines plus the auth contract (`dials_keys`), the pipeline rules the API calls by import, the Abeyance grant semantics, OpenAPI/docs pages. | Two languages over one key store and one job store; every rule change made twice | Auth drift across three services sharing `dials_keys`; validation drift between API and pipeline (the code comments say the import exists so they "cannot disagree"). Critical edges, see census. | Not worth falsifying until OPTIMIZE is done and a constraint remains |
| **PARTIAL PORT: worker logic to TypeScript beside the Claude CLI** | Would remove the Python runtime (≈46 MB of layers) from worker images. The research code (`ttt` waterfall, dial-verify, pypdf, bs4) is shared with laptop find-dials and the Slack job worker. | Large | Two research implementations | Divergent research results, the thing the dial pipeline's checks exist to prevent | Not justified by any measurement |
| **FULL MIGRATION** | None identified | Very large | — | — | Reject |

Workload type: network-bound control plane (Fly Machines API, Neon, GTM OS, StarBridge, ClickUp) at ≈640 requests/day; the heavy work runs in disposable workers and is bound by LLM and web calls (REPORTED: Sonnet row p50 57 s; 100 orgs in 14.2 min, of which Sonnet 10.4 min).

### Dependency census (edges)

| ID | From → To | Dir | Layer | Contract | Evidence | Severity | Disposition under a port |
|---|---|---|---|---|---|---|---|
| E-01 | Engineers' Claude Code skill (`/v1/skill`, `/v1/guide`, curl) → API | IN | API | REST + OpenAPI at `/openapi.json`, error codes table, strict-key gates | `api_docs/agent-guide.md`, `dials_api.py` routes | High | Adapter (contract tests) |
| E-02 | `scripts/dials-api.py`, `deploy/dials-client/` (zip client, legacy `dk_` tokens) → API | IN | API | Legacy token path, `csv_b64` submit (deprecation planned, 30-day notice) | `docs/dials-api.md` | High | Preserve |
| E-03 | `gtm-slack-agent` (`DIALS_API_URL`/`DIALS_API_KEY`), `gtm-job-worker.py enqueue --kind dials-api` → API | IN | API | Waits on a job, posts files | `docs/dials-api.md`, `scripts/gtm-job-worker.py` | High | Preserve |
| E-04 | `kai-dm-worker` (`DIALS_API_URL`, `DIALS_API_TOKEN` in `secrets.txt`) → API | IN | API | Same | `deploy/kai-dm-worker-fly/secrets.txt:115-116` | Medium | Preserve |
| E-05 | `grooming_handover.py` (`DIALS_API_URL` + `PREFS_API_KEY`) → API preferences endpoints | IN | API | `/v1/preferences/{user}` | `scripts/lib/grooming_handover.py:221` | Medium | Preserve |
| E-06 | Client-platform gateway, tammy-api → `dials_keys` / `dials_jobs` (same Python modules, same key rows) | SHARED | code + data | API key format `dk_live_<id>_<secret>`, SHA-256 hash, scopes, revoke/expiry | `deploy/client-platform/gateway.py:92-93`, `deploy/tammy-api/keys.py:140-141` | **Critical** (authorization) | A port must re-implement auth exactly or call Python: **blocks** |
| E-07 | API → pipeline rules by dynamic import (`importlib.spec_from_file_location`): `gtm-job-worker.input_gaps`, `email-enrich.needs_lookup`, `phoneburner-convention.match_client` | OUT | code (dynamic) | "so the API cannot accept a file the pipeline would read differently" | `dials_api.py:176-192, 240-300` | **Critical** (correctness, not found by import graphs) | A port duplicates the rules: **blocks** |
| E-08 | API → Abeyance `FlyRuntime`, `WorkerSpec`, `SecretGrant`, `PostgresStore` (wheel built from `~/abeyance`, unpinned) | OUT | code + security | Per-job credential grants via `processes[].secrets` + `ignore_app_secrets`; non-root user; deadline wrapper; fenced writes | `dials_api.py:381-421`, `docs/worker-runtime-HANDOVER.md` §3 | **Critical** (credential scoping; also read by the authority ledger's `case` audit) | Re-implement grant semantics: **blocks** |
| E-09 | API → Fly Machines API (6 pool deploy tokens, one per pool; `kai-work-research` token expires ≈2026-12-27, REPORTED) | OUT | ops | start/status/stop/destroy/reap every 20 s; org cap 1,000 machines | `dials_api.py`, `docs/dials-api.md` "Credentials" | High | Preserve |
| E-10 | API ↔ `research.worker_state` (Neon research project, us-east-1) | SHARED | data | Generic `(kind, key) → jsonb` table; 15 `dials-api:*` kinds, largest `result` 64 MB, `trace` 38 MB, `input` 26 MB | SELECT counts | **Critical** (shared schema) | Preserve format exactly |
| E-11 | Other readers/writers of the same table: coordinator, fly_fanout workers, `dials-admin.py` (writes keys/users directly), `dials_access.py` + launchd `gtm-dials-access`, `user_prefs.py`, `prefs-loop.py`, `lead-lineage.py` (joins `dials-api:job` and `:result`), `directory-sweep-fix-built-numbers.py`, `zone.py`, `client_api/bindings.py` | SHARED | data | Doc shapes per kind | `git grep` | High | Preserve |
| E-12 | API → GTM OS (`SDR_LAUNCH_TOKEN`, read), StarBridge (43 client keys, 2 requests at once), ClickUp (`CLICKUP_TOKEN`) | OUT | API | Read-only uses per docs | `fly secrets list`, `docs/dials-api.md` | High (credentials) | Preserve |
| E-13 | API → coordinator image `kai-work-research:v68` (worker: Python + Node + `claude -p`) | OUT | ops | `python /app/coordinator.py <job>`; coordinator imports `gtm-job-worker.py` ("one pipeline, not two") | `coordinator.py` docstring | High | Unaffected by an API port |
| E-14 | Deploy path: `stage.py --push` then `--deploy-api` (copies pool image into the API registry; generated fly.toml; `--ha=false`) | OUT | ops | One machine only: scheduler lock is in-process (`_sched`) | `stage.py:194-231`, `dials_api.py` docstring | High | — |
| E-15 | `fly-fleet.py` deploy tracking, staleness and history | — | ops | **Does not see this app** (no `deploy/*/fly.toml`) | `fly-fleet.py history` | Medium | Gap regardless of language |
| U-01 | The program polling a finished job every ~31 s for `user B` | IN | API | — | logs | Low | UNKNOWN |
| U-02 | Whether any engineer-side automation depends on undocumented response fields | IN | API | — | not observable (no user agent, 2.5 h log buffer) | Medium | UNKNOWN |

### Judge sketch

**For the OPTIMIZE change (the one worth doing):** a differential action-log judge.
1. Fixture: a read-only export of the `dials-api:job` kind (job docs only; strip filenames and params that name organisations), plus synthetic edge cases: one job `queued`, one `running` with a pending admin cancel, one terminal but not `reaped` whose coordinator is `STOPPED`, one terminal and reaped, one with a coordinator `GONE`.
2. Run the old `reconcile()` and the new one against a `MemStore` seeded with the fixture and a fake runtime that records every `start/status/stop/destroy/reap` call and returns scripted states.
3. Equivalence: identical ordered list of runtime calls and identical store writes (ignoring timestamps).
4. Broken variants that must fail: a filter that drops `queued` jobs (nothing starts); one that drops terminal-unreaped jobs (coordinator never destroyed); one that drops running jobs with a pending cancel (workers never stopped); one that ignores `MAX_PER_USER`.
5. Production check after deploy: `fly_instance_net_recv_bytes` per day and the job-outcome counts below.

**For any future port (not recommended):** HTTP contract tests generated from `/openapi.json` and the `ERRORS` table, run against both servers; auth negatives (missing, invalid, revoked, expired, suspended key; another user's job → 404 `job.not_found`); strict-key gates (`preview_id`, `confirm_lookups`, `accept_missing_nces`, `confirm_plan`); byte-level doc-shape checks for every `dials-api:*` kind read by E-06/E-11; and the grant set per job kind (`COORDINATOR_GRANTS`, `EMAIL_GRANTS`, `PUSH_GRANTS`, `RESEARCH_GRANTS`) asserted on the `WorkerSpec` the server would send. None of this exists today.

### Smallest pilot (requires Kai's approval; not run)

- **Change:** reconcile and `dj.jobs(user)` query only the rows they act on.
- **Predeclared pass thresholds (7 days after deploy):** API `net_recv` < 1 GB/day (from ≈50); machine memory used max < 250 MB (from 318.7 MB); avg CPU < 1.5% (from 3.2%); no increase in "coordinator ended without reporting" failures (10 in 1,848 so far: 9 deadline, 1 gone); queue wait p90 ≤ 64 s; 0 5xx.
- **Stop:** any job left `starting`/`running` with no coordinator for > 2 reconcile periods; any differential-judge mismatch.
- **Deploy rule (REPORTED, `worker-runtime-HANDOVER.md` §0 item 6):** deploy only with no running jobs.
- **Rollback:** R0 — `python3 deploy/work-research/stage.py --deploy-api --label v68` (no state format changes).
- **Second pilot (after the first):** API-only image; pass = all 223 tests pass on the staged API tree, `fly-fleet.py preflight`-style closure check clean, image ≤ 150 MB compressed (INFERRED target), and one preview job end to end.

### Revisit triggers

- `dials-api:job` rows > 5,000 without the OPTIMIZE change (scan ≈ 32 MB, ≈ 135 GB/day, INFERRED linear).
- VmHWM > 450 MB or any OOM restart of the API machine.
- A second API machine is needed (HA): the in-process scheduler lock must move to the store's claims table first, in any language.
- Request volume ×10 or a latency SLO below the Neon connection cost (≈50 ms per store call, INFERRED).
- The research pipeline leaves Python (then E-07 no longer pins the API's language).
- Fly pool token expiry ≈2026-12-27 (REPORTED): operational, not a language trigger.

---

## Part 2 — Blank-slate fit

**If this were built today for the way it runs in production:**

The API is a small, always-on control plane: ≈640 requests a day, 3% of one shared vCPU, server time dominated by network round trips to Neon and the Fly Machines API, and a scheduler loop. On workload alone, Python/FastAPI, Go and TypeScript all fit (INFERRED from the measured profile; there is no CPU or latency constraint to separate them). Go would most likely give a smaller resident set and a much smaller image (INFERRED; not measured here).

What decides the fit is not the workload but a design rule visible in the source: the API calls the pipeline's own Python functions (`input_gaps`, `needs_lookup`, `match_client`) so that what the API accepts and what the pipeline does cannot disagree, and it shares its key store and auth module with two other Python services (OBSERVED SOURCE). Built today next to a Python research pipeline, **Python is the right language for the API** for the same reason it is now. If the pipeline were not Python, Go would be the natural choice for this service.

For the workers, `claude -p` is a hard constraint, so Node is in the image regardless. The job logic is Python because the research library is shared with laptop find-dials and the Slack job worker. A blank-slate design would keep Python logic plus the Node CLI in the **worker** image and would build **a separate, Python-only image for the API**. That split is the one thing a blank-slate design would do differently, and it is packaging, not language.

**Does this differ from the gate's conclusion?** Only in emphasis. The gate reached STAY on language and can express the image split as ISOLATE and the query fix as OPTIMIZE. The gate priced the switching cost correctly: three critical shared edges (E-06, E-07, E-08) are real and would make a port a dual-stack liability. Where the gate fell short is that its verdict field takes one value and its prompts are about language, so the most valuable outputs of this run (a query fix worth ≈50 GB/day and an image split worth ≥258 MB) had to be expressed as side notes to a "STAY" verdict. A reader skimming the verdict line would see "STAY" and miss that action is recommended.

---

## Part 3 — Framework friction log

### Gate by gate

**G0 (frame).** Helped: forcing owners, consumers and "why now" surfaced that there is no SLO and no reported pain. Problem: the **early-exit STAY rule would have ended this assessment before the main finding.** Nobody reported pain; the incumbent "meets current requirements"; the 50 GB/day transfer and the 410 MB peak on a 512 MB VM were found only by measuring. The rule says forecast risks justify INVESTIGATE "not an invented urgency", but gives no minimum check for finding a cost that grows quietly. Ambiguous: "deployed version" assumes a version maps to source; here it does not (no SHA recorded; the docs reconstruct images by reading files back from the live machine). The framework has no field for "source-to-deploy provenance missing".

**G1 (baseline).** Helped: the list of metrics pushed me to get CPU, RSS, startup and error rates, and the evidence grades kept the laptop reproduction separate from production numbers. Problems:
- The metric list is about latency, throughput, CPU and RSS of the component. The cost that mattered was **in a downstream service** (Neon transfer, Neon compute never suspending). G1 has "resource/cost per useful task" and "operational cost" but nothing that points at costs the component imposes on its dependencies.
- No field for **growth with accumulated state**. The key fact is that cost scales with total jobs ever, not with load. Day −1 (8 requests) and day −4 (3,747 requests) cost the same. A percentile table cannot show that.
- Latency p50/p95/p99 measured from a client mostly measures the network (Berlin → iad ≈ 0.2 s; server time 0.12 s). The framework does not ask to split server time from network time; an assessor could "baseline" the transatlantic link and attribute it to Python.
- Evidence grades: my laptop replay of the production query is REPRODUCED, but off-site (different network, different CPU). The grade has no qualifier for "reproduced at a different location", which matters for any timing number.
- Disproportionate: "workload definition, dataset distribution, concurrency" for a service at 640 requests/day with 3% CPU. I filled what mattered and skipped the rest; the framework gives no rule for when that is acceptable.

**G2 (alternatives).** Helped: requiring OPTIMIZE and ISOLATE next to the ports, and the economics formula, made the image split and query fix first-class. The language prompts ("Go for simple compiled service distribution") would have pointed a superficial reader at Go for an always-on service; the rule "no 'Python is slow' without workload-level evidence" protected against that. Silent: no option for "packaging/runtime change without language change" other than squeezing it into ISOLATE ("adjust runtime or infrastructure"); an image split is not isolating a hot path.

**G3 (dependency census).** Most useful gate here. "Enumerate dynamic/reflective uses" led directly to E-07 (`importlib.spec_from_file_location` of three pipeline scripts), which no import graph would find and which is the strongest argument against a port. "Shared state" led to E-10/E-11: one generic `(kind, key) → jsonb` table used by 10+ components. Gaps:
- No guidance for a **generic key-value table used as a shared bus**: consumers are discoverable only by grepping string prefixes like `dials-api:`; the template's "schema" row does not fit.
- "Production logs" as a census source assumes retention. `fly logs --no-tail` held about 2.5 hours. The framework should make the assessor state the log window; "no other callers seen" over 2.5 h is not evidence.
- No check that the component is **visible to the organisation's own deploy/staleness tooling** (here it is not). That is an ops-layer edge with real consequences.

**G4 (judge).** Helped: the rule that in-process tests importing the incumbent are not a cross-language judge correctly classified all 223 tests as useless for a port. Silent: G4 is written only for migration ("Without a judge → BLOCK any migration"; "an unchanged implementation need not commission a new judge"). The recommended action is an **in-language change** to the scheduler loop. The framework says nothing about what judge an OPTIMIZE needs. I had to invent the differential action-log judge.

**G5 (pilot).** For an OPTIMIZE the full pilot apparatus (candidate languages, cross-language overhead, CI time) is disproportionate. What helped was "predeclare the threshold"; I used it. The framework should have a light pilot form for in-language changes.

**G6 (verdict).** One verdict from six values cannot express "STAY on language, OPTIMIZE now, ISOLATE next". I wrote it as a recommendation plus an "engineering action" line. The dual output (recommendation vs readiness) from the earlier feedback round works well and should stay.

**G7 (rollout).** Mostly N/A. It did prompt the rollback class (R0) and the "deploy only with no running jobs" rule. It assumes a release pipeline with recorded versions; here deploys are hand-run with no source SHA, which makes "roll back to the previous binary" possible (immutable image labels) but "know what code that binary is" not.

### Places where the framework could have produced a wrong or useless verdict

1. **Early exit:** STAY with no measurement → the 50 GB/day transfer stays hidden. Verdict correct on language, useless as engineering advice.
2. **Source-only reading** (as in the 2026-11-07 runs) would have found the full-table scan in the source but could not have known it costs 50 GB/day, so it would not have ranked it above other notes.
3. **Client-side latency as the baseline** would make "Python is slow" look supported (p99 1.1 s at the edge) when the server spends ≈0.12 s.
4. **Language prompts without measurement** steer an always-on service toward Go; a port would keep the scan and move the problem.

### Proposed changes, ranked by impact

1. **Minimum observability sweep before early-exit STAY (G0).** Rule text: "Early exit STAY requires, for a deployed component, at least: (a) resource trend over ≥7 days (CPU, memory high-water mark vs limit, network in/out), (b) error rate, (c) one cost figure from each stateful dependency. If none is obtainable, the STAY is recorded as 'STAY — unmeasured' with the missing items listed." Tooling: a per-platform checklist (Fly Prometheus, `/proc`, Neon/Postgres consumption) in `DEPENDENCIES.md`.
2. **Two-part verdict (G6).** New fields: `language_decision` (STAY / PARTIAL PORT / FULL MIGRATION / INVESTIGATE) and `engineering_actions[]` (each OPTIMIZE / ISOLATE / PACKAGING with its own pilot threshold and rollback class). The headline must show both.
3. **Growth and externalized-cost fields in G1.** New baseline rows: "cost driver: what grows with time or accumulated state, current size, growth rate" and "cost imposed on dependencies (DB transfer/compute, API quotas, machine caps)". Rule: a metric that is flat across a 100× load range is a fixed or state-driven cost and must be named as such.
4. **Server time vs network time (G1).** Rule: "latency baselines must state where they were measured; any client-side figure must be accompanied by server-side timing or labelled 'includes network RTT of X ms'." Add an evidence-grade qualifier: `REPRODUCED (off-site)` vs `REPRODUCED (in production environment)`.
5. **Proportional judge and pilot for in-language changes (G4/G5).** Add a tier: "OPTIMIZE/ISOLATE in the same language: existing suite must pass + one differential test on the changed boundary + ≥2 seeded breakages detected; pilot = predeclared production metric thresholds and R0 rollback." Today the framework is silent, so an assessor either skips verification or applies the migration apparatus.
6. **Census additions (G3).** (a) Log/trace retention window is a required field on every "no consumer found" claim. (b) A row type for "generic shared table / bus" keyed by string prefix, with a required grep of the prefix across all repos. (c) "Is the component visible to the org's deploy, staleness and audit tooling?" as an ops-layer check. (d) Dynamic file-path imports (`spec_from_file_location`, `exec_module`) in the discovery commands, not only `importlib`/`__import__`.
7. **Provenance field (G0/G7).** "Can the deployed artifact be mapped to a source SHA for every repo baked into it? If no, record it; readiness for any change is capped at ASSESSABLE until it is."
8. **Packaging as its own alternative (G2).** Add "REPACKAGE: same language and code, different image/runtime/process boundary" so image splits and base-image choices are not forced into ISOLATE.
9. **Language prompts carry a guard (G2).** After the "consider Go/TS/Rust" list, add: "A prompt applies only if the measured constraint it addresses exists; cite the baseline row."
