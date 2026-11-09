# E — Cold-email corpus report + feature extractor (E-corpus-features)

Assessment ID PG-FIELD-E · 2026-11-09 · assessor: Claude (sub-agent, read-only) · repo `kai-gtm-agents` @ `9190c0d0` (branch `feat/worker-runtime-fly`; the four component files are unmodified in the working tree; last commit touching them `c758a74a`, 2026-10-26).

Harness and raw outputs: `SCRATCH/e_harness/` (scripts `pull_bench.py`, `pull_cpu.py`, `serialize_probe.py`, `parallel_probe.py`, `profile_features.py`, `regex_split.py`, `mem_probe.py`, `judge_mutation.py`; results `pull_bench.json`, `profile_results.json`, `cprofile_*.txt`, `judge_mutation.json`, `regression_offline.txt`). `sample_p50.pkl` and `draft_body.txt` hold real email text and lead titles; they are local to SCRATCH and can be deleted.

Environment for every REPRODUCED number: Apple M5 Pro, 18 cores, 48 GiB, macOS, Python 3.13.5 (framework build), psycopg2 2.9.11, rapidfuzz 3.13.0. Neon master is in `us-east-1` (PG 17.11); laptop in Berlin; TCP connect to the Neon host 0.10–0.24 s (5 runs, `nc -z`).

Side effects of this assessment: SELECT / EXPLAIN ANALYZE queries on master Neon and the telemetry warehouse; ~65K rows read in total. Running pytest once without `-p no:cacheprovider` may have updated the git-ignored `REPO/.pytest_cache/`, and Python wrote `__pycache__` bytecode for imported modules (both git-ignored). No repo file was edited. The report script itself was **not** run: with no cache in `/tmp`, even a plain run pulls the corpus and writes `/tmp/cold_email_corpus.pkl`.

---

## Part 1 — Assessment

**Current recommendation: STAY in Python.** Also do one small piece of OPTIMIZE work, and do it because the judge has a gap, not for speed: make the regression fingerprint cover every feature (details below).
**Migration readiness: BLOCKED.** There is no performance case, and the existing judge missed 4 of 7 seeded defects.
**Confidence: HIGH** that a compiled hot path is not justified. The extractor is about 5–13% of a full refresh, and the rest is network transfer.

### The headline finding

The question assumed the multi-hour runtime might be CPU-bound feature extraction. It is not. The documented "HOURS" is stale:

| Phase of `--refresh` (full corpus, 337,097 rows) | Evidence | Wall time |
|---|---|---|
| Keyset pull, 68 chunks × 5,000 rows | REPRODUCED 9 serial chunks: median 9.95 s, range 4.52–25.25 s. Extrapolated (INFERRED) by chunk count: 11.3 min (5.1–28.6). By bytes, 468.7 MB of body at a median of 0.58 MB/s (range 0.39–1.27): 13.5 min (6.2–20.0) | **~6–29 min, central ~12–14 min** |
| of which: server execution, including detoast and serialization | REPRODUCED `EXPLAIN (ANALYZE, SERIALIZE)`: 192–440 ms per chunk (serialization 10–21 ms for ~7 MB), against 10–12 s to actually fetch the same chunk | ~2–4% of pull time |
| of which: client CPU, psycopg2 decode | REPRODUCED `process_time`: 0.04 s per 5,000-row chunk | <1% |
| `title_family_map` load (for `to_family`) | REPRODUCED 9.83 s (60,004 rows) | ~10 s |
| `to_family` per unique title | REPRODUCED 0.01 ms/title (1,921 titles) | <1 s |
| Checkpoints (pickle of the whole list every 5 chunks) | REPRODUCED pickle dumps+write 1.56 GB/s on 7 MB. INFERRED ~3.3 GB serialized in total over 13 checkpoints | ~2–10 s |
| `analyze()` feature extraction | REPRODUCED 193.8 µs/row (5,161 rows/s, 5 repeats, spread <3%); golden set 189.5 µs/row. ×337,097 = INFERRED 65 s | **~65 s** |
| Three report sections | REPRODUCED on 4,937 rows: 2.9 + 10.3 + 3.5 ms. Linear extrapolation (INFERRED) | <5 s |
| **End to end** | INFERRED sum | **~8–31 min** |
| Last real full run, 2026-10-07 | PRODUCTION OBSERVED (cc-logger `tool_calls`): launched 09:28:23 UTC; `/tmp/cold_email_corpus.pkl` mtime 12:00 local and JSON 12:01 local, so ~32–33 min. The corpus was about 239k sends (REPORTED, `docs/positioning/evidence-registry.yaml:438`) | **~33 min** |

