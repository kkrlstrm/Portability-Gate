# Portability Gate — production field run, 2026-11-09

> The recommendations in section 4 were applied in Portability Gate v0.2 (FRAMEWORK.md, DEPENDENCIES.md, VALIDATION.md, PROBES.md, templates). Identifiers of people, keys and credential locations have been removed from these copies.

Six components of the kai-gtm-agents production system were assessed with Portability Gate v0.1 (`skill/SKILL.md` + `FRAMEWORK.md`), read-only, with production evidence where it was safe to collect. Unlike the 2026-11-07 run (GitHub source only), these assessments measured: telemetry, Fly Prometheus, `/proc`, Neon consumption, `sync_log`, launchd logs, local profiling and seeded-mutant runs. Full reports: `A-hook-stack.md`, `B-cc-logger.md`, `C-dials-api.md`, `D-bison-sync.md`, `E-corpus-features.md`, `F-runtime-topology.md`.

Key numbers below were re-checked by the orchestrating session where marked ✓.

## 1. Outcomes

| ID | Component | Workload shape | Language decision | What actually needs doing | Deciding evidence |
|---|---|---|---|---|---|
| A | Synchronous Claude Code hook stack | process per tool call, parallel hooks | STAY (Python) | Reconfigure: `async: true` for recording hooks; lazy-import `httpx` in coord Read hook | Read hooks add 118 ms p50 to a 149 ms call; Python spawn 19.3 ms vs 1.8 ms floor; hooks run in parallel, so porting the guard alone gains ≈0 on the critical path |
| B | cc-logger | always-on local HTTP receiver → Neon | STAY (Python) | Redesign in Python: local spool + batched shipper; start without the DB; count drops in `/healthz` | ✓ 189,939 of ~873k hook POSTs returned 503 since May (181,577 in one outage); 0.58 % tool calls missing rows; long sessions keep 7.5 % of narration; HTTP path 0.6 ms, CPU 0.13 % |
| C | kai-dials-api (Fly) | always-on control plane + scheduler loop | STAY (Python) | Fix the reconcile query; give the API its own slim image | ✓ `reconcile()` reads all 1,848 job docs (11.8 MB) every 20 s → ≈50 GB/day into the machine from Neon regardless of load (8 requests: 50.4 GB); peak RSS 410 MB on 512 MB VM; API runs the 506 MB worker image incl. 258 MB of Claude CLI it never uses |
| D | Email Bison sync | I/O-bound daily batch | STAY (Python + bash) | Ops first: stop the 08:45 reconcile deploying over a running job; 404 not retried; `warn`→`log` on the retrieval refresh; drop disabled endpoints from fanout; per-phase timing | ✓ median runtime 157 → 312 min in ~60 days; ✓ 3 of the last 18 weekday runs killed by Fly releases at 07:51–07:53; fanout failed 13/13 completed runs (5 disabled client endpoints); CPU ≈13 % of one vCPU |
| E | Cold-email corpus report + `cold_email_features` | offline batch, hand-launched | STAY (Python), no Rust | Widen the regression fingerprint to every published feature; correct the "hours" docstring | Feature extraction 194 µs/row ≈ 65 s total (5–13 % of a refresh); the rest is Neon→Berlin transfer; last full refresh took ~33 min, not hours; regression check missed 4 of 7 seeded mutants incl. `has_stat`, `hard_cta` |
| F | Fleet runtime topology (Python jobs in Node images) | packaging across ~20 apps | STAY (Python) | Repackage: Python base + native Claude installer (as debrief and pod-prep already do ✓); pin the CLI; one Python version | Node runs no code at run time except in kai-dm-worker; 3 Python versions (3.11 in Node images, 3.12, 3.13 test gate), 1 file fails on 3.11; CLI unpinned in 14 images; Node+CLI images 360–588 MB vs 243 MB for Python + native CLI |

**Language decision: no port in 6 of 6.** That agrees with the 2026-11-07 run. The difference is the reason: this time the "no" is measured (critical-path composition in A, an Amdahl ceiling in E, a query shape in C, wait-bound time in D), not a default caused by missing evidence.

**But every component needed work, and none of that work was a language change.** The gate's verdict line ("STAY" / "OPTIMIZE") hid it in all six.

## 2. Production findings (none applied — each needs Kai's decision)

Ranked by consequence:

1. **Bison sync is being killed by deploys and fanout is failing every day** (D). Client DBs were 4 days stale on the day of the run. The runtime is approaching the 08:45 CET reconcile window, and a killed run widens the next run's window. A real new fanout failure now looks identical to the daily one.
2. **Master DB owner password hard-coded in two tracked files** ✓ (paths withheld from this repository; used as the default when the env var is unset). The repo is mirrored to GitHub.
3. **dials-api pulls ≈50 GB/day from Neon to act on zero jobs** (C), growing with job history (40 → 50 GB/day in 9 days), and the 20 s loop keeps the research project's Neon compute from suspending (share of that INFERRED). Peak memory is 410 of 512 MB and rising with the same scan.
4. **cc-logger loses data and reports healthy** (B). Its output feeds RunTune, agent-guard-review and every telemetry-based decision, so the loss biases other measurements.
5. **Cold-email regression check is insensitive** (E): the "enforcement and measurement cannot drift" contract rests on a check that misses 4 of 7 deliberate breaks.
6. **Fleet runs three Python versions and an unpinned Claude CLI** (F); the recurring incident class (Sonnet alias, Brotli, missing psycopg2) comes from this.
7. **Read-tool hook latency** (A): about 79 % of a median Read call is hook time; recorders can go async.

## 3. What the run says about the framework

### What worked
- **Evidence grades.** They kept laptop reproductions, repo claims and production records apart in every report, and forced contradictions (e.g. 35,926 vs 32,811 DiskFull drops) to be stated, not smoothed.
- **"Cheapest fix first" + "no 'Python is slow' without workload evidence".** This stopped Go/Rust proposals in A, C and E, each of which looked attractive on a local benchmark.
- **The multi-layer census (G3).** It found the edges that actually block a port: regex dialect shared with replay tools (A, E), runtime file-path imports (C), three live writers at different versions (B), build-time supply chain (F).
- **Seeded-mutant judge test (G4).** The single most productive check in the run: it found real defects in E and D even though no migration was proposed.

### Where it failed (patterns across 3+ reports)

1. **The early-exit STAY would have passed broken components.** It fires when nobody reports pain and the component says it is healthy. That describes B (`/healthz` ok while dropping data), C (no complaint, 50 GB/day) and F (fast boots, recurring incidents). E's trigger was the opposite case: a documented symptom ("hours") that was 6x wrong. G0 checks neither direction.
2. **One verdict cannot carry the result.** All six reports had to put the real recommendation in side notes to a STAY/OPTIMIZE line. The actions they needed have no name in the framework: reconfigure execution model (A), redesign in the same language (B), fix a query (C), operational change (D), harden an existing judge (E), repackage (F).
3. **G1 is shaped for request-path speed.** The deciding metrics were none of p50/p95/p99, throughput or RSS: critical-path cost against a control group (A), loss rate against an independent record (B), bytes moved into a dependency and growth with stored state (C), run-time trend and completion rate (D), wall-time decomposition and an Amdahl ceiling (E), a census of which runtime executes code (F). Every assessor invented its own metric.
4. **Measurement traps the framework does not warn about.** `duration_ms` is quantized to whole seconds (A); warehouse timestamps are assigned by the worker, so they measure its ceiling, not the load (B); client-side latency is mostly the Berlin→iad network (C); Fly logs hold ~2.5 h, so "no other caller seen" means little (C).
5. **Judges are tied to language change.** "An unchanged implementation need not commission a new judge" would have skipped the most valuable finding in E. And in-language changes that alter ordering, durability or failure behaviour (A's async, B's spool, C's query) need a judge as much as a port does.
6. **The unit of analysis is one component in one language.** A is a stack of parallel hooks across three repos, B is three deployments writing one schema, F is a fleet. Each assessor had to redefine scope.
7. **The quality of the answer depended on the assessor improvising G1.** The framework supplied the discipline; the findings came from probes it did not ask for.

### The question it does not answer
You built this to ask "once in production, is Python the best language for this work?" The framework answers a narrower question: "is migration from the current language justified?" Those diverge exactly where switching cost is high. Only A had a different blank-slate answer (a compiled binary or a resident daemon for the PreToolUse decision path, async recorders); the gate correctly priced the switch as not worth it. The framework had nowhere to record "fit is poor, switching cost dominates" separately from "fit is fine", so a reader of a STAY cannot tell which one it is.

## 4. Recommended framework changes

Ranked by how many verdicts in this run they would have changed or clarified.

1. **Three-part output.** Replace the single verdict with:
   - `language_decision`: STAY / PARTIAL PORT / FULL MIGRATION / INVESTIGATE (with `migration_readiness`: NOT PURSUED / BLOCKED / ASSESSABLE / PILOT APPROVED / ROLLOUT APPROVED);
   - `engineering_actions[]`: each typed (below), with its own readiness, threshold and rollback class;
   - `fit_note`: blank-slate best fit for the workload, and whether the gap to the incumbent is priced out by switching cost.
   The headline shows all three.
2. **Replace the early exit with a minimum evidence sweep.** A STAY by early exit requires: (a) the trigger, if any, verified (REPRODUCED or PRODUCTION OBSERVED; a documented symptom is REPORTED until checked); (b) one reconciliation of the component's output against an independent record; (c) ≥7 days of resource trend including memory against its limit and network in/out; (d) one cost figure from each stateful dependency; (e) an incident-recurrence check (≥2 incidents from one mechanism in 90 days counts as a requirement). Without these, the verdict is `STAY — unmeasured`, with the missing items listed.
3. **Workload-shape baseline profiles.** G1 picks a profile and fills its required rows:
   - *request path*: server vs network time split, p50/p99, error rate;
   - *process per call*: spawn floor, import cost, composition with siblings (parallel → max), critical-path gain;
   - *always-on sidecar / recorder*: caller-blocking vs completion latency, loss rate vs independent record, freshness lag, time to detect;
   - *batch*: run-time trend, completion rate, deadline, wall-time decomposition by bound (network / DB server / CPU / disk / external API), Amdahl ceiling;
   - *packaging*: runtime census (what executes where, build vs run time), version determinism, interpreter skew, image size by layer, change fan-out.
   Plus two rules for every metric: state how it isolates the component and its resolution (coarser than the effect = UNKNOWN, not zero), and state where each timestamp or counter is assigned.
4. **Name the in-language actions.** Add action types RECONFIGURE (execution model, config only), REDESIGN (same language, different architecture), OPTIMIZE (query, algorithm, data movement), REPACKAGE (base, runtime, distribution), HARDEN-JUDGE. ISOLATE stays for a hot path behind a stable contract.
5. **Tie G4 to observable-contract change, not language change.** Any action that changes ordering, timing, durability or failure behaviour needs a judge. Separately, run seeded-mutant sensitivity on any existing check that a binding contract relies on, even for STAY, and report detected/seeded.
6. **Proportionality by rollback class and cadence.** R0-config needs before/after metric, abort signal, revert step. An offline batch run ≤ monthly with no waiting user needs G1 decomposition + G2 ceiling + consumer list; G5/G7 N/A by rule.
7. **Decision object field.** `component | stack | deployment set | packaging layer | fleet`, with a matrix census for the last two, a deployment-instances field (`where, version/SHA, reader|writer`), and a provenance check (can each deployed artifact be mapped to a source SHA?).
8. **Census layers to add to DEPENDENCIES.md.** Embedded-language semantics (regex dialect, DSLs, number/date formatting) and who else evaluates them; build-time / supply-chain edges; distribution channels (team packages, baked images); generic shared tables keyed by string prefix; log/trace retention window on every "not found" claim; deployed-but-unsourced apps; dynamic file-path imports (`spec_from_file_location`).
9. **Evidence grade qualifiers.** `REPRODUCED (off-site)` vs `(in environment)`; `BLOCKED (policy)` with who can unblock, distinct from UNKNOWN; `SEARCHED-NOT-FOUND (scope, window)`. Extrapolations from micro-measurements are INFERRED with the scaling assumption stated and cross-checked against one production observation.
10. **Ship the probes as tooling.** The measurements that decided this run were improvised scripts: a reconcile helper (join component records to an independent source by ID → missing rate, lag percentiles), a wall-time decomposition harness, a runtime census for container images, a hook critical-path differential, a platform cost sweep (Fly Prometheus, `/proc`, Neon consumption). Packaged as optional adapters, they make G1 repeatable instead of assessor-dependent.

## 5. Is it ready to trust in production?

- **Its "do not migrate" answers: yes, with the changes above.** All six held up under measurement, and the reasons were sound.
- **Its "STAY" as a statement that nothing needs doing: no.** In this run, STAY would have hidden real defects in at least three components.
- **Its "migrate" answers: untested.** In two field runs (9 components) it has never seen a case where a port was right. Before trusting a positive verdict, calibrate it on a known-positive case. The best candidate from this run is A's PreToolUse decision path (process per call, a measured 19 ms interpreter floor, a contract that fits stdin/stdout/exit codes). The regex dialect edge in A is the main obstacle.
