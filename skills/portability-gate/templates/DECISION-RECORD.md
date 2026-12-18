# Portability Gate — Decision Record

**Decision ID:** PG-YYYY-NNN  
**Status:** PROPOSED / APPROVED FOR PILOT / APPROVED FOR ROLLOUT / REJECTED / SUPERSEDED  
**Decision (one):** STAY / OPTIMIZE / ISOLATE / PARTIAL PORT / FULL MIGRATION / INVESTIGATE

## Executive decision (three sentences maximum)

- Why change or why stay:
- What evidence distinguishes the selected option from the cheapest credible alternative:
- Expected impact and remaining uncertainty:

## Inputs and evidence

- Scope, pinned repository SHA(s), deployed versions and owner:
- Assessment reference:
- Dependency census, all critical/unknown edges and reviewer:
- Independent judge fixtures, mutation sensitivity and results:
- Baseline/pilot benchmark commands, environment and results:
- Total lifecycle economics, break-even assumptions and maintenance costs:
- Rejected alternatives (including STAY and OPTIMIZE) and falsifiable reasons:
- Decision matrix: gate screen, weights (who set them, when), decisive reasons, close-call result, what would reverse it:
- Intake answers relied on (OWNER STATEMENT) and any still unverified:

## Gate disposition

| Gate | PASS / BLOCK / N/A | Link to evidence | Conditions and owner |
|---|---|---|---|
| G0 Scope | | | |
| G1 Baseline | | | |
| G2 Alternatives | | | |
| G3 Dependencies | | | |
| G4 Judge | | | |
| G5 Pilot | | | |
| G6 Decision | | | |
| G7 Rollout | | | |

## Compatibility, risk and control

- Promises preserved / deliberately versioned:
- Residual risks, affected users, explicit risk owner:
- State/DB impact and rollback class:
- Rollback drill result and abort signal:
- Remaining blockers: **none / listed explicitly**
- Conditions to reverse decision or revisit by date/metric:

## Sign-offs

Assessment author:  
Independent reviewer:  
Engineering/operational owner:  
Security/data/tenant owner when relevant:  
Production authorization (separate from assessment approval):  
Date, approved scope and explicit limitations:

**No populated signature = no implied approval.** Automation may propose and report; only an authorized human may approve pilot and production change.
