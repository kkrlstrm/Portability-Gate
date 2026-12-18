# Illustrative examples — NOT measured case studies

## A. Network-bound Python orchestrator

Baseline: 97% of request time is waiting on remote LLM/API calls; high p99 caused by upstream API. No CPU or memory pressure. Options: STAY, optimize connection reuse and concurrency, TypeScript/Node service rewrite. An identical-workload Node pilot offers no demonstrable system-level win; introducing two languages adds on-call burden. **Verdict: OPTIMIZE or STAY.** Revisit if cold starts or distribution create a separately measured constraint.

## B. CPU-bound parser behind a stable Python API

Baseline: parser consumes most CPU and misses a throughput SLO. Test oracle has real fixtures, fuzzed boundaries, and fails when deliberately corrupted. Callers can be enumerated; database schema unaffected. Optimized Python gets only partway to target; candidate Rust extension (possibly via maturin) improves full pipeline enough to exceed a predeclared threshold under identical hardware. **Verdict: PARTIAL PORT** following a measured pilot and R0 rollback; don't rewrite the surrounding API. These results are hypothetical, not actual numbers.

## C. Multi-tenant policy engine with undocumented clients

Observed critical contract: authorization fails closed and audit records contain the original caller. Static imports show two consumers, but production logs show direct external requests; ownership unknown. Target Go service appears more efficient but there is no independent security-sensitive judge and schema rollback is unverified. **Verdict: INVESTIGATE**. Map clients, build negative judge, prove state rollback before approving a pilot. No performance benefit can waive these requirements.

## D. Legacy platform constraint

Vendor EOL and impossible-to-satisfy deployment requirement are documented; in-language fixes and wrappers demonstrably cannot meet the target OS/ABI support. Contract tests cover externally observable API and migration states; all consumers have owners and a compatibility plan. Small port demonstrated capability and acceptable total cost. **Verdict: FULL MIGRATION may be justified**, with human sign-off, staged release, and rehearsed data recovery. It is not automatically justified by model fluency.