The "HOURS" claim (`cold-email-corpus-report.py:38-43`, `:124-126`) is about the pre-August query. The code's own comment (`:77-81`) records that the correlated `EXISTS` form "never finished", and that aggregating the replies once fixed it. The docstring was not updated afterwards. CLAUDE.md repeats "(hours; run detached)".

Two more measurements narrow down where the pull time goes:
- **Concurrency does not help from this laptop.** REPRODUCED: 4 concurrent chunks gave an aggregate of 1.04 MB/s, against 1.27 MB/s for a serial chunk just before. Whatever limits throughput is shared across connections: the home link, the Berlin→us-east-1 path or Neon egress. Which one is UNKNOWN.
- **A Rust extractor's ceiling.** If extraction cost dropped to zero, a full refresh would save ~65 s of ~8–31 min, i.e. ~3.5–13%. At the documented quarterly cadence that is about 4–5 minutes a year (INFERRED).

### Gate ledger

| Gate | Status | Evidence |
|---|---|---|
| G0 Scope | PASS | Component: `scripts/lib/cold_email_features.py` (574 lines, pure `re`/`html`/`math`), consumed by `scripts/cold-email-corpus-report.py` (407), `scripts/cold-email-regression.py` (372) and `agents/cold-email-messaging/lint.py` (836). Context: offline batch report run by hand (documented as quarterly) plus a pre-send lint CLI. Owner: Kai (OBSERVED SOURCE). Trigger: the brief's question plus the documented "HOURS". **No measured pain**: no SLO, no scheduler (OBSERVED: no launchd plist or Fly app references the report or the regression), and the last full refresh was 2026-10-07. The early-exit STAY conditions are met. |
| G1 Baseline | PASS for the STAY decision; PARTIAL as an end-to-end baseline | Micro-measurements REPRODUCED (table above). End to end is INFERRED and cross-checked against one PRODUCTION OBSERVED run. The full run was not executed because it writes a 0.4–0.6 GB cache. |
| G2 Alternatives | PASS | Table below. The Amdahl ceiling (≤13% of wall time) settles the port question without a pilot. |
| G3 Dependency census | PARTIAL | In-repo importers enumerated by `git grep` (a floor). Team package consumers and baked Fly images found. The number of engineer clones of the team repo is UNKNOWN. |
| G4 Independent judge | **BLOCK for any port** | The judge exists: `cold-email-regression.py check --offline`, 5,000 frozen sends, REPRODUCED 5000/5000 fingerprints match, 1.03 s, 75 MB max RSS. But it **detected only 3 of 7 seeded mutants** (below). The fingerprint covers 14 of the 25 non-text keys `analyze()` returns. |
| G5 Pilot | N/A for a port (the Amdahl ceiling is too small to justify one). A non-language pilot is sketched below. | |
| G6 Decision | STAY; recommendation only, no approval implied | |
| G7 Rollout | N/A | Nothing changes. |

### Baseline

| Metric | Required | Observed | Method | Grade |
|---|---|---|---|---|
| Full corpus size | — | 337,097 delivered sends with body >20 chars; 468,658,172 body bytes; ids 6…3,843,020; 2025-12-17 → 2026-11-06 | `COUNT(*)`, `sum(octet_length)` on `eb_sent_emails` | REPRODUCED |
| Corpus growth | — | ~171k (guide, 2026-08-05) → ~239k (2026-10-07) → 337k (today) | guide header, evidence-registry, COUNT | REPORTED / REPRODUCED |
| Extraction throughput | none stated | 193.8 µs/row (per-row p50 195.5, p90 266.1, p99 357.1, max 482.9 µs) | `perf_counter`, 5 repeats × 5,000 rows sampled at the median id | REPRODUCED |
| Extraction hot spots | — | `re.Pattern.search` 75% of tottime (200,000 calls = 40 per row). `spam_hits` is 57% of `analyze` cumulative. Within it, the "free offer" family regex alone is 29.6% and "price cut" 16.3% | cProfile top 25 (`cprofile_cumulative.txt`), per-regex timing | REPRODUCED |
| Features the report never reads | — | The report's `FEATURES` list (`:267-290`) uses none of `spam_phrases`, `promo_families` or `promo_stack`, so **57% of extraction time in the report goes to features only lint uses**. `title_family` is computed in `pull_corpus` (`:160-168`) and read by no section | source reading | OBSERVED SOURCE |
| Pull rate | — | 0.39–1.27 MB/s, 198–862 rows/s per chunk; server-side 0.19–0.44 s per chunk | 9 serial chunks; EXPLAIN ANALYZE ± SERIALIZE | REPRODUCED |
| Memory, full run | — | Python heap ~2.2 KB/row raw + ~2.1 KB/row analyzed (keeps `_core`/`_text`), so ~1.4 GB at 337k, plus a ~0.5 GB pickle buffer at checkpoints | `tracemalloc` on 5,000 rows, extrapolated | REPRODUCED / INFERRED |
| `lint.py --draft` | interactive | median 28.9 ms (p90 29.2) over 12 runs, of which `python3 -c pass` is 18.2 ms and the module import ~5 ms | subprocess timing | REPRODUCED |
| Lint usage | — | ≤223 Bash calls referencing `lint.py` on 32 distinct days in the last 90 (upper bound: greps and reads also match) | `tool_calls` | PRODUCTION OBSERVED |
| Refresh frequency | "quarterly" | 3 `--refresh` invocations in 90 days (2026-08-17, 2026-10-07 ×2); not scheduled | `tool_calls`; scheduler grep | PRODUCTION OBSERVED / OBSERVED SOURCE |
| Correctness contract | binding: "measurement and enforcement cannot drift" | Same `analyze()` imported by lint, report and regression (OBSERVED). The drift check misses 4/7 seeded mutants (REPRODUCED) | | |

### Judge sensitivity (G4), REPRODUCED

Command: `python3 SCRATCH/e_harness/judge_mutation.py`. It monkeypatches the module in-process only.

| Mutant | Fingerprint drift (current judge) | Full-vector drift |
|---|---|---|
| M1 `strip_quote` disabled | 2,295 | 2,295 |
| M2 `SIG_LINE_MAX_WORDS` 10→6 | 25 | 25 |
| M3 `STAT` regex loses `%` (`has_stat`, **used by the report**) | **0** | 119 |
| M4 `HARD_CTA` loses "15 min" (`hard_cta`, **used by the report**) | **0** | 468 |
| M5 "free offer" family loses its exclusions (lint spam gate) | **0** | 21 |
| M6 "price cut / discount" family deleted (lint spam gate) | **0** | 29 |
| M7 `SENT_SPLIT` also splits on `;` | 54 | 54 |

The unit tests (`scripts/tests/test_cold_email_features.py`, `test_cold_email_spam_language.py`, 31 test functions, 49 cases) pass (REPRODUCED). They might catch M5 and M6. That was not tested.

