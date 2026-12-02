# DECOMPOSITION — the task in named parts, before any code

**Goal.** A shop with one product must decide every morning how many units to order from the
supplier. I need to find a good ordering rule using three different routes, compare them fairly, check
if the answer still holds when the shop changes, and recommend one route.

## 1. The subproblems

| # | Name | What it does |
|---|------|--------------|
| S1 | **Shop model** | Describes one day: stock in the morning → order → random demand → sales, leftover stock and profit of the day. All other parts use the same shop. |
| S2 | **Policy scoring** | Gives one number to any ordering rule: its expected discounted profit from the starting stock (γ = 0.95), and its regret against the optimum. It only *measures* a rule, it never *searches* for one. |
| S3 | **Route A: order-up-to sweep** | Tries simple rules "every morning fill the shelf up to S" for S = 0..10 by simulating days, and keeps the best one. It needs only a simulator. |
| S4 | **Route B: value iteration** | Computes the best order for every stock level from the known probabilities of demand, without living even one day. It needs the full transition table. |
| S5 | **Route C: Q-learning** | Learns from experience: it orders, sees what happened, adjusts its estimate, and sometimes tries a random order just to learn about it. It needs only days, no table. |
| S6 | **Fair comparison** | Runs all three routes on the same shop, the same γ, the same scoring rule (S2) and the same ten seeds, and reports regret with its spread across seeds. |
| S7 | **Change one condition** | Adds a delivery fee K that is paid on every day with an order, and repeats S6; then gives the sweep and Q-learning the same number of days to see what a budget of days gives. |
| S8 | **Choice and justification** | Recommends one route for a specific shop manager, based on the numbers from S6–S7 and the principles behind each route, and also the conditions that would change the choice. |

**Why three routes are three subproblems, not one.** They need different inputs: a simulator
(S3), the full table of probabilities (S4), or only days of experience (S5). Which of these the
manager really has is the main point of the final choice (S8), so the routes must stay separate.

**Why scoring (S2) is separate from the routes.** If each route judged itself by its own
measure, the numbers would not be comparable. One shared scoring rule makes the comparison fair.

**Completeness check.** Every phrase of the task goes to one subproblem: "the shop" → S1,
"score by one rule" → S2, "three routes" → S3–S5, "compare" → S6, "change one condition" →
S7, "recommend in writing" → S8. No subproblem does the job of another one: S2 measures, S3–S5 search,
S6–S7 set up the experiments, S8 decides.

## 2. Inputs, outputs and data flow

| # | Inputs | Outputs | When something is wrong |
|---|--------|---------|-------------------------|
| S1 Shop model | shop parameters: capacity 10, price 500, unit cost 300, holding 40, shortage 100, demand probabilities for 0..6 units, delivery fee K; for one day: stock `s`, order `a` | either the full model: `p_next` (11, 11, 11) = P(next stock \| order, stock), `reward` (11, 11), `mask` (11, 11, bool, legal orders); or one sampled day: reward `r`, next stock `s'` | if an order doesn't fit on the shelf it is illegal (`mask` is False) and it is never taken |
| S2 Policy scoring | policy (11, 11), γ = 0.95, optimum (float, tenge) from S4 | score (float, tenge), regret = optimum − score (float, tenge) | a policy with an illegal order is rejected; if regret is below 0, it means S4 is not optimal (bug in S4) |
| S3 Sweep | simulator from S1, number of episodes, seed | best level S, its policy, days used | — |
| S4 Value iteration | `p_next`, `reward`, `mask`, γ | values `V` (11,), greedy policy (11, 11), number of sweeps; 0 days used | if `V` doesn't settle, it stops and reports it instead of returning a policy |
| S5 Q-learning | only days `(s, a, r, s')` from S1, γ, step size α, ε, number of days, seed | table `Q` (11, 11), greedy policy (11, 11) | too few days → bad policy; it shows up as a big regret in S2 |
| S6 Fair comparison | the three policies, the optimum, seeds 0..9 | table per route: regret mean, sd, min, max, days used, backups, seconds | if a difference is smaller than the spread across seeds, it is not counted as a finding |
| S7 Change one condition | fee K > 0, day budgets 1 000 … 100 000 | the S6 table at fee K; regret of the sweep and of Q-learning at each budget | — |
| S8 Choice | tables from S6 and S7 | written recommendation (JUSTIFICATION.md) | — |

**Data flow.**

    S1 ──► S3, S4, S5      the shop goes to every route
    S4 ──► S2              score of value iteration is the optimum for regret
    S3, S4, S5 ──► S2      every policy is scored by the same rule
    S2 ──► S6 ──► S7 ──► S8

S5 gets only sampled days from S1, never `p_next` or `reward`, and this is what makes it model-free.
S4 gets the full table and doesn't live any days. Each subproblem can be built just from its own row,
because its inputs and outputs are named with their types and shapes.

## 3. Constraints, assumptions and the reason for the split

**Constraints.**
- S5 (Q-learning) can't read `p_next` or `reward`, it learns only from days. S4 (value
  iteration) can use the full table but doesn't live any days. S3 (sweep) can only simulate.
- S2 is the only place where a policy gets a score, and no route can report its own score.
- S6 and S7 must keep everything the same for every route: the same shop, γ = 0.95, the same scoring
  rule and the same seeds 0..9. Only the route itself can be different.
- In S7 the fee K must be above 0, and only one condition changes at a time.

**Assumptions** (and the subproblem where each one matters).
- Demand has the same distribution every day: no salary days, no holidays, no seasons (S1, and
  through it every route). In a real shop demand is higher at the start of the month or before a holiday.
- The product doesn't spoil, so keeping it costs only the holding cost of 40 tenge a night (S1).
- An order arrives right away, before the day's demand, so the stock on the shelf is everything that
  manager needs to know (S1, S4, S5).
- If demand is not met, it is just lost, it is not kept for tomorrow (S1).
- Ten seeds are enough to see the spread of the random routes (S6, S7).

**Why this split.** I split by *what each route needs to know*: a simulator, the full
table, or only days. The final recommendation (S8) depends exactly on this difference,
so each route is its own subproblem with its own inputs. Scoring (S2) is separate from the
routes, so all of them are measured with one ruler.

**Alternative split I considered and rejected.** Split by stage of work instead of by route:
(1) "train" all three routes, (2) "evaluate" them, (3) "report". I rejected it, because the
"train" part would mix three routes with completely different inputs (a table vs. only days)
in one box, and it would hide the main difference between them, and the choice in S8 is
exactly about this difference. Also it would be easy to let a model-free route see the model by accident.

**The assumption that would hurt most if it was wrong:** that demand is the same every day. If
demand depends on the day of the month or on holidays, then the stock on the shelf is not
enough anymore to decide the order, the best order would also depend on the date. Then all three routes
would look for a rule in the wrong space, and even the "optimum" of value iteration would be
optimal only for a shop that doesn't exist.
