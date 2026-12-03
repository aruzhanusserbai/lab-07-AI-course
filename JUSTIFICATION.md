# JUSTIFICATION — which route, and why

## 1. What was held identical

**What I wrote and what was supplied.** I wrote three functions: `bellman_backup` (one-step lookahead of value iteration
Q(s,a) = R(s,a) + γ·Σ P(s'|s,a)·V(s')), `epsilon_greedy` (how Q-learning chooses) and `q_update` (how Q-learning updates). The shop, drivers that repeat my
functions, order-up-to sweep, scoring rule and comparison tables were already given.

**The checks passed** (cells 7, 10, 21). `check_bellman_backup` tests that with V = 0 the result I expected reward, that with V = 1000 everywhere it 
adds γ·1000 (so discount is right and probabilites sum to one), and that for few (stock, order) pairs it matches average over the demand that is
computed day by day. `check_q_learning` tests that ε = 0 gives the best legal order, that ε = 1 gives only legal and different orders,
that ε = 0.2 gives greedy order about 80–93 % of the time, and also one update with known numbers (10 → 18.7) that changes only one cell. 
But they do **not** test that Q-learning converges on the shop, or that my code is fast, it can be seen only in the runs.

**What was the same for all three routes:** same shop (`ShopParams`, one fee at a time), γ = 0.95, 
one scoring rule (`score_policy`: exact expected discounted profit from stock 5 in an endless shop, no simulation noise) 
and same ten seeds 0..9 for two random routes. It can be seen in cells 3, 12 and 17, where one call to `compare_strategies` runs all three routes.

**What was not the same:** the number of days. Value iteration used 0 days (it just reads the table), sweep used 33,000 
and Q-learning 100,000 in Part 3 and 4b. Part 4c (cell 19) removes this diffrence, it gives sweep and Q-learning the same budget. 
And also value iteration got something that other two didn't get: the full transition table.

## 2. Why each route behaves as it does

**Value iteration — Bellman optimality and contraction.** Each backup looks one more day ahead, and it averages over all demands with known probabilites. 
Because γ < 1 the error becomes smaller at least by factor γ every sweep, so V settles to optimal values and its greedy policy is optimal.
I expected that it will be exact and will need no days, and it is what happened: regret 0.0 by definition, 0 days, 386 sweeps (25,476 backups) 
on the lecture shop (cell 7). It needed many sweeps cause γ = 0.95 is close to 1, so the future fades slowly.
*Where it stops applying:* when manager doesn't know demand probabilites, there is no table to back up from. Also it
would become expensive if state space was large (many products, orders on the road), cause every sweep visits every (state, order) pair.

**Order-up-to sweep — search inside a restricted family of policies.** Sweep only chooses one number S out of 11, so it needs not much data and it is very stable (sd 0.0 on all seeds, cells 12 and 17). But it can only be as good as the best rule in its family.
Without fee the optimum *is* order-up-to rule (value iteration found "order up to 4 when stock ≤ 3", score 8,460.2, the same as level 4 in cell 4), 
so sweep reached the optimum. With delivery fee the optimum becomes "wait, then order a lot" rule ((s, S) type: "order up to 6 when stock ≤ 2" at K = 200), 
and this rule is not in the family, so sweep is just stuck.
*Where it stops applying:* every time when the best policy has a shape that family can't express. Then more days don't help: 
in cell 19 its regret stays 983.3 from 30,000 to 99,000 days.

**Q-learning — sampled Bellman updates (stochastic approximation).** Q-learning uses the same Bellman equation as value iteration,
but instead of average over all next states it uses one observed day, and moves Q only by step α towards it. 
With enough exploration (ε = 0.2) and step size that becomes smaller, it can learn any policy, also "wait". 
I expected that it will beat sweep when the fee makes optimum not order-up-to, but it will need many days and will be different between seeds.
Both happened: at K = 200 its mean regret was 86.2 and sweep had 983.3, but its spread across seeds was sd 108.2 (cell 17), and with 1,000 days its mean regret was 641.8 (cell 19).
*Where it stops applying:* when days are expensive (real shop), when shop changes faster than it learns, or when table of Q values is too big to visit every cell often. And also more days don't always help with fixed ε and this step schedule: mean regret was 46.2 at 30,000 days and 86.2
at 100,000 (cell 19).

## 3. What was measured

**Conditions.** Scoring: `score_policy`, exact expected discounted return from stock 5, endless shop, γ = 0.95. Seeds: 0..9 for sweep and Q-learning. Q-learning: α = 0.5 / (1 + n/50), ε = 0.2 (the defaults, I didn't change them). Sweep: 30 episodes of 100 days per level (33,000
days) in Parts 3 and 4b. Anyone can get the same numbers if they run the notebook from top to bottom.

**Lecture shop, fee 0 (cell 12):**

| route | regret mean | spread | days |
|---|---|---|---|
| sweep | 0.0 | sd 0.0, always level 4 | 33,000 |
| value iteration | 0.0 | – | 0 |
| Q-learning | 39.2 | sd 41.5, worst score 8,341.5 | 100,000 |

**Fee K = 200 (cell 17):**

| route | regret mean | spread | days |
|---|---|---|---|
| sweep | 983.3 | sd 0.0, always level 4 | 33,000 |
| value iteration | 0.0 | – | 0 |
| Q-learning | 86.2 | sd 108.2, worst score 5,691.6 | 100,000 |

