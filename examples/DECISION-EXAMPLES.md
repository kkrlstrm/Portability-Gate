# Illustrative examples — NOT measured case studies

## A. Network-bound Python orchestrator

Baseline: 97% of request time is waiting on remote LLM/API calls; high p99 caused by upstream API. No CPU or memory pressure. Options: STAY, optimize connection reuse and concurrency, TypeScript/Node service rewrite. An identical-workload Node pilot offers no demonstrable system-level win; introducing two languages adds on-call burden. **Language decision: STAY. Engineering action: OPTIMIZE** (connection reuse, bounded concurrency). **Fit note:** Python fits; the work is network-bound. Revisit if cold starts or distribution create a separately measured constraint.

## B. CPU-bound parser behind a stable Python API

Baseline: parser consumes most CPU and misses a throughput SLO. Test oracle has real fixtures, fuzzed boundaries, and fails when deliberately corrupted. Callers can be enumerated; database schema unaffected. Optimized Python gets only partway to target; candidate Rust extension (possibly via maturin) improves full pipeline enough to exceed a predeclared threshold under identical hardware. **Language decision: PARTIAL PORT** (ISOLATE-style Rust extension) following a measured pilot and R0 rollback; don't rewrite the surrounding API. These results are hypothetical, not actual numbers.

## C. Multi-tenant policy engine with undocumented clients

Observed critical contract: authorization fails closed and audit records contain the original caller. Static imports show two consumers, but production logs show direct external requests; ownership unknown. Target Go service appears more efficient but there is no independent security-sensitive judge and schema rollback is unverified. **Language decision: INVESTIGATE**. Map clients, build negative judge, prove state rollback before approving a pilot. No performance benefit can waive these requirements.

## D. Legacy platform constraint

Vendor EOL and impossible-to-satisfy deployment requirement are documented; in-language fixes and wrappers demonstrably cannot meet the target OS/ABI support. Contract tests cover externally observable API and migration states; all consumers have owners and a compatibility plan. Small port demonstrated capability and acceptable total cost. **Language decision: FULL MIGRATION may be justified**, with human sign-off, staged release, and rehearsed data recovery. It is not automatically justified by model fluency.

## E. Measured: STAY with actions (from the 2026-11-09 field run)

An always-on Python control plane served about 640 requests a day at 3% CPU with no 5xx in 30 days, and nobody had reported a problem. Under v0.1 this was an early-exit STAY. The v0.2 evidence sweep (memory against limit, network in and out, dependency cost) found that a 20-second scheduler loop read every job ever submitted to act on none, moving about 50 GB a day from the database regardless of load, and that peak memory was 410 MB on a 512 MB machine. **Language decision: STAY** (a port would carry the same query). **Engineering actions: OPTIMIZE** the loop's query (R0), then **REPACKAGE** the API into an image without the unused CLI runtime. **Fit note:** Python fits, because the API imports the pipeline's own validation functions. See [assessments/2026-11-09/C-dials-api.md](../assessments/2026-11-09/C-dials-api.md).
