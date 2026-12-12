# Worked example — four paper strategies, four honest deaths

Anonymized from our own paper-trading program. Paper only, virtual
books only, not financial advice;
figures are historical paper results, not promises about anything.
New here? [`quickstart.md`](quickstart.md) walks Case G through
pre-registration, checkpoint, and verdict step by step.

## Case G — LLM discretionary index timing
Two LLM seats, same charter, broad-index instruments, $10,000 virtual
per run, 56 trading days, rising and falling windows.

| Run | Return | Trades | Verdict under this rubric |
|---|---|---|---|
| Seat 1, falling | −0.62% | 1 | REJECTED-INACTIVE (0 rounds done by D20) |
| Seat 1, rising | +2.50% | 2 | REJECTED-INACTIVE (< 3 rounds by D40) |
| Seat 2, falling | −0.90% | 6 | REJECTED-ECON (lost to cash by 0.90pp) |
| Seat 2, rising | +1.46% | 6 | REJECTED-ECON (upside capture 18.2% < 35%) |

Plus SEAT-DEPENDENT as a diagnostic: median rounds 1.5 vs 6 (4×).
Under the old rubric all four were "inconclusive" — the rubric could
not kill it. Lessons: discretionary LLM daily timing of broad indices
showed no information edge; participation is seat personality (one
lay flat, one traded and got whipsawed), not something a charter
alone fixes.

## Case A — intraday, dollar budget
**REJECTED-RISK.** The realized-dollar drawdown budget was
irreversibly breached at trade 10; a continuous hard line stops it
there instead of six trades later. Round 1 also lacked decision
records — INVALID at the first checkpoint under this rubric.

## Case B — backtest gate
**REJECTED-BACKTEST.** N=78, profit factor 0.37 (< 0.8), expectancy
t ≈ −3 to −4.5 after costs. Never reached paper. The cheapest death
is the one in backtest.

## Case C — tiny edge, slow bleed of attention
**KILLED-FUTILE.** At N ≥ 15, after-cost per-trade edge was −0.21%
with an 80% upper bound of only +0.19%/trade — below any reasonable
pre-registered floor. Run to the end it would have been
ARCHIVED-LOW-VALUE (+$4.56 < F = $10). No 20-day extension exists
under this rubric; that absence is the feature.

## What survived
The risk parts (circuit breakers, cash floors, position sizing from
risk, draft-before-action), the data traps, and the rubric itself.
Killing four strategies cleanly bought the time to screen systematic,
backtest-verifiable ones instead. That trade is the whole point.
