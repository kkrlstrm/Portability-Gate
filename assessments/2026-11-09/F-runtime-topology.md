# Portability Gate field run — F: Fleet runtime topology (Python jobs in Node images)

**Assessment ID:** F-runtime-topology · **Date:** 2026-11-09 · **Author:** Claude (sub-agent, read-only)
**Repo:** `/Users/kaikarlstrom/kai-gtm-agents` @ `9190c0d0` (branch `feat/worker-runtime-fly`, dirty working tree; other sessions active)
**Deployed state:** Fly org `personal`, 85 apps (`fly apps list`, 39 of them `ttt-cell-*`). Image digests read from `registry.fly.io` manifests on 2026-11-09.
**Raw evidence files (SCRATCH):** `F-fleet-list-head.txt`, `F-fleet-check.txt`, `F-fleet-preflight.txt`, `F-fly-apps.txt`, `F-image-sizes-registry.txt`, `F-image-layers*.txt`, `F-machines.txt`, `F-jobruns-30d.txt`, `F-wake-delta.txt`, `F-deploys-30d.txt`, `F-compile-check.txt`, helper scripts `F_regsize.py`, `F_reghist.py`, `F_compile_check.py`.

Evidence grades: **OBS** = OBSERVED SOURCE, **REP** = REPORTED RESULT, **REPRO** = REPRODUCED (command given), **PROD** = PRODUCTION OBSERVED, **INF** = INFERRED, **UNK** = UNKNOWN.

---

## Part 1 — Assessment

### Recommendation and readiness

- **Current recommendation: OPTIMIZE (packaging only, no language change).** Keep Python as the job language and keep `claude -p` as a subprocess. Change how images are built: (1) pin the Claude CLI version and Python dependency versions; (2) move the 11 Node-based Claude images that use Node only to install the CLI onto `python:3.12-slim` with the native CLI installer, the shape `kai-gtm-debrief` and `kai-gtm-pod-prep` already run in production; (3) only after 1 and 2, consider a shared runtime base image.
- **Rejected:** moving job logic to TypeScript beside the CLI; FULL MIGRATION of any kind; a shared base image as the first step.
- **Migration readiness:** language migration **BLOCKED / not justified** (no evidence that the job language causes any cost). The packaging change is **ASSESSABLE**: a judge is specified below and a one-app pilot is defined. Nothing is approved.
- **Confidence:** MEDIUM. The size, interpreter-skew, version-pinning and runtime-usage findings are measured or read from source. Cost in dollars, build time and the CLI version running in each live image are UNKNOWN.

### What the question turned out to be

The brief framed the question as "Python logic + Node-hosted Claude CLI". The measured answer is that **Node does not host the Claude CLI at run time in this fleet.**

- `npm view @anthropic-ai/claude-code` (REPRO, 2026-11-09): version 2.1.319, `bin = { claude: 'bin/claude.exe' }`, no `dependencies`, eight per-platform `optionalDependencies`; `@anthropic-ai/claude-code-linux-x64` is 340 MB unpacked. The npm package is a distribution wrapper for a native binary. The build log line for that step reads `added 2 packages in 6s` (PROD, reconcile build log). The memory note on Node2Shell records "Claude Code 2.1.303 = Bun 1.4.4", meaning the CLI is a compiled Bun binary (REP).
- Two production images already run `claude -p` with **no Node installed**: `kai-gtm-debrief` and `kai-gtm-pod-prep` use `FROM python:3.12-slim` plus `curl -fsSL https://claude.ai/install.sh | bash` (OBS `deploy/kai-debrief-fly/Dockerfile:36`, `deploy/pod-prep-fly/Dockerfile:36`; introduced by commit `9d8afdb1`, 2026-10-08). Debrief runs 8 concurrent Sonnet analysts and an Opus roll-up. In 30 days: debrief 2 of 2 runs exited 0; pod-prep 3 of 4 (PROD `gtm_ops.job_runs`). The cause of the pod-prep failure was not investigated (UNK).
- Every Node-based image's entrypoint runs Python: a daemon (`slack-agent-daemon.py`, `bullseye-daemon.py`, `dm-worker.py`) or `run-due.py`/supercronic running Python and bash runners (OBS, entrypoints). Claude is reached through 27 Python modules that spawn the CLI as a subprocess (OBS, grep of `scripts/`), plus the bash runners. The only in-image use of Node itself is `kai-dm-worker`, which installs `tsx@4` for `or-test.ts` (OBS `deploy/kai-dm-worker-fly/Dockerfile:43`, `scripts/lib/ttt/or_router.py:269`). That module also has an HTTP transport that does not need Node (OBS).

So the real decision is about packaging: base image, Python interpreter version, how the CLI is installed and pinned, and how much boilerplate each image repeats. The job language is not in question.

### G0–G7 ledger

| Gate | Status | Evidence |
|---|---|---|
| G0 Scope | **PASS (redefined)** | Scope: the 28 Dockerfiles under `deploy/` (26 `Dockerfile` + `Dockerfile.draft` + client-platform), with their entrypoints, requirements and base images. Out of scope: kai-dials-api / work-research internals (component C), the 39 ttt-cell apps (one shared Dockerfile, no Claude), and apps on Fly with no deploy dir on this branch (`kai-gtm-directory-sweep`, `kai-gtm-client-review`, `kai-gtm-linkedin`, `dials-pool-*`, `abeyance-*` workers). There is no performance pain. The trigger is a recurring class of correctness and operations incidents caused by the packaging (see the G1 incident table). The G0 early exit to STAY would have applied if only speed had been considered. |
| G1 Baseline | **PARTIAL** | Measured: image sizes, layer attribution, wake-to-job latency, interpreter versions per image, syntax compatibility, deploy frequency, job volumes, edit fan-out, unpinned dependencies. UNKNOWN: build duration, dollar cost per image, CLI version running in each live image (checking needed `fly ssh` and a build-log grep, and the auto-mode classifier denied both), memory peak by base. |
| G2 Alternatives | **PASS** | Table below. Named candidates: Python-only + native CLI; TypeScript job logic beside the CLI; shared base image; status quo with pins. |
| G3 Dependency census | **PARTIAL** | Edges below. A fleet-wide census is a matrix of apps by shared layers, not a list of edges. Live CLI versions and the remote-builder cache are not observable from here (UNK). |
| G4 Independent judge | **SPECIFIED, NOT BUILT** | An image contract judge with seeded broken images (sketch below). About half of it already exists as sweep tests (10 test files parse Dockerfiles or entrypoints). |
| G5 Pilot | **NOT RUN** | One app, defined below. |
| G6 Decision | **NOT AUTHORIZED** | This is a recommendation, not an approval. Kai's sign-off is needed for any deploy. |
| G7 Rollout | **NOT RUN** | App by app, with an abort threshold per app; per-app rollback class R0 or R1 (volume ownership). |

### Baseline

