# Portability Gate — Decision Matrix

> Method: [DECISION-MATRIX.md](../DECISION-MATRIX.md). Gates screen options first; a score never overrides a gate. Grades: [EVIDENCE.md](../EVIDENCE.md).

- Assessment ID:
- Weights set by (name/role) and date, or "default weights":
- Weights changed later? (keep both versions):

## 1. Gate screen

| Option | ELIGIBLE / BLOCKED / OUT | Gates still open, or reason it is out | What would close them |
|---|---|---|---|
| STAY | | | |
| OPTIMIZE | | | |
| ISOLATE | | | |
| PARTIAL PORT to … | | | |
| FULL MIGRATION to … | | | |

## 2. Weights (0–3, fixed before rating)

| Criterion | Weight | Owner's note |
|---|---|---|
| Requirement fit | | |
| Guarantee risk | | |
| Build and verification cost | | |
| Ongoing cost | | |
| Reversibility | | |
| Team and agent fluency | | |
| Ecosystem fit | | |
| Time to value | | |
| Direction fit | | |

## 3. Reasons

One row per reason. Every rating in section 4 cites reason IDs from here.

| ID | Option | For / against | Criterion | Reason | Grade | Source |
|---|---|---|---|---|---|---|
| R1 | | | | | | |
| R2 | | | | | | |

## 4. Ratings (−2 to +2, relative to STAY = 0)

| Criterion (weight) | OPTIMIZE | ISOLATE | PARTIAL PORT | FULL MIGRATION |
|---|---|---|---|---|
| Requirement fit () | rating · reasons · confidence | | | |
| Guarantee risk () | | | | |
| Build and verification cost () | | | | |
| Ongoing cost () | | | | |
| Reversibility () | | | | |
| Team and agent fluency () | | | | |
| Ecosystem fit () | | | | |
| Time to value () | | | | |
| Direction fit () | | | | |
| **Score (Σ weight × rating)** | | | | |

OUT options are not rated. STAY's score is 0.

## 5. Result

- Ranking:
- Close-call check: the smallest single change that reverses the top two, and whether the result is close:
- Confidence check: weight 2–3 ratings on the winner that rest on low-confidence evidence:
- Verdict from step 5 (top ELIGIBLE option / INVESTIGATE because the top option is BLOCKED / STAY):
- Decisive reasons (IDs):
- What would reverse it (evidence someone could collect):
