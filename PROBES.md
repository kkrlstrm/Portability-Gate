# Probes — read-only measurements for G0 and G1

In the 2026-11-09 production field run, every decisive measurement came from a probe the framework did not yet name; each assessor improvised it. This file names them so G1 does not depend on improvisation. Each probe is read-only: it may read logs, metrics, process tables, databases (SELECT only) and run code against copies in a scratch directory. None of them deploys, restarts, writes shared state or calls an endpoint that writes.

Shipping these as scripts is future work; until then, each is a method with its minimum output.

## P1 — Independent reconciliation (sidecars, loggers, ETL, sync jobs)

**Question:** does the component's output match an independent record of the same work?
**Method:** pick a record the component does not write (source files, upstream API counts, a second system's log). Join by ID over a fixed window. Do not trust the component's own health endpoint or counters for this.
**Output:** match rate, missing count, lag p50/p99 from the independent timestamp to the stored row, and the largest gap with its date.
**Trap:** timestamps assigned by the component's worker measure the worker, not the event. Use the independent record's timestamp.

## P2 — Critical-path differential (hooks, wrappers, per-call processes)

**Question:** how much time does the component add to the operation the user waits on?
**Method:** compare operations that run through the component with a control group that does not (e.g. tools with and without command hooks), over the same sessions and window. Separately time the process spawn floor, runtime startup and import cost with ≥10 runs each (median, p90). Record whether siblings on the same event run in parallel (cost = slowest) or serially (cost = sum).
**Output:** added time per operation p50/p90, calls per day, critical-path gain of each option.
**Trap:** a duration field quantized to whole seconds shows zero for a 100 ms effect; an editor's own delay can look like hook cost without a control group.

## P3 — Wall-time decomposition and ceiling (batch jobs)

**Question:** where does a run's time go?
**Method:** split the run into phases. For each, measure or derive the share bound by network transfer, database server time (`EXPLAIN ANALYZE` on the real queries, read-only), client CPU (profile a frozen sample in scratch), disk, external APIs and fixed sleeps or retries. Cross-check the sum against at least one production run's recorded duration.
**Output:** a decomposition table, the run-time trend over ≥30 days, completion rate, and `ceiling = share of slice × runs per period` for every speed-up option.
**Trap:** profiling the obvious function first ("75% of `analyze()` is regex") finds a true fact about a slice that is 10% of the run.

## P4 — Resource and dependency cost sweep (deployed services)

**Question:** what does the component cost the platform and its dependencies over time?
**Method:** ≥7 days of platform metrics (CPU, memory used and high-water mark against the VM limit, network in and out per day); `/proc/<pid>/status` on an already-running instance; the dependency's own consumption figures (database transfer and active compute time, API quotas). Compare days with very different request counts.
**Output:** daily series, memory headroom, network per request, and a statement of what the cost scales with (load, or accumulated state).
**Trap:** a cost flat across a 100× load range is driven by stored state or a timer, not by traffic.

## P5 — Runtime census (images, packaging layers, fleets)

**Question:** which runtime in each artifact actually executes code, and is the artifact reproducible?
**Method:** for each image, follow the entrypoint's exec chain and read the process list of a running instance; list each installed runtime as run-time, build-time only, or unused. Read layer sizes from the registry manifest. Compare interpreter versions in production, in CI and in the test gate; compile or import every source file under each production interpreter. Check whether every installer and package is pinned.
**Output:** a member × runtime matrix, layer attribution, version skew, unpinned items, files touched per fleet-wide change.
**Trap:** a runtime installed to provide a CLI may not run at all if the CLI ships as a native binary.

## P6 — Seeded-mutant check on existing judges

**Question:** would the current regression, drift or contract check notice a real break?
**Method:** copy the implementation to scratch; introduce one change per public output (flip a condition, drop a field, change an order, write a cursor at the wrong time); run the existing check against each.
**Output:** `detected / seeded`, the list of outputs the check does not compare.
**Trap:** a check that compares a fingerprint of some outputs passes every mutant in the outputs it leaves out.

## Evidence discipline for all probes

- Grade every number (FRAMEWORK.md). Laptop reproductions of production paths are REPRODUCED (off-site).
- State the window, sample size and any refusal (BLOCKED (policy)).
- Delete copies of production data from scratch when done; do not paste personal data into reports.