| Metric | Value | Method / grade |
|---|---|---|
| Base images | 13 Dockerfiles `FROM node:22-slim` (Debian bookworm); 14 `FROM python:3.12-slim` (Debian trixie); 1 `python:3.13-slim` (recorder) | OBS, `grep FROM deploy/*/Dockerfile*` |
| Claude CLI install method | 12 `npm install -g @anthropic-ai/claude-code` (unversioned; dm-worker adds `tsx@4`); 2 native `install.sh` (unversioned); 0 pin a CLI version | OBS |
| Images where Node runs anything besides npm | 1 of 13 (kai-dm-worker, for `tsx`) | OBS for dm-worker; INF for the others (no `node`/`npx`/`tsx` call in their Dockerfiles, entrypoints or runners) |
| Python interpreter in production | Node images: **3.11.2** (`python3.11 (3.11.2-6+deb12u9)`, 28 occurrences in build logs). Python images: **3.12**. Recorder: 3.13. Test suite that gates every deploy: laptop **3.13.5**. | PROD (Fly build logs) + OBS |
| Syntax compatibility across those interpreters | 755 tracked `.py` files under scripts/, agents/, deploy/: **1 fails to compile on 3.11** (`scripts/evals/tier2_fanout/score.py:292`, a PEP 701 f-string); 0 fail on 3.12 and 3.13 | REPRO: `python3.11/3.12/3.13 SCRATCH/F_compile_check.py` (compiles in memory, writes nothing) |
| Compressed image size: Node + npm CLI, no browser | 360–588 MB (tammy 360, ops-cases 413, boost 466, market-landscape 466, emailbison 469, slack-agent 508, grooming 524, bullseye 532, dm-worker 588) | PROD, sum of layer sizes in registry manifests |
| Compressed image size: Python + native CLI | debrief 243 MB; pod-prep 726 MB (519 MB of that is Playwright + Chromium) | PROD |
| Compressed image size: Python, no CLI | 43–103 MB (11 apps) | PROD |
| Size of the CLI install layer | npm: **306.1 MB** (grooming, emailbison, boost, market-landscape, client-brain), 267.6 MB (dm-worker, 10-28 build). Native: 167.4 / 177.0 MB, and that layer also holds apt packages, supercronic and glab. Node base layer: 42.7 MB. | PROD, `F_reghist.py` (image config history matched to layers) |
| Wake-to-first-job latency (machine `start` by kai-gtm-ops → `job_runs.started_at`) | Node+CLI: 0.26–4.21 s (ops-cases 0.26, grooming 1.79, emailbison 2.0, market-landscape 2.26, client-brain 2.35, boost 4.21). Python: transcript-sync 1.35, runway-notify 0.49. Python+native CLI: debrief 0.88. | PROD; n=1 per app; `started_at` is truncated to whole seconds, so ±1 s. No material difference between bases. |
| Job runs (30 d) | 10,542 runs across 18 apps. Node+CLI apps: 5,249, of which **5,079 (96.8%) are five hourly gate jobs** with p50 1.4–31.6 s that exit before `claude -p` when nothing is waiting (OBS `allowlist-apply-run.sh:24,33`, `grooming-apply-run.sh:29,41`) | PROD `gtm_ops.job_runs`; "most never call claude" is INF from the code and the short durations |
| Pure-Python work hosted in Node images | `emailbison-sync`: 15 runs, p50 20,062 s (5.6 h), **84.4 compute-hours in 30 days**, all Python. It shares the image with an hourly gate (p50 1.4 s, max 10 s), which is the only job in the app that can call Claude. | PROD |
| Image builds | **310 recorded builds in about 27 days** across 21 apps (history starts 2026-10-13): 194 config overlays, 112 deploys, 2 rollbacks, 2 other. Node-base apps 176, Python-base apps 134. | PROD `fly-fleet.py history --app <a> --limit 500` |
| Edit fan-out of fleet-wide runtime changes | Sonnet-alias pin `f5f5670b`: 12 Dockerfile/entrypoint files. API-billing rule `9d8afdb1`: 10. | OBS `git show --stat` |
| Repeated boilerplate | `ARG SUPERCRONIC_VERSION` in 16 Dockerfiles; glab in 12; Claude trust config (`hasTrustDialogAccepted`) in 10 entrypoints; `unset ANTHROPIC_API_KEY` in 10; gosu drop in 11; `run-due.py` branch in 15; `write-dotenv` in 15. 1,637 Dockerfile lines and 1,356 entrypoint lines (23 entrypoints). | OBS |
| Python dependency pinning | 27 requirements files; **only abeyance-ingest pins `==`**; the rest use `>=`. 36 commits touched them. | OBS |
| Base image pinning | 0 of 28 `FROM` lines pin a digest. No Dockerfile sets an auto-updater switch for the CLI. | OBS |
| Packaging work by agents (30 d) | Out of 67,049 tool calls: 19 Dockerfile edits, 16 entrypoint edits, 6 requirements edits, 323 `fly-fleet.py deploy` commands, 281 fleet read commands, 747 `fly` CLI commands | PROD, telemetry `tool_calls` |
| Closure gaps (baked code that names paths missing from its image) | Node apps baking `.claude/`: 85–104 paths each. Python apps baking all of `scripts/`: 49. Narrow-closure apps: 3–19. Clean: abeyance-ingest, ops-cases, recorder. | REPRO `python3 scripts/fly-fleet.py preflight` |
| Drift vs deployed images | Every recorded app shows 10–515 differing files. **Caveat:** measured against this dirty feature-branch worktree, so it shows branch divergence, not production staleness. | REPRO `fly-fleet.py check` |
| Machine sizes | Node+CLI cron apps 1 GB (emailbison 2 CPU); slack-agent 2 GB; dm-worker 2 CPU/4 GB; tammy 2 CPU/2 GB; debrief 4 CPU/4 GB (8 concurrent `claude -p`); Python-only 256 MB–1 GB | PROD `fly machine list --json` |
| Wake-mode apps | 16 machines carry `SCHEDULE_MODE=wake`. Memory says 12 as of 10-13 (REP); clickup-pipeline was moved back to always-on (OBS fly.toml comment). | PROD |
| Dollar cost | **UNK.** Memory reports about $53/month idle for about 11 always-on apps before wake mode (REP). No per-image storage or build cost was measured. | — |
| Build duration | **UNK** (not recorded by fly-fleet). The npm CLI layer was CACHED in most builds seen; when rebuilt it took about 6 s. | PROD (partial) |

