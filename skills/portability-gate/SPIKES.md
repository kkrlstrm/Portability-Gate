# Spikes

A spike is a small, throwaway build that answers one question about an option before anyone commits to the dependency census, the judge and a pilot. It turns a paper guess in the G2 comparison into a measured answer, cheaply.

A spike is not a pilot. A pilot (G5) runs the real slice on a representative workload behind a validated judge, and is the evidence a migration is approved on. A spike runs a fragment in isolation and can only say whether something is feasible and roughly what it costs. Spike results are graded **SPIKE RESULT** ([EVIDENCE.md](EVIDENCE.md)) and never count as G1, G4 or G5 evidence.

## Good spike questions

Each spike answers exactly one question, chosen because the answer could change a rating in the [decision matrix](DECISION-MATRIX.md).

- **Ecosystem**: does the target language have a working equivalent of dependency X for this use? Does it build for the platforms the intake listed?
- **Boundary cost**: what does one call across the proposed boundary cost (FFI, subprocess, serialization) on a small fixed input?
- **Replica**: what does one representative function or endpoint look like reimplemented in the target, fed the same copied fixtures as the original? Compare code size and shape, and time it, labelled as a micro-measurement.
- **In-language fix**: does the obvious optimization in the current language move the hot path at all? Spikes are not only for ports: often the most useful spike is the one that shows OPTIMIZE is enough.
- **Packaging**: can the candidate be built, packaged and installed the way the current system is distributed?

A question like "is Rust faster than Python for this service?" is too broad for a spike. It needs a pilot.

## Rules

1. **Approval first.** Each spike needs an explicit yes, either per spike or as a standing permission given at intake (question 17 in [INTERVIEW.md](INTERVIEW.md)) with a cap on the number of spikes and the time per spike. Non-interactive runs build no spikes unless the original request authorized them.
2. **Outside the target repository.** Work in a scratch directory outside the target's working tree. Copy in the files and fixtures you need. Do not create branches, worktrees or commits in the target repository.
3. **Isolated environment.** Install packages only into the spike's own environment (a virtual environment, a local `node_modules`, a local cargo target directory). List what will be installed when asking for approval, pin versions, and use only packages from the language's main registry.
4. **No live systems.** No production calls, no internal network access, no credentials, no real customer data. Fixtures are copied or synthetic.
5. **Time-boxed.** Declare the time box before starting. When it runs out, stop and record what was learned, including "could not get it to build in the time box", which is itself a result.
6. **Record negative results** the same way as positive ones.
7. **Never promoted.** Spike code is deleted or archived with the assessment. It does not become the start of the port. If a pilot is approved later, it starts from G5 with its own judge.

## Recording

Use [templates/SPIKE.md](templates/SPIKE.md) for each spike: the question, the matrix rating it could change, the hypothesis, approval, location, time box, environment, what was built, commands run, raw results, why the result is not representative, the effect on the matrix, and cleanup.