**Same budget of days, K = 200 (cell 19), mean regret:**

| days | Q-learning (sd, max) | sweep (days used, max) |
|---|---|---|
| 1,000 | 641.8 (355.3, 1,424.8) | 1,004.2 (2,200, 1,192.5) |
| 3,000 | 351.4 (221.3, 747.6) | 1,004.2 (2,200, 1,192.5) |
| 10,000 | 204.6 (203.2, 687.3) | 1,004.2 (9,900, 1,192.5) |
| 30,000 | 46.2 (40.5, 135.5) | 983.3 (29,700, 983.3) |
| 100,000 | 86.2 (108.2, 373.9) | 983.3 (99,000, 983.3) |

**Why K = 200.** In cell 14 the best order-up-to rule loses 54.3 tenge at K = 50, 352.1 at
K = 100 and 983.3 at K = 200. I wanted a fee where the loss is much bigger than spread of
Q-learning across seeds (sd 41.5 on the lecture shop), so diffrence between routes can't
be just noise. At K = 50 the loss is about the same size as this spread. Also K = 200 is equal to
margin of one unit (500 − 300), so it is clear and realistic level.

**Why regret and not score.** With a fee scores can drop a lot and even can be negative, so
percentage would mean nothing, and regret is "tenge lost against the best possible", it is the same unit for
every shop. **Why the same seeds:** so every random route gets the same random demand, and if there is
diffrence between routes it comes from the route, not from luck.

## 4. The choice, and what would reverse it

**My recomendation depends on what the manager knows.**

- **A manager who knows the demand probabilites** (for example from years of sales records) and can
  write down the transition table: **value iteration.** It gave the exact optimum on both shops
  (regret 0.0) with 0 days of experience, in 0.01–0.02 s (cells 12, 17). Nothing can score higher.
- **A manager with no delivery fee** who has only a simulator: **the order-up-to sweep** is
  enough. On the lecture shop it reached the optimum (regret 0.0 on all 10 seeds) with 33,000
  simulated days, and Q-learning needed 100,000 days and still had mean regret 39.2 (cell 12).
- **A manager with a delivery fee and only a simulator (no table):** **Q-learning.** At K = 200
  it lost 86.2 tenge on average and sweep lost 983.3 (cell 17), the gap is about 8 times its own
  spread, and its mean beats the sweep at every budget starting from 1,000 days (cell 19).

The manager that I mainly argue for is the last one, but with a real shop: who has only the days that
pass. For him every day of learning costs real money. 3,000 days (about 8 years) is the smallest
budget where the worst run of Q-learning (747.6) beat the sweep, and near-optimum (46.2) needed 30,000
days (about 82 years) (cell 19). So for real shop without simulator I would not run
Q-learning live, I would first estimate demand probabilites from sales records and then use value
iteration.

**What would reverse the choice.**
- If demand probabilites are unknown and can't be estimated → value iteration is not
  available, so sweep (no fee) or Q-learning in a simulator (with a fee).
- If the fee is 0 or very small (K = 50: sweep loses only 54.3, cell 14) → sweep is good
  enough and it needs much less days than Q-learning.
- If there is only few hundred days → Q-learning is not reliable (at 1,000 days its worst run,
  1,424.8, was worse than the worst run of sweep, 1,192.5).
- If demand changes with the date (salary days, holidays) → none of these policies is right,
  cause stock alone is not enough anymore to decide (see section 5).

## 5. What this comparison cannot settle

- **One shop, ten seeds.** All results come from one invented shop and 10 seeds. Q-learning
  ranking between 30,000 and 100,000 days (46.2 vs 86.2) is within its spread (sd 40.5 and 108.2),
  so I can't say if more days made it worse, it can be noise or property of the step schedule.
  The diffrence at K = 0 between Q-learning (39.2) and sweep (0.0) is about the size of
  Q-learning spread (41.5), so it is weak finding.
- **Settings I did not vary.** I used only default α schedule and ε = 0.2. Different step
  size or decaying ε maybe could change Q-learning numbers a lot (the README says that constant
  α = 0.1 got worse with more days). I tested only six fees for the sweep-vs-optimum table and
  only K = 200 for the full comparison.
- **The model's assumptions.** Demand has the same distribution every day, the product doesn't
  spoil, orders arrive right away, and if demand is not met it is just lost. In a real shop with salary days or holidays the
  best order would also depend on the date, and all three routes would search in the wrong
  space. "Optimum" of value iteration is optimal only for the model, and it is only as good as
  estimated probabilites.
- **Time.** `sec/run` was measured only once on Colab, so it is just indicative.

**What I would run next:** more seeds (for example 50) to make the spread smaller, few other fees (100, 300)
for the full comparison, and small sweep over α and ε for Q-learning. And this makes section 4 weaker:
"Q-learning beats the sweep with a fee" is solid (the gap is many times bigger than spread), but the exact
number of days that Q-learning needs is not.

## 6. AI-use declaration

I used Claude (Anthropic). Claude explained me the three routes, the notebook cells and what the outputs mean using everyday example (a bakery that orders bread). I answered its questions in my own words. Claude gave me the three functions (`bellman_backup`, `epsilon_greedy`, `q_update`) with line-by-line explanation.