**Incidents caused by the packaging shape (REPORTED unless marked):**

| Incident | Mechanism | Source |
|---|---|---|
| 682 sub-agent runs on Sonnet 5 instead of 5.5, with no error | The `sonnet` alias resolves by CLI version and nothing pinned the version; fixed with an env pin in every image | memory `sonnet-alias-pin.md` |
| Brotli CVE fix missed in kai-dm-worker | An unchanged `>=` requirements file reused a cached pip layer | memory `node2shell-brotli-exposure.md`; commit `bd413231` |
| One CVE, three runtimes to patch | Node <22.23.4, Bun in the CLI, and Python Brotli were all affected; Node images had all three | same memory |
| 3 images stamped no heartbeat | psycopg2 was missing from the per-image requirements, and cron-run.sh swallows that error by design | commit `80c31c5e` (OBS) |
| Analyst data degraded silently | rapidfuzz and scipy were missing from per-image requirements (documented in comments) | OBS `deploy/grooming-fly/requirements.txt`; commit `744cd7c7` |
| An image cloned from grooming would "write blind" | The skill's required judgment files were not in the closure (9 of 14 required paths present) | commit `068e4abf` (OBS message) |

### Alternatives

| Option | Expected gain and evidence | Cost / risk | How to falsify |
|---|---|---|---|
| **STAY** | No work. Cold start is fine (PROD) and job failures are not linked to the base image (PROD). | Keeps three interpreters (3.11/3.12/3.13), unpinned CLI and libraries, a Node patch surface used by one image, and fan-out edits of 10–12 files. The incident class above recurs. | A quarter with no packaging-caused incident and no interpreter-skew failure. |
| **OPTIMIZE A: pin** (CLI version on npm or native installer; a shared `constraints.txt` with `==` pins, or a lock, for all images; base digests) | Removes the mechanism behind the Sonnet and Brotli incidents: same commit gives same versions. About 30 one-line edits. | Pins must be bumped deliberately, or security fixes stop arriving. That needs a scheduled bump job and an inbox item. | Rebuild one app twice on different days and compare `claude --version` and `pip freeze`. Today they can differ (INF from unpinned installs; live versions UNK). |
| **OPTIMIZE B: drop Node from 11 images** (`python:3.12-slim` + native CLI + gosu user, as in debrief) | One Python version in production (3.12). The test interpreter is 3.13, which is still a gap. Roughly 170–350 MB smaller per image: the npm layer (306) and Node base (43) against the native layer (≤177). This is INF because the comparison is across different apps. One fewer runtime to patch. | Each conversion changes uid/gid of the job user, so files on the volume change owner. Mitigated: all 11 gosu entrypoints `chown -R` their /data paths at boot (OBS). Ten sweep tests parse Dockerfile text and may need pattern updates. kai-dm-worker keeps Node for `tsx` or moves to `or_router`'s HTTP transport. | Pilot app: runs exit 0, heartbeats stamp, outputs match, wake-to-job ≤5 s, auth method is the OAuth token. |
| **OPTIMIZE C: generate Dockerfiles/entrypoints from one template** (per-app manifest: closure list, user, Claude yes/no, Chromium yes/no) | Fleet-wide changes become one edit instead of 10–12 (OBS fan-out). Keeps one image per app. | The generator becomes something fly-fleet must also understand. Same propose-then-apply rule as other generated config. | Count files touched by the next fleet-wide change. |
| **ISOLATE: shared runtime base image** (`registry.fly.io/<base>:<tag>` with Python + CLI + supercronic + glab + gosu; each app adds its closure) | Layer reuse; one place to patch the CVE class. | fly-fleet's closure and staleness model reads each app's Dockerfile and has no concept of a base the fleet owns; `check` and the overlay rebuild would need to track the base digest (INF from `fly-fleet.py` design). A new cross-app edge: rebuilding the base re-images every app. Remote-builder access to a private base is UNK. | Only worth it if C plus pins still leave a measured patching burden. |
| **PARTIAL PORT: job logic to TypeScript beside the CLI** | No measured gain. The CLI is a native binary, so TS does not share a process with it. Agent SDKs in both languages start the CLI as a subprocess (INF from vendor architecture, not verified here). 209,773 lines of Python under `scripts/` (OBS `wc -l`) and 755 Python files would need porting. | Very large. Every judgment and data helper (`ttt`, cold-email features, evals) is Python. | — (rejected) |
| **PARTIAL PORT: Python-only** | This is OPTIMIZE B. The fleet already has two Python + native-binary images. | — | — |
| **FULL MIGRATION** | None. | — | Rejected. |