**Judge sketch (concrete).** The fixture is the existing frozen golden set (5,000 sends, 2,500 replied, built 2026-10-07, seed 20260805; git-ignored, so it exists only on this laptop). Equivalence is exact equality of the full `analyze()` output vector: every key except `_core`/`_text`, plus a SHA-256 of `_core` and `_text`, with JSON canonicalization. List and tuple ordering in `spam_phrases` is part of the contract. A second check is report-level: run all three sections on the frozen set and require byte-identical `--json` output. Negative tests: M1–M7 above must each produce drift greater than 0. On the incumbent today, full-vector equality detects 7/7. The interface is the Python function `analyze(subject, body) -> dict`, so a non-Python candidate would need a CLI or FFI adapter that emits the same JSON.

### Alternatives

| Option | Expected gain and evidence | Cost and risk | How to falsify |
|---|---|---|---|
| **STAY** | Meets every current need. Extraction is 65 s per quarter and lint is 29 ms per call | none | a trigger below fires |
| **OPTIMIZE: judge** (recommended for correctness) | Fingerprint all keys, which closes the 4/7 gap measured above | Editing ~5 lines of `FINGERPRINT_KEYS` re-baselines the golden set once. Needs Kai's approval per propose-then-apply | re-run `judge_mutation.py`; all 7 mutants must be caught |
| OPTIMIZE: data path (conditional) | Targets the ~85–95% of wall time spent in transfer. (a) Incremental pull: keep the cache, fetch bodies only for `id > max cached`, and re-pull only `(id, reply flags)` for older rows. (b) Run the refresh on a host in us-east-1. (c) Drop the unused `company`/`title` columns, the `eb_leads` join and `to_family` (~10 s) | (a) assumes send bodies never change after send, which is UNKNOWN; reply flags do change. The partial-cache resume has no version stamp of `PULL_SQL`, so a resume across a definition change mixes rows silently (OBSERVED SOURCE `:136-140`). (b) Needs a Fly job and secrets | time one full pull locally vs on the candidate host |
| OPTIMIZE: CPU | `multiprocessing` over 18 cores (65 s → ~5–8 s, INFERRED). Skipping `spam_hits` in the report saves ~57% of 65 s | Saves ≤60 s per quarter. Skipping `spam_hits` changes the contract of the shared module | — |
| ISOLATE: Rust/PyO3 (maturin) hot path | Ceiling ≤65 s of an ~8–31 min run (≤~13%) | Python `re` lookbehind/lookahead (`_FREE_OFFER`, `(?<!…)`, `(?!…)`) is not supported by Rust's `regex` crate. That forces `fancy-regex`/PCRE2 and a dialect-parity risk across ~40 regexes. Also: wheels for the team package (engineers' machines) and for 20+ baked Fly images, plus a second toolchain | Amdahl ceiling: already falsified |
| PARTIAL PORT (Go/TS lint CLI; Polars/DuckDB vectorized extraction) | Lint is 29 ms, of which 18 ms is interpreter start, so nothing to gain. Polars' Rust-regex string ops have the same lookaround gap, and the sequential strip→split→greet logic does not vectorize | dual implementation of the binding single-module contract | — |
| FULL MIGRATION | none | breaks the "one versioned object" contract for ~20 importers | reject |

### Dependency census (floor; `git grep` @ 9190c0d0)

