# Project 2 Docs: Lowball Buyer vs. Strong Seller

Two reinforcement-learning agents negotiate in a simulated market, learn from each other (self-play), get checked against bargaining theory, and then get "broken" by an adversarial agent.

Part of a two-project winter break plan (Dec 19, 2026 → Jan 19, 2027). Project 2 runs second, on working days 11–20, after Project 1 (break a tiny GPT), which lives in a separate repo with its own `P1_` docs. This repo holds Project 2 only.

## Files

| File | What it's for |
|---|---|
| `P2_01_overview.md` | Team, goals, timeline, topic coverage, decisions, parked/dropped ideas, learning rules, resume bullet |
| `P2_02_design.md` | Deep dive: concepts, environment modes, scripted agents, REINFORCE, self-play, Rubinstein theory check, exploit phase, pitfalls, references |
| `P2_03_team_split_and_checkpoints.md` | Who does what, interface contracts, day plan, backlog (P2-00 setup, then P2-01 to P2-12) with acceptance criteria, checkpoints M5–M9, git workflow, cut list |
| `P2_04_claude_context.md` | Primer for new Claude chats, rules for Claude, coding-workflow settings block, status tracker |

## Using these with Claude

1. **New chat:** attach `P2_04_claude_context.md` plus `P2_03` (tasks) and/or `P2_02` (design).
2. **Claude project (better):** make one Claude project for Project 2, add these four files, and paste the settings block from `P2_04` into the project instructions. Then commands like `/code P2-04 --guide` find tasks by ID.
3. **Keep it current:** at each checkpoint, update the status table in `P2_04` and the decision log in `P2_01`.

## In the repo

These files live in `docs/`, along with `docs/devlog.md` for the per-session log. This repo holds only Project 2; Project 1's code and `P1_` docs are in their own repo.