**Hard constraint (applied throughout):** Claude runs only as `claude -p` with `CLAUDE_CODE_OAUTH_TOKEN`. API-key variables are scrubbed by `scripts/lib/claude_billing.py` and by 10 entrypoints (OBS). Every option above keeps the CLI and that scrub. None introduces an SDK that needs an API key.

### Dependency census (edges for the packaging change)

| ID | From → To | Dir | Layer | Contract | Evidence | Severity | Disposition |
|---|---|---|---|---|---|---|---|
| E1 | Python jobs → `claude` CLI | OUT | interface | argv, stdout/JSON, exit code, env (OAuth token, `ANTHROPIC_DEFAULT_SONNET_MODEL`), non-root user for `bypassPermissions` | 27 Python modules + bash runners (OBS); the root refusal is REP (Dockerfile comments, `068e4abf`) | High | preserved: same binary, different install path |
| E2 | Image build → npm registry / `claude.ai/install.sh` | OUT | supply chain | unversioned "latest" at build time | OBS | High | pin (OPTIMIZE A) |
| E3 | Image build → PyPI | OUT | supply chain | `>=` ranges in 26 of 27 files | OBS | High | constraints file |
| E4 | Image build → Docker Hub `node:22-slim` / `python:3.12-slim` | OUT | supply chain | floating tags, no digest | OBS | Medium | pin digest + scheduled bump |
| E5 | Image build → Fly remote builder cache | OUT | ops | layer reuse decides which versions ship | REP (Brotli); exact semantics UNK | High | pins make cache reuse harmless |
| E6 | Image build → GitHub supercronic, GitLab glab | OUT | supply chain | pinned versions, no checksum (Clay CLI is sha256-pinned) | OBS | Low | add checksums |
| E7 | `fly-fleet.py` (check/deploy/overlay/preflight) → Dockerfile `COPY` lines + `.dockerignore` | IN | ops tooling | closure derived from Dockerfile text; overlay rebuilds "what last shipped" | OBS runbook, CLAUDE.md | High | must keep working after any template or base change |
| E8 | `kai-gtm-ops` `wake-due.py` → each app's baked `fly.toml` + crontab, per-app wake tokens | IN | runtime | starts stopped machines on schedule | REP memory, PROD machine events | Medium | unaffected by base change |
| E9 | Reconcile launchd (06:30, 08:45) → overlay deploys | IN | ops | 194 overlays in about 27 days | PROD | High | each overlay is a full image build, so pins matter here |
| E10 | 10 sweep tests → Dockerfile/entrypoint text (`test_sonnet_pin`, `test_claude_billing`, `test_wake_schedule`, `test_heartbeat_check`, `test_fly_secrets`, `test_fly_fleet_overlay`, …) | IN | tests | regexes over Dockerfile and entrypoint text | OBS | Medium | adapt with the change; they are part of the judge |
| E11 | Job user ↔ `/data` volume files (run-due state, `~/.gtm-daily`, transcripts) | SHARED | state | file ownership by uid | OBS chown in 11 entrypoints | Medium | uid may change, so rollback class R1 |
| E12 | All images → `gtm_ops.job_runs` heartbeat | SHARED | data | needs a psycopg driver in every image | OBS `80c31c5e` | Medium | judge item |
| E13 | Baked `scripts/ config/ .claude/` closure | SHARED | code | 50–2,164 files per image; a client added to config needs a redeploy | REPRO `fly-fleet list` | High | unchanged by this decision |
| E14 | kai-dm-worker → Node `tsx` → `or-test.ts` | OUT | runtime | the only real Node runtime use | OBS | Low | keep Node in this image, or switch to `or_router` HTTP |
| E15 | Recorder hooks / `setup-agent-transcripts.sh` → CLI's `~/.claude` | OUT | ops | transcript and hook paths under the job user's HOME | OBS | Low | preserved |
| E16 | Authority ledger → Fly secrets per app | IN | security | secret names, not images | OBS CLAUDE.md | Low | unaffected |
| E17 | Apps on Fly with no deploy dir on this branch (directory-sweep, client-review, linkedin, dials-pool-*, abeyance-*) | ? | ops | unknown Dockerfiles | PROD `fly apps list` | **UNK** | must be read from their branches before a fleet-wide change |

