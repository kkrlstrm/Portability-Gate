# Decision matrix

The matrix makes the reasoning behind a verdict visible: every reason for and against every option, the evidence behind each reason, the weights the owner chose, and what would change the outcome. It is a comparison among options that are allowed to win. It never decides whether an option is allowed: that is the hard gates' job, and a score cannot override them.

## Step 1: Screen each option against the gates

For each option, record whether it can be recommended now.

| Option | Needs before it can be the verdict |
|---|---|
| STAY | G0 framed. Out if the incumbent fails a hard constraint from the intake (for example, a mandated platform it cannot run on). |
| OPTIMIZE | G0 framed; enough of G1 to locate the problem. |
| ISOLATE | As OPTIMIZE, plus the replaced part's contract identified (G3 for that boundary). |
| PARTIAL PORT | G0–G5 passed for the slice. |
| FULL MIGRATION | G0–G5 passed, and partial or in-language options shown not to meet a requirement. |

Each option ends Step 1 as:

- **ELIGIBLE**: can be the verdict now.
- **BLOCKED**: could be the verdict once named gates close. List the gates and what would close them.
- **OUT**: violates a hard constraint or a non-negotiable (correctness, authority, state integrity, recovery). Record the reason. No rating can bring it back.

## Step 2: Fix the weights

The owner sets a weight from 0 to 3 for each criterion during the intake (question H in [INTERVIEW.md](INTERVIEW.md)). Record who set them and when. The assessor does not change weights after seeing evidence. If the owner changes them later, keep both versions and show both results.

When no owner is available, use weight 2 for every criterion, mark the matrix "default weights", and cap verdict confidence at MEDIUM.

| Criterion | Question it answers |
|---|---|
| **Requirement fit** | Does the option solve the documented constraint from G0? |
| **Guarantee risk** | How likely is it to break a contract, an authorization rule, stored state or an unlisted consumer? |
| **Build and verification cost** | Effort to build it, build the judge, run the pilot and roll it out. |
| **Ongoing cost** | Maintenance, second-language upkeep, on-call load, training, dependency upkeep. |
| **Reversibility** | How hard it is to back out (rollback class R0–R3 in [VALIDATION.md](VALIDATION.md)). |
| **Team and agent fluency** | Can the people and coding agents who will maintain it work in it well? |
| **Ecosystem fit** | Libraries, tooling, platform and packaging support for what this slice needs. |
| **Time to value** | How soon the benefit arrives. |
| **Direction fit** | Does it match where the owner said the system and team are going (intake section B)? |

## Step 3: List reasons, then rate

For every option that is ELIGIBLE or BLOCKED, list the reasons for and against it. Each reason names its criterion, its evidence grade ([EVIDENCE.md](EVIDENCE.md)) and its source. Reasons come first; ratings are derived from them.

Then rate each option on each criterion from **−2 to +2 relative to STAY**. STAY is 0 on every criterion by definition, so a rating answers "better or worse than doing nothing, and by how much". The scale is deliberately coarse; finer scales suggest a precision the evidence does not have.

- Every rating cites at least one reason. A rating with no reason is not allowed.
- Each rating's confidence is the weakest grade among the reasons it rests on.
- Build and ongoing costs are usually negative for every option other than STAY. That is correct.

## Step 4: Compute, then test the result

Score = Σ (weight × rating) for each option. Then:

1. **Close-call check.** Find the smallest change that would reverse or tie the top two: one weight moved by one, or one *low-confidence* rating moved by one step. Ratings backed by REPRODUCED or PRODUCTION OBSERVED evidence are not moved in this check, because measured evidence should not be treated as negotiable. If a single such change reverses or ties them, the result is a close call. Say so, name the rating or weight that decides it, and prefer the more reversible option (lower rollback class), because the framework prefers the smallest reversible change. If both options are equally reversible, the next step is the evidence that would settle the deciding rating, often a spike.
2. **Confidence check.** If any rating on the winning option with weight 2 or 3 rests on low-confidence evidence, the verdict's confidence is at most MEDIUM. Name the ratings.
3. **What would reverse it.** State the evidence that would change the verdict, in terms someone could go and collect ("a profile showing the hot path is more than half of request time", not "more data").

## Step 5: Map the result to a verdict

- **Top option is ELIGIBLE** → that is the verdict.
- **Top option is BLOCKED** → the verdict is **INVESTIGATE**, naming the gates to close and the cheapest next step. A blocked port that scores best is a reason to collect evidence, not a reason to port.
- **All non-STAY options are OUT or score at or below 0** → STAY, with a revisit trigger.

## What the matrix may not do

- Turn a failed hard gate into a pass. Gates run first, and OUT options are not scored.
- Be reported as a number alone. The score always appears with its reasons table and the close-call result.
- Average across gates, or treat a high score as authorization. A verdict is a recommendation; authorization is the sign-off in [templates/DECISION-RECORD.md](templates/DECISION-RECORD.md).

Use [templates/DECISION-MATRIX.md](templates/DECISION-MATRIX.md).