| Edge | Dir | Contract | Severity | Disposition |
|---|---|---|---|---|
| `lint.py` → `analyze`, `TARGETS`, greeting sets, spam thresholds, `sector_of` | IN | pre-send gate; exit code 1 on CRITICAL | High (gates sends) | preserved |
| `cold-email-corpus-report.py` → `analyze`, `mantel_haenszel`, `wilson`, `sector_of` | IN | guide numbers; `--json` | Medium | preserved |
| `cold-email-regression.py` → `analyze`, `mantel_haenszel`, `is_sector`; `--enqueue` writes to the attention inbox | IN / OUT | fingerprint = sha256 of 14 keys | Medium | preserved; judge gap |
| `bench/scaffold-transfer/build_pairs.py` → `analyze` | IN | bench | Low | preserved |
| ~16 more importers using only `sector_of` / `wilson` / `mantel_haenszel` / `SECTORS` / `UNKNOWN`: `graph/market/{buyer_brief,negative_space}.py`, `scripts/{brain-outcomes,build-client-registry,build-tammy-kb,build-wrong-person-map,call-responsiveness-report,cold-call-corpus-report,cold-call-mechanics-report,hook-test,sector-evidence-check}.py`, `scripts/lib/{cold_call_features,sector_market}.py`, `bench/jev-lint/{run,confirm}.py`, 3 test files | IN | sector vocabulary is shared state; `build-client-registry` writes the per-client `sector` into `config/clients.json` | High (sector drives lint targets fleet-wide) | preserved; any port must keep a Python `sector_of` |
| `scripts/publish-platform.py:128,133` ships `lint.py` + `cold_email_features.py` to the team package `cold-email-campaign` (GitLab 82854788) | OUT (distribution) | engineers' clones run it locally | High; count of clones UNKNOWN | a compiled extension would need per-platform wheels |
| Fly images: 23 `deploy/*/Dockerfile` files `COPY scripts` (OBSERVED; per-app `.dockerignore` not checked); `deploy/slack-agent-fly/.dockerignore:23` says it is baked | OUT (deploy) | baked, no boot-time pull | Medium | INFERRED |
| `scripts/lib/campaign_provenance.py:58` lists the file as provenance | IN | hash/provenance | Low | preserved |
| report → master Neon (`eb_sent_emails`, `eb_replies`, `eb_sequence_steps`, `eb_leads`, `title_family_map`), `scripts/lib/metrics.py` (`HUMAN_REPLY`, `SENT_STATUS`), `scripts/title_normalize.py` (YAML, rapidfuzz, psycopg2) | OUT | read-only | Medium | preserved |
| report → `/tmp/cold_email_corpus{,.partial}.pkl` | SHARED (local) | pickle, unversioned; `/tmp` is not durable; a missing cache silently triggers a full pull | Low | — |
| `context/knowledge-hub/cold-email-copywriting-guide.md` (Grade A–D), `docs/positioning/evidence-registry.yaml`, CLAUDE.md | OUT (human) | numbers updated by hand from report output | Medium | preserved |
| `.agents/skills` Codex mirror | UNKNOWN | not checked | — | — |

### Smallest pilot

Not a language pilot. If a trigger fires, time one full `--refresh` pull on a us-east-1 host (a one-off Fly machine in `iad`) against this laptop, using the same `PULL_SQL` and both ends' chunk timings. Success threshold: pull wall ≤25% of the laptop's. Nothing is written anywhere except the job's own cache. Rollback: delete the machine (R0).

### Revisit triggers
- A full refresh exceeds 60 min, or extraction exceeds 20% of wall time on a measured run.
- `analyze()` is called per-request in a latency-sensitive path, such as a Slack-agent lint loop over thousands of rows, with a stated SLO.
- The corpus passes ~1M rows (extraction ~3.2 min single core, INFERRED).
- Any change to `cold_email_features.py`: re-run the mutation harness.
- Fix now regardless: the "HOURS" text in the docstring and in CLAUDE.md.

---

## Part 2 — Blank-slate fit

If this were built today for how it actually runs (a quarterly-or-less batch over ~0.5 GB of email text in us-east-1 Postgres, plus a 29 ms pre-send CLI imported by ~20 Python modules and shipped to engineers as a Python package), **Python is still the best fit for the logic** (INFERRED, with evidence). The work is regex-heavy and uses lookaround the Rust `regex` crate does not support (OBSERVED SOURCE patterns). The statistics are tiny (sections <5 s). Every consumer is Python. Agents edit this file often (10 commits since August; the ones read here are rule and measurement corrections), which favours the language the agents and the surrounding code already use.

**What a blank-slate design would change is data movement, not language.** The report moves ~470 MB of bodies across the Atlantic each run to compute about 30 bytes of features per row. A new design would compute and store the feature vector once per send at sync time, keyed by an extractor-version hash. The quarterly report would then read features (a few MB) and recompute only when the extractor hash changes. Failing that, it would at least run next to the database. This keeps one Python extractor, so the "enforcement and measurement cannot drift" contract holds, and it removes the 85–95% of wall time that is transfer.

Does this differ from the gate's conclusion? Partly. On language, the gate and the blank-slate view agree: STAY in Python. Here the gate correctly priced switching cost, and the switching cost hardly mattered, because the Amdahl ceiling already excluded a port. On architecture they differ. The blank-slate answer is "materialize features at ingest". The gate can only express that as a vague OPTIMIZE line ("fewer network roundtrips", "adjust runtime or infrastructure"). The framework asks "which language?", and it has no field for "which data should move where?" The gate did not reject the better design. It had no slot that would have surfaced it.

---

## Part 3 — Framework friction log

**G0 — helped, with one hole.** The early-exit STAY rule fitted: no SLO, no scheduler, no measured pain. The hole is that the decision trigger was the component's own documentation ("takes HOURS"), and nothing in G0 says a documented symptom must be checked before it is treated as real. The REPORTED grade exists but is not wired to the trigger. Here the trigger was wrong by about 6× (~33 min observed), and the telemetry that disproved it was available. Without that check, a less careful run would have framed the whole assessment around a symptom that no longer exists.

**G1 — helped by requiring measurement, but the prescribed metrics fit services, not batches.** p50/p95/p99 latency, throughput, cold start and RSS are request-path metrics. For a batch the decisive artefact is a **phase-by-phase wall-time breakdown** (network / server / client CPU / disk / stats), and the framework neither asks for one nor gives a template row. I had to invent the breakdown table and the extrapolation method. The framework also has no rule for extrapolating from REPRODUCED micro-measurements to an end-to-end figure. I graded those figures INFERRED and checked them against one production run, but that discipline was my own. The standing rule "if the baseline cannot be reproduced → BLOCKED/INVESTIGATE" fit poorly too. The end-to-end run was not reproducible under read-only rules (it writes a 0.5 GB cache), yet the micro-measurements were enough to decide.

**G1/G2 — no Amdahl ceiling.** The single number that settled this component, "the candidate hot path is ≤13% of wall time, so the most a port can win is ≤13%", has no field in G1 or G2. The `net value = …` formula is in money terms and asks for ranges I could not ground, so I did not fill it. A ceiling in percent of wall time × run frequency would have made the decision in one line, and would kill most port proposals before any economics.

**G2 — fair options list; locality is buried.** The best non-language lever (pull incrementally, or compute next to the data) fits only under ISOLATE's "adjust runtime or infrastructure" or OPTIMIZE's "fewer network roundtrips". The framework names TypeScript, Go and Rust as candidates, but not "move the computation" or "materialize the result". For data-heavy batch work, that is usually the answer.

**G3 — disproportionate for a STAY, but useful here for one reason.** Filling a full edge inventory for a component that will not change is work with no decision attached. In this case the census did matter: it showed the module ships to engineers' machines (team package) and into baked Fly images, so a compiled extension would need per-platform wheels, which is a real switching cost. The census also lacks two edge types this component needed: **semantic library parity** (the regex dialect: Python `re` lookaround vs Rust `regex`; Unicode `\b`/`\w`) and **distribution channels** (team packages, baked images). DEPENDENCIES.md lists float precision and encoding, but not regex dialect.

**G4 — the most valuable gate, nearly skipped by its own wording.** The rule "a judge is valid only if it detects seeded failures" found a real defect: the existing drift check misses 4 of 7 seeded mutants, including two features the report publishes (`has_stat`, `hard_cta`) and the lint spam gate. This matters with or without a migration, because the binding "cannot drift" contract rests on that check. But FRAMEWORK.md also says "an unchanged implementation need not commission a new judge merely to remain unchanged", which would have let me stop before the mutation test. G4's demand was proportionate here: the judge already existed, and the seeded-mutant run took about 10 s of compute.

