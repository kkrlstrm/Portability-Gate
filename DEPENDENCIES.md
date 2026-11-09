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
| Embedded-language semantics | regex dialect (lookaround, backreferences, Unicode `\b`/`\w`), rule and template DSLs, number/date formatting, sort/collation; **who else evaluates the same expressions** (replay tools, linters, other runtimes) and which target engines lack which features | rule files, grep for `re.`/`regex`/pattern compilers, replay and lint tools |
| Build and supply chain | base image tags, installer scripts (`curl \| bash`), registries, package pins vs ranges, builder cache reuse, checksums; same commit → same versions? | Dockerfiles, lockfiles, build logs, registry manifests |
| Distribution channels | team packages, vendored copies, baked container images, installs on other people's machines, and the version each runs | package/publish scripts, image closures, install docs |
| Deployment instances | every place the code runs (machines, laptops, apps), its version/SHA, and whether it reads or writes shared state | deploy history, process lists, schema writers |

## Procedure

1. Pin the analyzed revision(s), deployed versions, scope boundary, and environment(s).
2. Inventory **inbound** from import graph, code search across relevant repositories, public API/CLI/SDK references, gateway access logs, telemetry, schedulers, partner integrations, jobs and customer-specific callers.
3. Inventory **outbound** from imports and runtime instrumentation, manifests, configuration, observed requests, data writes, queues and third-party limits.
4. Expand direct edges to transitive ones until crossing an explicit, owner-approved contract boundary. Document cycles and shared state.
5. Mark unobservable/dynamic paths and the evidence you would need to resolve them. Search is *not* proof of absence: distinguish "not found" from "confirmed absent." Every "not found" from logs or traces states the retention window searched (SEARCHED-NOT-FOUND, scope and window); a 2-hour log buffer says little about weekly callers. Record checks refused by policy as BLOCKED (policy), not UNKNOWN.
   - **Generic shared tables** (one `(kind, key) → document` table used by many components) hide consumers behind string prefixes. Grep every repository for the prefix, not the table name, and list each reader and writer.
   - **Deployed but unsourced:** apps, jobs or machines that exist in production but have no source in the analysed branch are a census hole. List them.
   - **Provenance:** if a deployed artifact cannot be mapped to a source SHA, record it. Readiness for any change is capped at ASSESSABLE until it can.
6. For each relevant consumer, verify contract compatibility with fixtures or staged integration. A new-language implementation may change error payloads, timeouts, ordering, CLI exit statuses, floating-point precision, date/time formatting, default encoding, threading or termination.
7. Write a **change-impact plan** per edge: preserved, adapter needed, dual-run required, versioned/deprecated, retired with consent, or blocked.
8. Re-check the census immediately before cutover; version drift between assessment and deployment makes a previously sound plan unsafe.

### Useful discovery commands (adapt to the repo)

```bash
git rev-parse HEAD
rg -n "candidate_name|API_ROUTE|EVENT_TYPE|TABLE_NAME" .
rg -n "subprocess|importlib|__import__|spec_from_file_location|exec_module|entry_points|exec\(|eval\(" .
rg -n "schedule|cron|webhook|queue|topic|database|migration" .
rg -nF -e '(?=' -e '(?!' -e '(?<=' -e '(?<!' rules/   # lookaround: absent from RE2 (Go) and Rust `regex`
rg -n '\\[1-9]' rules/                                 # backreferences: same
rg -n "FROM |curl .*\| *(ba)?sh|npm install -g|pip install" --glob '*Dockerfile*' .
```

For Python packages, [Grimp](https://github.com/python-grimp/grimp) can build a graph of imports and find incoming/outgoing import chains. Complement it with runtime tracing and cross-repository investigation. For Node/TS use language-server references and package exports; for Go use `go list`, for Rust use `cargo metadata`; all still miss external clients.

## Impact severity

**Critical:** authorization/tenant boundary, security decision, irreversible writes, externally persisted format, shared schema (raise one level when several versions write it), money/PII, unbounded external clients, unavailable rollback, or output that feeds the organisation's own measurement or guard loops. **High:** public API/SDK with unknown compatibility, distributed protocol, critical batch and scheduler. **Medium:** bounded internal callers with owners and tests. **Low:** leaf module with fully enumerated callers and no persistent effects.

Severity governs depth of evidence, not an uncalibrated sum. **Critical unknown = block**. An owner can formally accept only a *specified residual risk* after evidence; it cannot magically prove an unknown interface compatible.

## The cutover delta

Reconcile: analysis SHA -> pilot SHA -> release SHA; dependencies created/deleted; new callers; new versions; storage schema changes; flags; backfill jobs; incident runbooks. Any critical delta reopens G3 and downstream G4/G5 as needed.

## Stacks, deployment sets, packaging layers and fleets

When the decision object has several members, an edge list either repeats rows per member or hides differences between them. Use the matrix census in the template: rows are members, columns are the shared layers (runtime and version, base image, installer and pin, closure size, shared state written, secrets manifest, scheduler). Keep the edge list for edges that are specific to one member. For a stack that runs on one event, also record how members combine (parallel or serial) and any ordering contract between them.

Use [templates/DEPENDENCY-CENSUS.md](templates/DEPENDENCY-CENSUS.md). A missing edge is not a blank cell—record it as an explicit unknown.
