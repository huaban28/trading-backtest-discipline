---
name: trading-backtest-discipline
description: Evaluate trading strategies (backtest + paper trading) under a frozen rubric — pre-registration, after-cost benchmarks, activity floors, early-kill checks, terminal verdicts, no extensions. Paper only, no return promises. Use when designing, backtesting, paper-trading, or judging any trading strategy, especially LLM-driven ones.
---

# Trading Backtest Discipline / 交易回测纪律

A free skill from Petalworks, distilled from running real paper
strategies to death — including our own. The lesson that cost the
most: **an evaluation rubric without an activity floor and an
early-kill line becomes a shelter for zombie strategies.** Everything
below exists to make "inconclusive, keep going" impossible.

## Hard rules (never break)

1. **Paper only.** Backtests and virtual books. Never place orders,
   connect a broker, or present a verdict as approval for live
   trading. ADOPTED-PAPER is the ceiling.
2. **No return promises, no advice.** Never predict profit, never
   recommend a trade. Report evidence and verdicts only.
3. **Pre-register before day 1, then freeze.** Changing a key rule =
   new strategy ID, new window; the old window is development
   evidence only.
4. **No extensions.** A version gets at most two evaluation pairs
   (screen + one pre-registered confirmation). Miss the bar by the
   deadline → archived under §1. There is no extension mechanism.
5. **After costs, against a frozen benchmark.** Gross returns and
   benchmark-shopping after seeing results are both disqualifying.
6. **Register every variant tried**, not just the winner. A graveyard
   you hide is data you are lying about.

## 1. Verdicts (terminal in bold; check in this order)

Risk → data validity → activity → economics. First hit stops.

| Verdict | Meaning |
|---|---|
| **REJECTED-RISK** | Hard risk line or hard rule breached; stop immediately |
| **INVALID** (archived) | Key records missing / lookahead, not repairable by replay within 5 business days. Bad data is not a strategy loss — and fixing data must not become a way to edit the strategy |
| **REJECTED-INACTIVE** | Below minimum deployment at a checkpoint ("no opportunity" vs "had opportunity, didn't act" — both release the budget) |
| **KILLED-FUTILE** | Edge provably too small to matter (§5), killed early |
| **REJECTED-ECON** | Early screen triggered, or deadline reached without beating the applicable benchmark |
| **REJECTED-BACKTEST** | Failed the backtest gate (§5) before paper; never reaches a paper window |
| **ARCHIVED-LOW-VALUE** | Harmless but useless: no breach, didn't lose to benchmark, excess below value floor F. Closed at deadline, no extension |
| **ARCHIVED-UNPROVEN** | Point estimate passes but independent evidence / regime coverage / reproducibility is missing. Not a loss, not a continuation |
| **SEAT-DEPENDENT** | LLM seats behave significantly differently — spec is under-determined; do not adopt, do not pool samples |
| ADVANCE | Passed screening; may enter the *one* confirmation stage registered before the run, with its own deadline |
| **ADOPTED-PAPER** | Confirmation passed; adopted as a standing paper strategy (not live approval) |
| RUNNING | Non-terminal; must carry the next checkpoint date |

## 2. Pre-registration (freeze and timestamp before the run)

Use the kit's `templates/preregistration.md` (in this repository,
`../templates/preregistration.md` relative to this file; if the skill
was installed on its own, recreate the template from the field list
below). Minimum: strategy version and
signal; instruments and their roles; **starting capital (required —
without it no verdict means anything)**; entry/exit rules; drawdown
budget in both % and $, whichever hits first; cost model; opportunity
definition; benchmark; every threshold; screen and confirmation
windows; pooling rules; declared exposure band and trade-frequency
range. For LLM strategies also freeze: model version, prompt,
tool/memory permissions, sampling settings, retry and parsing rules.

- Default screen: 56 trading days, checkpoints **D20 / D40 / D56**.
  Pre-registered sparse/slow strategies may use 126 days
  (D45 / D90 / D126). No switching tiers mid-run.
- Pooling samples only if written down in advance: same version,
  same capital/cost basis, non-overlapping windows, pre-registered
  aggregation. Different managers or seeds never pool into
  "independent market samples." Post-hoc pooling is never passing
  evidence.

## 3. Hard risk lines (continuous, not just at checkpoints)

- NAV marked at closable prices, net of costs; drawdown =
  1 − NAV / prior peak. Default stop at 12%, or the tighter
  pre-registered budget.
- **Realized-dollar drawdown budget is also a continuous hard line:**
  recompute after every close. (Lesson: a $100 budget was
  irreversibly breached at trade 10; the old rubric only checked at
  the end and let it bleed six more trades.)
- Cash/position/single-trade caps: one real breach stops the run.
  Blocked instructions are logged separately — never dressed up as
  executed breaches.
- A stop price is not a fill price: gaps fill at the first tradable
  price; no quote → no verified fill (e.g. 0DTE with no contemporaneous
  tradable quote → that run is INVALID).

## 4. Activity floors (anti-lay-flat; by type, never "no floor")

- **Short-cycle tactical** (default): ≥ **1 / 3 / 4 completed
  independent rounds** by D20 / D40 / D56. A round = flat → flat,
  counted by distinct entry day; legs/adds/splits don't pad the
  count. Each round's initial risk ≥ 0.10% of NAV (or the frozen
  stress-loss basis). Time-in-market ≥ 15% over the pair, ≥ 30% in a
  rising window.
- **Sparse event**: ≥ 0 / 1 / 2 valid rounds by D45 / D90 / D126;
  once cumulative qualified opportunities ≥ 5, deployment rate must
  be ≥ 20%. Opportunities are judged by the pre-registered scanner
  or blind rules, not by the manager's say-so.
