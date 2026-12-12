# Quickstart — one case, start to verdict in 10 minutes

This walkthrough runs one anonymized case from
[`worked-example.md`](worked-example.md) (Case G) through the whole
kit: pre-register → checkpoint → verdict. The figures are historical
paper results illustrating the rubric — not promises about anything.
Paper only; nothing here is financial advice.

**The strategy under test:** an LLM seat given a charter to time a
broad index, on a $10,000 virtual book. Two seats ran the same
charter in rising and falling windows. We follow two of the four
runs, because they die at two different gates.

## Step 1 — Pre-register before day 1

Copy [`../templates/preregistration.md`](../templates/preregistration.md)
and freeze it. The load-bearing lines for this case:

```text
Strategy:        LLM discretionary index timing, v1 (per-seat runs)
Starting capital: $10,000 virtual (required — no capital, no verdict)
Job type:        index-replacement (timing a broad index vs holding it)
Benchmark:       rising window (≥ +3%) → buy-and-hold, upside capture
                 UC = (R−C)/(B−C) must be ≥ 35%
                 falling/sideways → cash; R−C < −0.5pp fails
Window:          56 trading days, checkpoints D20 / D40 / D56
Activity floor:  ≥ 1 / 3 / 4 completed independent rounds by D20/D40/D56
                 (round = flat → flat, counted by distinct entry day)
Value floor F:   max($10, $10,000 × 0.50% × 56/56) = $50
Costs:           adverse slippage + fees deducted; idle cash earns the
                 same short rate as the cash control; stress case ×2
LLM seat:        model + version, prompt, tools, sampling — frozen
Extensions:      none. Miss the bar by the deadline → archived.
```

With an agent: *"Pre-register this strategy idea under the backtest
discipline skill"* — then check every blank is filled before day 1.

## Step 2 — Run to the checkpoint, hands off

No parameter tuning mid-window. A changed rule is a new strategy ID
with a new window; the old window becomes development evidence only.
Register every variant tried, not just the winner.

## Step 3 — Judge in check order

Use
[`../templates/checklist-after-cost-benchmark.md`](../templates/checklist-after-cost-benchmark.md).
Order is fixed — **risk → validity → activity → economics** — and the
first terminal hit stops. You do not get to skip ahead to a flattering
return number.

### Run A: Seat 1, rising window — dies on activity

Return so far: **+2.50%**. Tempting to call that promising. The
checklist doesn't care yet:

1. **Risk** — no hard-line breach. Pass.
2. **Validity** — records complete, no lookahead. Pass.
3. **Activity** — fewer than 3 completed rounds by D40, against the
   pre-registered floor. **Stop.**

Verdict: **`REJECTED-INACTIVE`**. The +2.50% never gets judged,
because a strategy that barely trades has not produced evidence —
it has produced an anecdote. "No opportunity" vs "had opportunity,
didn't act" is recorded as a tag; both release the budget. (Its
falling-window sibling died the same way, earlier: 0 rounds by D20.)

### Run B: Seat 2, rising window — dies on economics

This seat actually traded (6 trades), so it reaches the last gate:

1. **Risk** — pass. 2. **Validity** — pass. 3. **Activity** — floor
   met. Pass.
4. **Economics** — after costs, return R = **+1.46%** in a rising
   window, so the frozen benchmark is buy-and-hold and the test is
   upside capture: UC = **18.2%**, against the pre-registered
   **≥ 35%** bar. Fail.

Verdict: **`REJECTED-ECON`**. Positive return, still rejected —
in a rising window the alternative was simply holding the index, and
the strategy captured less than a fifth of that upside after costs.
(Its falling-window run lost to cash by 0.90pp: same verdict,
different benchmark leg.)

## Step 4 — Write the one-page verdict

Copy [`../templates/verdict-report.md`](../templates/verdict-report.md).
For Run B, the top of the page reads:

```text
Window: 56 trading days (D56)   Capital (virtual): $10,000
Net return R: +1.46%   Regime: rising   Upside capture: 18.2% (< 35%)
Check order: risk pass · validity pass · activity pass · economics FAIL
Verdict: REJECTED-ECON
Extension granted? No.
```

One paragraph of evidence in numbers. No return promises, no
live-trading implication, no extension request.

## The two traps this case exists to teach

- **Don't pool the seats.** Median rounds were 1.5 vs 6 (4×) — a
  `SEAT-DEPENDENT` diagnostic: the charter under-determines behavior,
  and participation level is seat personality. Pooling them into one
  average would manufacture evidence neither seat produced.
- **Don't extend.** Under the rubric this kit replaced, all four runs
  were "inconclusive" and the strategy lived on. Under this one, all
  four are terminal, and the budget moves to systematic,
  backtest-verifiable candidates. That trade is the whole point.

Next: the other three deaths (risk, backtest gate, futility) in
[`worked-example.md`](worked-example.md), and the full rules in
[`../trading-backtest-discipline/SKILL.md`](../trading-backtest-discipline/SKILL.md).
