# Project 2 Overview and Decisions

## Team and goal

- **Team:** two MEng CS students (Virginia Tech, Innovation Campus), with a focus on cybersecurity and AI. Fill in: Person A = `____`, Person B = `____`.
- **Goal:** resume projects that teach the most and give the most hands-on experience.
- **Main constraint:** build it ourselves. In the past we leaned on AI to write code; this time AI (Claude) is a tutor and reviewer only (see "Learning rules").
- **Dev setup:** Windows 11 + Git Bash. Project 2 runs fine on CPU.

## Timeline

- **Whole break:** Sat Dec 19, 2026 → Tue Jan 19, 2027. Trips TBD; map them in the calendar in `P2_03`.
- **Project 1** (break a tiny GPT) runs first, on working days 1–10, in its own repo with its own `P1_` docs. This repo holds Project 2 only and gets its own setup (P2-00 in `P2_03`).
- **Project 2:** working days 11–20. Days 19–20 are the final write-up for both projects.
- **If trips take more time:** the cut list in `P2_03` gets Project 2 down to about 7.5 working days.
- **Why second:** it reuses the PyTorch and training-loop skills from Project 1. Both people work on both projects.

## Summary

Build a simulated market where a buyer and a seller trade offers over one item. Write REINFORCE (a basic policy-gradient RL method) from scratch, then:

1. train both agents against scripted opponents
2. train them against each other (self-play with an opponent pool)
3. check the results against Rubinstein's bargaining theory
4. train an adversarial buyer to exploit a frozen seller, then retrain the seller to close the hole

Full design: `P2_02_design.md`.

## Topic coverage

Target topics: ML, AI (the two we care most about), cybersecurity, quantum computing.

| | ML | AI | Cybersecurity | Quantum |
|---|---|---|---|---|
| Project 2 | Heavy (policy gradients) | Heavy (multi-agent RL, game theory) | Moderate (adversarial policies, exploitability) | None |

**Quantum gap:** neither project covers quantum. Optional add-on if there's slack (1–2 days, not in the plan): run Grover's search in Qiskit's simulator to brute-force a tiny toy key, showing why quantum computers cut key search from $2^n$ to about $2^{n/2}$ tries.

## Decision log

| Date | Decision | Why |
|---|---|---|
| Dec 19 | Project 2 = buyer vs. seller self-play in simulation | Clean two-agent RL problem, with a game-theory answer key to check learning |
| Dec 19 | Project 2 runs after Project 1 | Reuses PyTorch/training fundamentals from Project 1 |
| Dec 19 | Both people work on both projects, split within each | Maximizes learning; the explain-back rule makes sure each person understands the other's half |
| Dec 19 | Two environment modes: complete information (theory check) and incomplete information (realistic) | Mode A has an exact answer key; mode B is closer to real haggling |
| Dec 19 | **Dropped:** ML bot that lowballs real people on Facebook Marketplace | Breaks Meta's terms (scraping, automated messages) and manipulates real people. Replaced by the simulated market in this project |
| Dec 20 | Project 2 in its own repo (FloorFinder), separate from Project 1; code at the repo root | Each repo holds one project, so paths and branch names need no `p2_` or `p2/` prefix |

## Parked ideas (so future chats don't re-pitch them from scratch)

- **Auction bidding agent:** RL agent should rediscover truthful bidding in second-price auctions and bid shading in first-price auctions; verify revenue equivalence by simulation. A possible follow-up project that reuses this project's RL code.
- **Language-based negotiators:** agents that negotiate in text with a language model on top of the strategy. Out of scope for this break.
- **Real negotiation data:** CraigslistBargain and Deal or No Deal are listed as stretch goals in `P2_02`.

## Learning rules (no AI-written code)

1. **Turn off AI autocomplete** (Copilot and similar) in your editor for the whole break.
2. **Build core pieces by hand first:** environment and turn logic, scripted agents, metrics, masked policy network, REINFORCE, self-play loop. Use libraries only for tensors, autograd, and plotting.
3. **Read the primary source first:** before coding a piece, read the relevant section of its paper or book chapter (references in `P2_02`).
4. **Explain-back before merge:** the reviewer explains the PR's code back to the author, and the author answers 3 questions about it. No merge until both can explain it.
5. **Dev log:** each person writes 3–5 lines per work session in `docs/devlog.md`: what you did, the bug you hit, any decision you made. It doubles as interview material.
6. **Claude is a tutor:** it explains concepts and math, gives hints, reviews diffs, and explains errors. It does not write core code. Agreed exceptions (fill in together): `________` (for example matplotlib plotting boilerplate).

## Resume target (fill in the numbers at the end)

"Built a two-agent negotiation environment and trained buyer/seller agents with self-play RL (REINFORCE written from scratch); learned agents came within __% of Rubinstein bargaining predictions, and an adversarial buyer exploited a frozen seller for __% more surplus before adversarial retraining closed the gap to __%."
