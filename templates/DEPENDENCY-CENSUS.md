# Portability Gate — Dependency Census

**Status:** DRAFT / REVIEWED / BLOCKED. A code-search result is not proof that no other consumers exist.

## Scope and discovery context

- Decision object (component / stack / deployment set / packaging layer / fleet):
- Candidate slice and stable public boundary:
- Source and dependency repo(s), SHA(s):
- Production/deployed runtime(s), version(s), environments; deployed artifacts with no recorded source SHA:
- Topology diagrams, config and manifests examined:
- Cross-repo search scope, access gaps, runtime trace interval, log retention window:
- Checks refused by policy (BLOCKED) and who can unblock:
- Data stores / queues / scheduled jobs:
- Owners interviewed and sources of consumer inventory:
- Known missing visibility:

## Edge inventory (repeat rows as necessary)

| ID | From | To | Direction (IN/OUT/SHARED) | Layer | Contract and semantics | Direct/transitive | Discovery evidence | Owner | Severity | Disposition |
|---|---|---|---|---|---|---|---|---|---|---|
| E-001 | | | | imports/API/event/data/ops/security/build/distribution/embedded-language | | | path+line, trace, manifest | | | preserved/adapter/dual-run/retired/UNKNOWN |

## Deployment instances

| Instance | Where | Version / SHA | Reads / writes shared state | Owner |
|---|---|---|---|---|
| I-001 | | | | |

## Matrix census (stack, deployment set, packaging layer or fleet)

| Member | Runtime(s) and version | What executes at run time | Base / installer / pin | Closure size | Shared state written | Secrets manifest | Scheduler | Combines with siblings (parallel / serial / ordering contract) |
|---|---|---|---|---|---|---|---|---|
| M-001 | | | | | | | | |

### Required census check

- [ ] Direct + transitive incoming imports, external call sites, SDK clients and shell invocations
- [ ] Dynamic imports (including by file path)/reflection/plugins and generated code
- [ ] Embedded languages: regex dialect, rule/template DSLs, formatting; other tools that evaluate the same expressions
- [ ] Generic shared tables: every reader and writer of each key prefix, across all repositories
- [ ] Build and supply chain: base tags, installers, pins vs ranges, builder cache, checksums
- [ ] Distribution channels: team packages, vendored copies, baked images, installs on other machines
- [ ] Deployed-but-unsourced apps, jobs or machines
- [ ] Direct + transitive outgoing imports, APIs, worker/job calls and third-party dependencies
- [ ] HTTP/gRPC/CLI exit codes, streaming, errors, headers, auth, rate limits and payload versions
- [ ] Event queues/webhooks, ordering, idempotency, retries, dead letters and replay
- [ ] Persistence schemas/migrations, CSV/JSON formats, key names, timezone, encoding, float precision
- [ ] Shared state, cache/session, file paths, lock keys, tenant IDs and resource ownership
- [ ] Deployment architecture, Docker/build CI, schedules, infra, regions, OS/arch, binary/wheel compatibility
- [ ] Secrets, IAM, ACLs, egress, audit provenance, failure-closed policy decisions
- [ ] Observability, alerts, incident runbooks and on-call owners
- [ ] Partner/customer/unpublished consumers checked against logs and named owners
- [ ] Cyclic edges, branch/version drift, ongoing upstream change and compatibility synchronization

## Behavioral contract inventory

| Contract ID | Interface | Current required behavior | New design compatibility | Parity fixture/test | Unresolved issue |
|---|---|---|---|---|---|
| C-001 | | | | | |

## Missing evidence / unknowns

| Unknown ID | Potential consequence | Why unobserved | Proposed verification | Owner | Must block cutover? |
|---|---|---|---|---|---|
| U-001 | | | | | |

## Change and cutover impact

- Edges explicitly preserved:
- Edges requiring adapters/versions or dual run:
- Consumers to contact and obtain approval:
- Schema/state migration and backward/forward compatibility:
- Upstream source drift policy:
- Revision delta recheck required before production:
- Critical unknowns resolved? YES/NO (evidence):
- Reviewer and review timestamp:
