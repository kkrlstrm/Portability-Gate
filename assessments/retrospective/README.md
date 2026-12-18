# Retrospective cases: can the gate say yes?

The first field test ([2026-11-07](../2026-11-07/README.md)) returned STAY or OPTIMIZE three times. A gate that has only ever said no has not shown it can say yes. These cases apply Portability Gate v0.2 to two published migrations whose outcome is known, using only what the teams wrote.

| Case | Move | What the gate concludes | Matches what the team did? |
|---|---|---|---|
| [Discord Read States](discord-read-states.md) | One Go service → Rust | Before the pilot: **INVESTIGATE** (port tied with STAY, and blocked until a pilot). After the load test: **PARTIAL PORT**, not a close call | Yes. Discord load-tested, canaried and rolled out one service |
| [Dropbox Nucleus](dropbox-nucleus.md) | Desktop sync engine, Python → Rust, with a new data model | A full rewrite clears STAY, OPTIMIZE, ISOLATE and PARTIAL PORT. Formal verdict **INVESTIGATE** until a pilot. The choice of Rust over a same-language redesign is a **close call** the write-up does not settle | Partly. The gate supports the rewrite; it would have asked for evidence on the language choice that the post does not show |

## How to read these cases

- **Grades.** To a reader, every claim here is EXTERNAL REPORT: it comes from a published post. To test the method, each case plays the role of the original team's assessor and shows in brackets the grade a claim would have had for them (for example, Discord's own load test would be REPRODUCED for Discord). Claims the posts do not cover are UNKNOWN.
- **Weights and ratings are illustrative.** They are this assessor's reading of the posts, not numbers the teams published. The matrices show how the method reasons; they do not claim to reproduce either team's deliberation.
- **Survivorship.** Both migrations succeeded and were written up because they succeeded. These cases show the gate *can* reach yes on a well-evidenced migration. They cannot show how often it would wrongly approve or wrongly block one; that needs failed or abandoned migrations, which are rarely published.

## What the cases taught the framework

1. **The matrix exposes mixed motives.** Discord stated two motives: fixing latency spikes and proving Rust as a service language. In the matrix the second carries enough weight that, without it, the port scores below STAY. Discord's post says this openly; the matrix makes the same thing visible in any assessment where a strategic goal is doing work behind a performance argument.
2. **Redesign and language change are separate decisions.** Dropbox's case for rewriting rests on its data model. Its case for Rust specifically is stated after the fact. The gate separates "rewrite" from "rewrite in another language" and asks for evidence on each.
3. **Load tests and canaries are not a judge.** Discord's canary found missing edge cases. A G4 judge with seeded faults is meant to find those before production traffic does.
4. **The close-call check needed a limit.** Applied naively, it treated Discord's measured load-test result as movable. It now moves only weights and low-confidence ratings.