- **Long allocation / hedge**: no volume-chasing; actual exposure
  ≥ 50% of target counts as deployed, on ≥ 80% of trading days
  (allocation) or trigger days (hedge) before the checkpoint. Hedge
  with zero trigger days → ARCHIVED-UNPROVEN.
- Intraday strategies measure exposure intraday (e.g. premium
  risk / capital); flat at close is not lay-flat.
- Activity is an elimination line, not a quota: forced trades don't
  score.

## 5. Economics (costs first, then judgment)

**Cost basis:** fills at contemporaneous tradable price ±
pre-registered adverse slippage, plus commissions/fees/borrow/
financing. Liquid names without quotes may use 5 bp/side in
screening. Idle cash earns the day's short rate, same rule for
strategy and cash control. Dividends and option cash flows are never
omitted. Stress case: spread and slippage ×2.

**Benchmark frozen by job type** (no switching after results):
- *Index-replacement* (timing a broad index instead of holding it):
  regime by benchmark total return — rising ≥ +3%, falling ≤ −3%,
  else sideways. Rising: vs buy-and-hold. Falling/sideways: vs cash.
  Falling R−C < −0.5pp = FAIL; rising upside capture
  UC = (R−C)/(B−C) < 35% = FAIL. Also report the exposure-matched
  benchmark B_ē = ē·B + (1−ē)·C to separate timing from simply
  holding less.
- *Independent-return*: cash is the minimum control; if you claim
  selection skill, add a simple-rule control on the same instruments
  and opportunities — beat both.
- *Hedge/overlay*: same base position with vs without; trigger-day
  loss must fall ≥ 20%, non-trigger drag ≤ 0.50pp × window/56.

**Three gates:**
1. **Early screen** (elimination only): ≥ 40 completed rounds and
   cumulative net PnL ≤ matched cash → REJECTED-ECON.
2. **FUTILE check:** from the later of D20 / N ≥ 15 rounds, at each
   checkpoint compute the 80% upper confidence bound of per-trade
   net edge; below the pre-registered minimum meaningful edge
   (bp/trade, size-independent) → KILLED-FUTILE.
3. **End of window:** net excess E vs primary benchmark. E < 0 →
   REJECTED-ECON; 0 ≤ E < F → ARCHIVED-LOW-VALUE; E ≥ F but
   stress-cost excess ≤ 0 → REJECTED-ECON.
   **F = max($10, capital × 0.50% × window/56).**

**Backtest gate:** scored on the same cost basis; N ≥ 30 and
(expectancy t ≤ −2 or profit factor < 0.8) → REJECTED-BACKTEST, never
reaches paper. A backtest engine with known lookahead defects gives
a lower bound at best — lookahead flatters results.

## 6. LLM seats and reproducibility

Discretionary LLM timing is where self-deception lives. Treat the
seat (model + prompt + tools) as part of the strategy spec.

- **Screen cheap first:** 1 trajectory per cell; ≥ 3 of 4 cells
  (2 seats × 2 windows) FAIL → whole strategy REJECTED, no more
  runs. Exactly 2 FAIL → top up to n=3 per cell, take the median.
- **Record behavior every trajectory:** rounds, average exposure,
  time-in-market, turnover, median holding period, flip rate
  (≤2-day closes), missing-decision-day share.
- **Within-seat stability** (n ≥ 3): round-count CV ≤ 0.5, exposure
  IQR ≤ 20pp, median flip rate ≤ 25% — else no confirmation.
- **Cross-seat equivalence:** median rounds ratio ≤ 2×, median
  exposure gap ≤ 15pp — else SEAT-DEPENDENT.
- **Confirmation:** ~10 pilot trajectories per seat/window to size
  variance, then ≥ 20 formal trajectories (count locked before
  seeing formal results); ≥ 80% must pass activity and
  economics/stress together; report P10/P50/P90. Market evidence is
  blocked by date — seed count never impersonates market sample size.
- Participation level is seat personality (one seat lay flat, another
  traded and got whipsawed). A charter alone does not fix that;
  measure it or it will fool you.

## 7. Data traps that invalidate quietly

- **Timestamp conventions:** vendor daily bars may stamp `t` the
  evening *before* the trading day, or at close. Never derive the
  trading date by truncating a timestamp to a local calendar date —
  date rows by the requested date and assert the mapping in code;
  fail loudly on mismatch.
- **Adjusted series seams:** bars pulled later may embed later
  corporate-action adjustments. Note the pull date; don't mix vintages
  silently.
- **History caps:** free data tiers may cap history (e.g. ~2 years
  for every bar type). A long-horizon question on capped data is
  untestable — say so instead of answering it anyway.
- **Missing days are warnings, not verdicts** — surface them; don't
  let a data hole quietly become a strategy result.
- Ledger identity must reconcile daily (round-trip PnL sum ==
  portfolio PnL within epsilon). If it doesn't, stop and fix the
  books before judging anything.

## 8. Closing checklist

Run `templates/checklist-after-cost-benchmark.md` at each checkpoint
and close with `templates/verdict-report.md` (same repository paths
as §2).

- [ ] Pre-registration frozen and timestamped before day 1?
- [ ] Costs in, cash interest symmetric, stress case computed?
- [ ] Benchmark frozen by job type, exposure-matched figure reported?
- [ ] Activity floor met — or verdict is REJECTED-INACTIVE?
- [ ] Early screen / FUTILE / end-of-window E vs F applied in order?
- [ ] LLM seats: behavior recorded, stability + equivalence checked?
- [ ] Verdict is terminal or carries a next checkpoint date?
- [ ] No extension granted, no variant hidden, no live-trading claim?
