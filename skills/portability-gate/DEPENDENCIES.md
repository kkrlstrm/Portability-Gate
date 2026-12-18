# Dependency Census — Beyond Imports

A migration may preserve its local tests yet break a caller, deployment, serialized payload, audit event, operational playbook, or migration rollback. Treat the **dependency graph as a multi-layer directed graph**, not an AST.

## Direction is relative to the candidate slice

- **Inbound / upstream consumers:** anything invoking, importing, depending on output from, scheduling, authenticating against, or interpreting the slice; include indirect/transitive callers.
- **Outbound / downstream dependencies:** anything the slice imports, invokes, writes, reads, provisions or expects from its environment.
- **Shared state and circular contracts:** database schemas, filesystem layouts, object storage, event topics, cache keys, feature flags, cross-service ownership, shared credentials and coordination semantics. These are not neatly one-way.
- Record **runtime reachability** independently of import reachability. A service may have zero local call sites and thousands of external clients.

## Required layers

| Layer | What to inspect | Evidence sources |
|---|---|---|
| Static code | imports/exports, call sites, reflection/dynamic loading, plugins, generated sources, FFI, transitive cycles | ripgrep, AST, Grimp, language server, build graph |
| Interfaces | HTTP/gRPC, RPC/CLI, shell exit codes, subprocess stdout/stderr, SDK entrypoints, queue/webhook handlers | OpenAPI/proto, contract tests, API gateway logs, client SDKs |
| Data and state | DB schemas, migrations, JSON/CSV/Parquet, encoding, ordering, timezones, precision, serialization, cache/session keys, idempotency tokens | schema registry, query logs, migration history, sample fixtures |
| Operations | Dockerfile, build pipelines, OS/CPU/ABI, lockfiles, binary distribution, cron, workflows, environment, secrets, service discovery | CI/CD, IaC, scheduler, runtime manifests |
| Security | caller identities, authentication and authorization, tenant routing, secret scopes, egress policy, audit provenance | policy rules, IAM, auth tests, audit events |
| Reliability | retries, timeouts, backpressure, concurrency, restart semantics, exactly-once claims, replay/duplicates | traces, queue policies, incidents, failure tests |
| People | service/data owners, on-call, documentation, support/training, consumers not discoverable in code | architecture interviews, docs, support tickets |

## Procedure

1. Pin the analyzed revision(s), deployed versions, scope boundary, and environment(s).
2. Inventory **inbound** from import graph, code search across relevant repositories, public API/CLI/SDK references, gateway access logs, telemetry, schedulers, partner integrations, jobs and customer-specific callers.
3. Inventory **outbound** from imports and runtime instrumentation, manifests, configuration, observed requests, data writes, queues and third-party limits.
4. Expand direct edges to transitive ones until crossing an explicit, owner-approved contract boundary. Document cycles and shared state.
5. Mark unobservable/dynamic paths and the evidence you would need to resolve them. Search is *not* proof of absence: distinguish "not found" from "confirmed absent."
6. For each relevant consumer, verify contract compatibility with fixtures or staged integration. A new-language implementation may change error payloads, timeouts, ordering, CLI exit statuses, floating-point precision, date/time formatting, default encoding, threading or termination.
7. Write a **change-impact plan** per edge: preserved, adapter needed, dual-run required, versioned/deprecated, retired with consent, or blocked.
8. Re-check the census immediately before cutover; version drift between assessment and deployment makes a previously sound plan unsafe.

### Useful discovery commands (adapt to the repo)

```bash
git rev-parse HEAD
rg -n "candidate_name|API_ROUTE|EVENT_TYPE|TABLE_NAME" .
rg -n "subprocess|importlib|__import__|entry_points|exec\(|eval\(" .
rg -n "schedule|cron|webhook|queue|topic|database|migration" .
```

For Python packages, [Grimp](https://github.com/python-grimp/grimp) can build a graph of imports and find incoming/outgoing import chains. Complement it with runtime tracing and cross-repository investigation. For Node/TS use language-server references and package exports; for Go use `go list`, for Rust use `cargo metadata`; all still miss external clients.

## Impact severity

**Critical:** authorization/tenant boundary, security decision, irreversible writes, externally persisted format, shared schema, money/PII, unbounded external clients, or unavailable rollback. **High:** public API/SDK with unknown compatibility, distributed protocol, critical batch and scheduler. **Medium:** bounded internal callers with owners and tests. **Low:** leaf module with fully enumerated callers and no persistent effects.

Severity governs depth of evidence, not an uncalibrated sum. **Critical unknown = block**. An owner can formally accept only a *specified residual risk* after evidence; it cannot magically prove an unknown interface compatible.

## The cutover delta

Reconcile: analysis SHA -> pilot SHA -> release SHA; dependencies created/deleted; new callers; new versions; storage schema changes; flags; backfill jobs; incident runbooks. Any critical delta reopens G3 and downstream G4/G5 as needed.

Use [templates/DEPENDENCY-CENSUS.md](templates/DEPENDENCY-CENSUS.md). A missing edge is not a blank cell—record it as an explicit unknown.
