# Project 2: Team Split, Backlog, and Checkpoints

Person A = `____` (GitHub `____`). Person B = `____` (GitHub `____`).

## How the split works

- **Both people build Project 2.** In each stage, A and B build different pieces in parallel, then meet at a **merge checkpoint** to integrate, demo, and explain each other's code.
- **Ownership:** A owns 5 tasks and B owns 6. P2-00 (setup) and P2-12 are shared. Counting Project 1, it evens out to 12 tasks each.
- **Checkpoint numbering continues from Project 1** (M5–M9), even though Project 1's M0–M4 tags live in its own repo.

| | Project 2 pieces |
|---|---|
| **Person A** | Tournament and metrics, policy network + REINFORCE, training harness, self-play loop, adversarial retraining |
| **Person B** | Environment (both modes), scripted agents, best-response checks, Rubinstein experiments, mode B study, exploit training (using A's REINFORCE) |

- **Warm-up kata (Day 11 morning, both alone, then compare):** REINFORCE on a 3-armed bandit. This makes sure both people understand policy gradients, not just A.
- **Interface contracts first:** agree on the signatures below at the start of Day 11 and commit them as stubs. Then nobody waits on the other person; you code against the stub until the real piece merges.

### Interface contracts

```python
# src/env.py
class NegotiationEnv:
    def __init__(self, mode: str, K: int, delta: float, cap: int, first_mover: str | None): ...
    def reset(self, seed: int | None = None) -> dict:  # {"buyer": obs, "seller": obs}, plus whose turn
    def step(self, action: int) -> tuple[dict, dict, bool, dict]:  # obs, rewards {"buyer","seller"}, done, info
    def action_mask(self, role: str) -> np.ndarray:  # bool, length K + 2 (offers, accept, walk)

# src/agents/base.py
class Agent:
    def act(self, obs: np.ndarray, mask: np.ndarray) -> int: ...
```

## Day plan (working days, not calendar days)

| Working day | Stage | Ends with |
|---|---|---|
| Before 11 | P2-00 setup (any time once this repo exists) | |
| 11–12 | Stage 1: environment + scripted agents | M5 |
| 13–15 | Stage 2: REINFORCE vs. fixed opponents | M6 |
| 16–17 | Stage 3: self-play + theory | M7 |
| 18 | Stage 4: exploit | M8 |
| 19–20 | Final write-up and repo polish (both projects' repos) | M9 (`v1.0`) |

### Calendar (fill in once trip dates are known)

| Working day | Date | A available? | B available? | Notes |
|---|---|---|---|---|
| 11 | | | | |
| 12 | | | | M5 |
| 13 | | | | |
| 14 | | | | |
| 15 | | | | M6 |
| 16 | | | | |
| 17 | | | | M7 |
| 18 | | | | M8 |
| 19 | | | | |
| 20 | | | | M9: must be on or before Tue Jan 19, 2027 |

If only one person is available on a day, that person works on their own tasks; merges wait until both are back.

## Backlog

Format: **ID: title (owner)**, then what it depends on, then acceptance criteria (AC). A task is done only when every AC box is checked, tests pass, and the other person has reviewed it.

### Setup (before Day 11, both)

**P2-00: Repo and environment (both)**
Depends on: nothing. Same steps as Project 1's P0-01, done again in this repo.
- [ ] Repo matches "Repo layout" below; the `P2_` docs are in `docs/`.
- [ ] Python 3.11+ venv: `python -m venv .venv`, then `source .venv/Scripts/activate` (Git Bash on Windows).
- [ ] PyTorch, NumPy, Matplotlib, and pytest installed and pinned in `requirements.txt`.
- [ ] `.gitignore` covers `.venv/`, `.env`, `__pycache__/`, and checkpoints; `.env` is untracked (`git rm --cached .env`) and `.env-example` is committed.
- [ ] Prettier set up the same way as Project 1 (`.prettierrc`, `.vscode/settings.json`).
- [ ] `python -m pytest -q` runs one dummy test green for both people.
- [ ] `README.md` has the setup steps.

### Stage 1: environment + scripted agents (Days 11–12)

**P2-01: Negotiation environment, both modes (B)**
Depends on: P2-00, interface contracts.
- [ ] Hand-scripted episodes with payoffs worked out on paper give the correct rewards in mode A and mode B, for both roles (tests).
- [ ] Masks: no accept with no offer on the table; no walk-away in mode A (tests).
- [ ] Episodes end on accept, walk-away, random closing (mode A), or the cap; reproducible from a seed (test).

**P2-02: Scripted agents (B)**
Depends on: P2-01.
- [ ] Random, fixed markup (buyer and seller), Boulware, Conceder, and tit-for-tat agents.
- [ ] Fuzz test: 10,000 episodes with only legal actions.
- [ ] Boulware's offer at $t = T/2$ concedes less than Conceder's (test).

**P2-03: Tournament and metrics (A)**
Depends on: interface contracts (use a stub env until P2-01 merges).
- [ ] Round-robin runner with a CSV of: deal rate, efficiency, surplus shares, rounds, lowball ratio.
- [ ] Metrics hand-checked on 3 scripted episodes (test).
- [ ] Rational scripted agents never close a deal outside the ZOPA (test).

**M5 checkpoint:** baseline tournament results for both modes. Explain-back: A explains the env's turn logic, B explains the metrics. Tag `m5-env`.

### Stage 2: REINFORCE vs. fixed opponents (Days 13–15)

**P2-04: Policy network and REINFORCE (A)**
Depends on: the Day 11 kata.
- [ ] Masked softmax: illegal actions get exactly 0 probability (test).
- [ ] REINFORCE with baseline, entropy bonus, and advantage normalization.
- [ ] Learns the best arm of a 3-armed bandit within a fixed number of updates (test).

**P2-05: Training harness vs. fixed opponents (A)**
Depends on: P2-01, P2-02, P2-04.
- [ ] Trains a buyer vs. a chosen scripted seller and a seller vs. a chosen scripted buyer; logs curves; saves checkpoints.
- [ ] The learned buyer beats every scripted buyer against fixed-markup and Boulware sellers on fixed evaluation seeds.

**P2-06: Best-response checks (B)**
Depends on: P2-05.
- [ ] For 2 scripted opponents, the analytic best response is worked out on paper.
- [ ] The learned policy's average payoff is within a stated tolerance of the best response's; deviations explained.

**M6 checkpoint:** training-curve plots plus the best-response table. Tag `m6-rl-learns`.

### Stage 3: self-play + theory (Days 16–17)

**P2-07: Self-play loop with opponent pool (A)**
Depends on: P2-05.
- [ ] Alternating training with configurable N updates per side.
- [ ] Snapshots saved every K updates; sampling is configurable (latest-only vs. pool).
- [ ] Cross-play payoff matrix over snapshots and scripted agents, saved as a heatmap.

**P2-08: Rubinstein experiments (B)**
Depends on: P2-07.
- [ ] Mode A sweep over $\delta \in \{0.5, 0.7, 0.9, 0.95\}$, with the cap satisfying $\delta^{\text{cap}} < 0.01$.
- [ ] Plot of learned first-proposer share vs. $\frac{1}{1+\delta}$; error per $\delta$ reported.
- [ ] Unequal-$\delta$ run compared with $\frac{1-\delta_2}{1-\delta_1\delta_2}$.

**P2-09: Mode B self-play study (B)**
Depends on: P2-07.
- [ ] Self-play agents vs. scripted agents on all mode B metrics.
- [ ] Latest-only vs. pool comparison.

**M7 checkpoint:** theory plot and cross-play heatmap. Tag `m7-selfplay`.

### Stage 4: exploit (Day 18)

**P2-10: Exploit training (B)**
Depends on: P2-07. B uses A's REINFORCE code here, which doubles as hands-on learning of it.
- [ ] Fresh buyer trained only against a frozen best seller $S^*$.
- [ ] Exploitability gap reported; at least 3 traced episodes explaining what the exploit does.

**P2-11: Adversarial retraining (A)**
Depends on: P2-10.
- [ ] The exploiter is added to the seller's pool, the seller is retrained, and the exploit is rerun, for about 3 rounds.
- [ ] Plot: exploitability per round.

**M8 checkpoint:** tag `m8-exploit`.

### Final (Days 19–20)

**P2-12: Project 2 report and repo README (both)**
Depends on: everything above.
- [ ] `REPORT.md` with numbers and plots.
- [ ] `README.md` presents Project 2 (one paragraph, the key plot, and how to run) and links to the Project 1 repo.
- [ ] Resume bullet filled in (template in `P2_01`).
- [ ] A fresh clone runs `python -m pytest -q` green.

**M9 checkpoint:** tag `v1.0`.

## Merge checkpoint protocol (every M5–M9)

1. Every task in the stage has merged to `main` through a reviewed PR.
2. `python -m pytest -q` is green on `main`.
3. **Demo:** run the stage's main script end to end from a fresh pull.
4. **Explain-back:** each person explains the other's main component and answers 3 questions about it (Claude can generate the questions).
5. Update the status table in `P2_04`, the decision log in `P2_01` if anything changed, and `docs/devlog.md`.
6. Tag and push: `git tag -a m5-env -m "M5: environment and baselines"` and then `git push --tags`.
7. **Re-plan:** compare against the calendar. If you're behind, apply the next item on the cut list.

## Git workflow

- **Never push to `main` directly;** everything goes through a PR. Turn on branch protection if your GitHub plan allows it.
- **Branches:** `<ID>-<slug>`, e.g. `P2-01-env`, `P2-04-reinforce`. No `p2/` prefix: this repo holds only Project 2.
- **PR title:** `[P2-04] Policy network and REINFORCE`. The body lists the AC checkboxes from this file.
- **Review:** the other person pulls the branch, runs the tests, reads all the code, and asks at least one question. The author answers before merge.
- **Commit messages** end with the AI-use line from `P2_04`.
- **Large files:** put checkpoints and `.venv/` in `.gitignore`; commit only small result plots and CSVs.

## Repo layout

This repo (`hrothschild5/FloorFinder`) holds only Project 2, with the code at the repo root. Project 1 is in its own repo.

```
FloorFinder/
  README.md
  REPORT.md
  requirements.txt
  .env-example               # copy to .env (gitignored)
  docs/                      # P2_ docs + devlog.md
  configs/
  src/
    env.py  tournament.py  metrics.py  train.py  selfplay.py  exploit.py
    agents/       base.py  scripted.py  reinforce.py
    analysis/     rubinstein.py  plots.py
  tests/
  results/
```

## Cut list (apply in this order if trips take more time)

| Order | Cut | Saves |
|---|---|---|
| 1 | P2-11 adversarial retraining (keep P2-10) | ~0.5 day |
| 2 | P2-09 mode B self-play study (keep the mode A theory check) | ~1 day |
| 3 | Final write-up in 1 day instead of 2 (write report sections as each stage finishes) | ~1 day |

With all cuts, Project 2 takes about 7.5 working days and still has the headline result: self-play matching Rubinstein, plus an exploit.

## Daily rhythm

- **Async standup** each work day (a text message is fine): what I did, what I'll do, what's blocking me.
- **Dev log:** 3–5 lines per session in `docs/devlog.md`.
- **Pair up when stuck:** if either of you is blocked for more than about 45 minutes, call and pair on it before asking Claude.