**G5 — assumes the pilot is a port.** The template's pilot table (incumbent / optimized incumbent / candidate) has no row for an infrastructure or data-path experiment. The smallest useful experiment here is "same Python, run in us-east-1". I wrote it anyway, but the framework does not expect it. For an offline quarterly report, G5 as written (canary, abort thresholds, rollback drill) is disproportionate and was rightly N/A.

**G6 — readiness labels read wrong.** "Migration readiness: BLOCKED" for a component nobody wants to migrate reads like a defect report. A state such as **NOT PURSUED** (no justification, gates not run) is needed, separate from BLOCKED (justified, but a gate fails).

**G7 — N/A, as expected.**

**Silent on reliability and output correctness.** The framework treats correctness as parity between two implementations. It has no prompt to look for silent-failure modes in the incumbent, which REVIEW.md ranks highest. This component has several: a missing `/tmp` cache silently becomes a full pull; partial-cache resume has no SQL version stamp; `to_family` silently falls back to YAML-only when the DB is unreachable; a stale docstring is repeated in CLAUDE.md. I found them by reading the code, not because a gate asked.

**Silent on cadence and who waits.** G0 asks for SLAs, but not "how often does this run and does anyone wait on it". For a quarterly, hand-launched batch, a 30-minute runtime costs a person nothing if it is launched detached. That fact should lower the evidence depth for every later gate.

**Would anything have produced a wrong verdict?** Taken literally, the framework would have produced the right verdict (STAY) with the wrong supporting story. Following G1 → G2 without a phase breakdown, an assessor could profile only `analyze()` (the obvious Python target), find 75% of its time in `re.search`, and write "regex-bound, consider Rust", which is true of the function and irrelevant to the system. The framework's own warning ("a 5x local speedup … is not a 5x system win") is in VALIDATION.md's pilot section, too late to stop that framing.

### Proposed framework changes, ranked by impact

1. **G0 trigger verification (rule text).** "The decision trigger must be REPRODUCED or PRODUCTION OBSERVED. A symptom stated in docs, comments or tickets is REPORTED until checked. Record any contradiction as a finding, and if the trigger does not reproduce, exit to STAY."
2. **Phase breakdown + Amdahl ceiling (new required G1/G2 fields).** Add a `wall-time decomposition` table (phase | share of wall | bound by: network / DB-server / client CPU / disk / external API | method | grade) and a `max achievable gain = share(candidate slice) × runs per period` field. Rule: "no port option may be listed as credible if its ceiling is below the predeclared improvement threshold."
3. **G4 applies to existing judges regardless of verdict.** "If the incumbent already has a regression or drift check that a binding contract relies on, run seeded-mutant sensitivity on it even for STAY, and report the detected/seeded count. Compare the full public output vector; list any output not covered."
4. **Proportionality tier at G0.** Fields: `run frequency`, `who waits`, `consumers`. Tier rules: an offline batch run ≤ monthly with no SLO, where G0 exits to STAY, needs G1 phase breakdown + G2 ceiling + G3 consumer list only. G5/G7 are N/A by rule, not by assessor judgment. Add readiness state **NOT PURSUED**.
5. **Census edge types (DEPENDENCIES.md).** Add `library-semantic parity` (regex dialect, Unicode classes, float formatting, sort/collation) and `distribution channel` (team/package repos, baked container images, vendored copies) to the required layers.
6. **Name data movement as an alternative (G2).** OPTIMIZE sub-options: "move computation to the data", "materialize/incrementalize derived data", "transfer only needed columns". Required metric: bytes moved per run, from where to where.
7. **Silent-failure checklist in G1** (correctness row): "How can this component exit 0 with a wrong or incomplete result? List the cases." This links to REVIEW.md's top rule, and the framework currently has no slot for it.
8. **Extrapolation rule.** "End-to-end figures derived from micro-measurements are INFERRED. State the scaling assumption (linear in rows / bytes / chunks) and cross-check against at least one production observation where one exists."
9. **Optional Part: blank-slate fit.** A short required paragraph: "If built today for this workload, what language and architecture?" It separates fit from switching cost, and it surfaced the architecture answer (materialize at ingest) that no gate asked for.