### Judge sketch (image contract, language-neutral)

Run against an image (`fly machine run <image> --entrypoint …` on a throwaway machine, or locally) and against seeded broken images:

1. `claude --version` equals the pinned version. *Broken:* unpinned build. Must fail.
2. `claude -p 'reply OK' --output-format json` as the job user: `rc=0`, and the run used the OAuth token, not an API key (`claude auth status` or the JSON `modelUsage` has the Sonnet 5.5 model id). *Broken:* image with `ANTHROPIC_API_KEY` set; image running as root with `bypassPermissions`. Both must fail.
3. `python3 --version` matches the version the test suite ran on. *Broken:* bookworm `python3`. Must fail.
4. Import closure: `python3 -c` imports every module each crontab runner imports, including psycopg (heartbeat), rapidfuzz and scipy where listed. *Broken:* image without psycopg2. Must fail (the existing `test_heartbeat_check` covers part of this).
5. `pip freeze` matches the constraints file exactly.
6. `fly-fleet.py preflight` for the app reports no more missing paths than the incumbent.
7. Production check: one real scheduled wake, then exit 0, heartbeat stamped in `gtm_ops.job_runs`, and output compared with the previous run's shape (for example the GitLab doc diff for market-landscape).

Tamper rule: judge items 1–6 live in `scripts/tests/` and are changed in a separate commit from the image change.

### Smallest valuable pilot

- **App:** `kai-gtm-market-landscape`. It is representative: a long `claude -p` with `bypassPermissions` as a non-root user (p50 1,000 s), wake mode, Python plus CLI, 19 of 19 runs exit 0 in 30 days. It runs once each weekday. Its output is a GitLab commit per client, which can be reviewed and reverted.
- **Change:** `FROM python:3.12-slim` + native installer at a pinned version + the same gosu user + constraints-pinned requirements. Closure, crontab and secrets unchanged.
- **Success, declared in advance:** judge items 1–7 pass; 5 consecutive scheduled runs exit 0 with heartbeats; wake-to-job ≤5 s; compressed image at least 150 MB smaller; no new error category in `fly logs`.
- **Abort:** any run fails for a runtime reason (missing binary or module, permission refusal, API-key auth), or a missing-path count above the incumbent's.
- **Rollback:** R1. Redeploy the previous commit with `fly-fleet.py deploy`; the entrypoint's `chown -R` restores volume ownership.
- **Do OPTIMIZE A (pins) first.** It applies to every image regardless of base and is cheaper than the pilot.

### Revisit triggers

- Another incident from an unpinned CLI, library or base (the third of its kind).
- A job needs a Node library at run time (then Node is a real dependency for that app).
- The CLI stops shipping a native installer or drops the npm wrapper.
- The share of apps that bake broad closures changes, or a shared-image proposal comes up for the 39 ttt-cells.
- Measured cost data (build minutes, registry storage) becomes available.

---

## Part 2 — Blank-slate fit

**Workload, as it runs today (PROD/OBS):** scheduled or event-driven batch jobs on stopped-between-runs machines. Each job is mostly I/O against ClickUp, Neon, GitLab, Gmail, Slack and Bison, with heavy data shaping. Some jobs end in one or more headless agent runs (`claude -p`, up to 8 concurrent) whose output Python checks, parses and writes. Volume: about 10.5k runs per month, 97% of them short gates. One 5.6-hour ETL. Boot latency does not matter (1–4 s against job durations of 30 s to hours). The CLI must run on the subscription.

**If built today:** Python job logic, a single `python:3.12-slim`-family image recipe, the native Claude binary at a pinned version, a lockfile, and one generated Dockerfile/entrypoint template per app. Reasons:

- Python fits the data and evaluation work (the `ttt` helper library, scipy and rapidfuzz features, the evals). That is OBS from what the code does. "Better" as a judgment is INF.
- The CLI is a native binary. The host language for the orchestration code makes no difference to how the agent is invoked, because both TypeScript and Python reach it through a subprocess (OBS for this repo; INF for the SDKs).
- Node adds nothing at run time for 12 of 13 images (OBS/INF above). It adds a patch surface (REP Node2Shell) and, through Debian bookworm, a second production Python version (PROD).
- One image per app is defensible because Fly secrets and volumes are per app anyway, and a narrow closure (the `ops-fly` pattern, 69 files) blocks shipping another session's unfinished work (OBS Dockerfile comment). The repeated per-app boilerplate is not defensible; generating it from one template removes the 10–12-file fan-out.

**Same as the gate's conclusion?** Same language (Python) and the same direction (OPTIMIZE packaging). The gate got there only after I extended it: G0 has no packaging decision object, G1 has no metrics for version determinism or interpreter skew, and G2's language prompts ("TypeScript for evented I/O…") point at the wrong variable. The blank-slate answer and the gate agree because no language change was justified. They do not agree because the gate measured the fit question. The gate priced switching cost correctly for the TypeScript option. On its own text it could not express "remove a runtime that hosts no code", which is the main finding.

---

## Part 3 — Framework friction log

### Gate by gate

- **G0 (scope).** *Blocked the right framing.* The template asks for "component, entry points, current language/runtime, boundary" and "source language". This question covers 28 Dockerfiles, 3 Python versions, 2 CLI install methods and about 20 apps, so there is no single component or source language. I had to redefine scope as "the packaging layer across apps". *Wrong-verdict risk:* the early exit ("incumbent meets requirements, no costly risk emerging → STAY") would fire on the measured performance (cold start fine, no SLO breach). The costs here are latent correctness drift. Each incident was fixed locally (alias pin, Brotli pin, psycopg2 add), so no single dated "symptom" exists. G0 lists "a correctness problem" as a trigger but has no rule for a recurring *class* of incidents spread across components.
- **G1 (baseline).** *Mostly the wrong metrics.* p50/p95/p99, throughput and CPU do not apply. What mattered: same commit → same versions? Which interpreter runs in production versus in the test gate? Runtimes per image (patch surface)? Files per fleet-wide change? Layer attribution of image size? The template's "Delivery and operational burden" row has no method. I invented the edit-fan-out measure (`git show --stat` on fleet-wide commits) and the interpreter-skew check (compile all files under each production interpreter). The rule "compare on identical workloads" was impossible for image size: no two apps share a closure, so the Node-versus-native size difference is INF, not REPRO. The framework has no fallback such as "same-app A/B required at G5".
- **G2 (alternatives).** *Helpful structure, misleading prompts.* The cheap-fixes-first ordering is correct here: pins are the highest-value change. But the language hints steer toward choosing a language for the job logic. The decisive question was a **runtime census**: what does each runtime in the artifact actually execute, at build time versus run time? The framework never asks it. Without it the "Python vs TypeScript beside the CLI" framing sounds reasonable. The economics formula needs costs I could not get (build minutes, storage), and the framework does not say what to do when the cost side is UNKNOWN but the risk side has incident evidence.
- **G3 (census).** *Partly works.* The edge format helped and surfaced E5 (builder cache) and E11 (uid/volume ownership), which I would otherwise have missed. Gaps: (a) a fleet census is a **matrix** (apps × shared layers), and listing it as edges either repeats rows 20 times or hides per-app differences; (b) **build-time and supply-chain edges** (registries, curl|bash installers, cache reuse) caused most of the real incidents, but they appear only as "lockfiles" in the Operations row; (c) apps that exist in production but not on the analysed branch (E17) are a census hole. The framework's "search is not proof of absence" covers it in principle, but there is no "deployed-but-unsourced" category.
- **G4 (judge).** *Maps well once translated.* "Language-neutral harness + deliberately broken implementations" becomes "image contract tests + seeded broken images", which is a good discipline. The text assumes behavioural parity of code. For packaging, the judge is about environment invariants (version, user, auth method, import closure). The framework gives no example of this, so an agent following it literally would look for code fixtures that do not exist.
- **G5 (pilot).** *Fine for one app.* The rule "don't pick a toy slice" was useful: it ruled out piloting on a 2-second gate job.
- **G6 (verdict).** *Vocabulary gap.* Removing a runtime that hosts no code is not STAY, not a port and not quite ISOLATE. I used OPTIMIZE because G2 lists "packaging and deployment fixes" under it. A reader seeing "OPTIMIZE" would expect profiling work, not a base-image change across 11 apps.
- **G7 (rollout).** *Partly applicable.* Canary percentages and traffic shifting do not exist for cron apps. The rollout unit is "apps converted, one at a time", with an abort rule per app. The R0–R3 classes worked: volume ownership made this R1, not R0, a point I would otherwise have glossed over.

### Evidence and process friction

- The evidence grades worked. Two ambiguities: registry manifest and build-log reads are production records I did not create (I used PRODUCTION OBSERVED), and some evidence was **blocked by policy**. The auto-mode classifier denied `fly ssh ps` on a running machine and a grep of the reconcile build log, so the live CLI version per image stays UNKNOWN. UNKNOWN does not distinguish "nobody looked" from "looking was refused", and the two call for different next steps.
- The skill says "fill four templates". For a fleet question, the DEPENDENCY-CENSUS and PARITY templates repeat each other. A condensed single document (this one) was more usable.
- The prior assessments all landed STAY with G1 blocked because they read only source. With production access the same framework produced a substantive finding, but only because I measured outside its metric list. The framework's output quality depends on the assessor improvising G1.

### Can the framework express a fleet-wide, multi-component packaging question?

**Not as written.** It assumes one component, one source language and a candidate target language. It can carry this question only with three extensions I had to make: (1) the decision object is a packaging layer shared across apps; (2) the census is a matrix with build-time edges; (3) the verdict needs a "re-package / remove runtime" category. Without those, an assessor following the text either picks one app (missing the fan-out, interpreter-skew and patch-surface costs, which only exist at fleet level) or reaches STAY through the G0 early exit.

### Proposed changes, ranked by impact

1. **Add a mandatory runtime census to G0/G1.** Rule text: *"For every runtime and interpreter present in the deployed artifact, record (a) what executes on it at run time, from the entrypoint exec chain and a process list, (b) what uses it only at build time, (c) its version in production and in the test gate. A runtime with no run-time use is a finding in itself."* This alone would have turned the question around in the first step.
2. **Add a decision-object field with values `component | packaging layer | fleet topology`**, plus a matrix census template (rows = apps, columns = base, interpreter version, CLI install and pin, closure size, preflight gaps, secrets manifest, volume user). Allow G5/G7 units to be "apps".
3. **Add incident-class recurrence as a G0 trigger.** Rule text: *"Two or more incidents in 90 days from the same mechanism (e.g. an unpinned version, a missing dependency in one image), even if each was fixed locally, count as a measurable correctness requirement."* This prevents the false STAY.
4. **Add packaging metrics to the G1 template, each with a method:** version determinism (rebuild twice and diff `--version`/`pip freeze`), interpreter skew (compile and import under each production interpreter), patch surface (runtimes per image), change fan-out (files touched by the last N fleet-wide commits), image size by layer (registry manifest + config history), boot-to-work latency (platform start event to job heartbeat).
5. **Add a build-time / supply-chain layer to DEPENDENCIES.md**: registries, installer scripts, floating base tags, builder cache semantics, checksum presence. Severity defaults to High when the version is unpinned.
6. **Add a verdict modifier or category for re-packaging** ("RE-PACKAGE: same language, change base, runtime or distribution"), or explicitly state in FRAMEWORK.md that this is OPTIMIZE and how it differs from profiling-driven OPTIMIZE.
7. **Add an evidence grade `BLOCKED (policy)`** distinct from UNKNOWN, with a required "who can unblock" field.
8. **Give G4 a non-code judge example**: an environment-contract judge with seeded broken artifacts (wrong version, wrong user, credential present, module missing).
9. **Add a blank-slate fit section to the assessment template** (workload shape → best-fit runtime), separate from switching cost. Then a STAY can say "fit is poor but switching cost dominates", and readers can tell that apart from "fit is fine".
10. **Add a fallback for G1 comparability**: when identical workloads do not exist across alternatives (different apps), mark cross-app comparisons INF and require a same-app A/B in the pilot before any quantitative claim.
