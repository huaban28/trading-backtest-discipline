# Checkpoint checklist — after-cost benchmark edition

Run in order. First terminal hit stops; record the verdict and date.
Paper only. No extensions, no benchmark switching.

## 0. Books reconcile?
- [ ] Round-trip PnL sum == portfolio PnL (epsilon < 1e-6)
- [ ] NAV marked at closable prices, net of costs
- [ ] Data warnings (missing days, timestamp mapping asserted) listed

## 1. Risk
- [ ] NAV drawdown from peak < ____% and < $____
- [ ] Realized-dollar drawdown < budget (checked after every close)
- [ ] No cash/position/single-trade cap breach
- [ ] Fills at tradable prices; gaps at first tradable price; no-quote = no fill
→ Any breach: **REJECTED-RISK**

## 2. Validity
- [ ] Decision records complete, point-in-time (no lookahead)
- [ ] Data vintage / adjustment seams noted
→ Unrepairable: **INVALID** (archive; not a strategy loss)

## 3. Activity
- [ ] Completed independent rounds ≥ floor for this checkpoint
- [ ] Deployment rate / exposure / time-in-market ≥ floor
- [ ] Opportunities judged by pre-registered scanner, not self-report
→ Below floor: **REJECTED-INACTIVE** (tag: no-opportunity / didn't-act)

## 4. Economics — costs first
- [ ] Slippage + commissions/fees/borrow deducted
- [ ] Idle cash interest credited, same rule as cash control
- [ ] Dividends / option cash flows included
- [ ] Stress case (costs ×2) computed

### Benchmark (frozen)
- [ ] Primary benchmark return B, cash return C, strategy return R
- [ ] Regime label (rising ≥+3% / falling ≤−3% / sideways) if applicable
- [ ] Exposure-matched B_ē = ē·B + (1−ē)·C reported
- [ ] Falling: R−C ≥ −0.5pp? Rising: UC = (R−C)/(B−C) ≥ 35%?

### Gates
- [ ] Early screen: ≥40 rounds and net PnL ≤ matched cash → **REJECTED-ECON**
- [ ] FUTILE: 80% upper bound of per-trade net edge < floor → **KILLED-FUTILE**
- [ ] End of window: E = excess vs primary benchmark
  - E < 0 → **REJECTED-ECON**
  - 0 ≤ E < F → **ARCHIVED-LOW-VALUE**
  - E ≥ F, stress excess ≤ 0 → **REJECTED-ECON**
  - E ≥ F, stress excess > 0 → ADVANCE (confirmation) / evidence gaps → **ARCHIVED-UNPROVEN**

## 5. LLM seats (if applicable)
- [ ] Behavior recorded: rounds, exposure, TIM, turnover, holding, flip rate, missing days
- [ ] Within-seat stability (CV ≤ 0.5, exposure IQR ≤ 20pp, flip ≤ 25%)
- [ ] Cross-seat equivalence (rounds ratio ≤ 2×, exposure gap ≤ 15pp)
→ Fail equivalence: **SEAT-DEPENDENT** (do not pool, do not adopt)

## Verdict
- Verdict: ____________  Date: ________
- Next checkpoint (only if RUNNING/ADVANCE): ________
- Extension granted? Must be **no**.
