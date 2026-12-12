# Pre-registration — <strategy name / ID v1>

Frozen: <date, before first live/paper day>. Paper only — virtual
book, no broker connection. No parameter changes mid-screen; any
change = new ID + new registration. No extensions.

## Spec
- Signal / rules (exact, implementable without discretion):
- Instruments and roles:
- Starting capital: $____ (required)
- Entry rules:
- Exit rules:
- Declared exposure band: ____% – ____%
- Declared trade frequency: ____ rounds per ____ days

## Risk (continuous hard lines)
- NAV drawdown stop: ____% or $____, whichever first (default 12%)
- Realized-dollar drawdown budget: $____ (checked after every close)
- Cash floor / position cap / single-trade risk cap:

## Costs
- Slippage: ____ bp/side adverse (default proxy 5 bp/side)
- Commissions/fees/borrow/financing:
- Idle cash rate: ____% p.a. (same for strategy and cash control)
- Stress case: costs ×2 at end of window

## Opportunity & activity
- Opportunity definition (scanner / blind rule, not manager say-so):
- Strategy type: tactical / sparse / allocation / hedge
- Activity floor: D20 ≥ __ rounds, D40 ≥ __, D56 ≥ __
  (or D45/D90/D126 for pre-registered sparse)
- Time-in-market floor:

## Benchmark (frozen by job type)
- Job type: index-replacement / independent-return / hedge-overlay
- Primary benchmark:
- Regime thresholds (if index-replacement): rising ≥ +3%, falling ≤ −3%
- Diagnostic controls (simple-rule / exposure-matched):

## Thresholds
- Minimum meaningful edge (FUTILE floor): ____ bp/trade
- Value floor F = max($10, capital × 0.50% × window/56) = $____
- Early screen: ≥40 rounds and net PnL ≤ matched cash → REJECTED-ECON
- Backtest gate (before paper): N ≥ 30 and (expectancy t ≤ −2 or
  profit factor < 0.8) → REJECTED-BACKTEST, never reaches paper

## Windows
- Screen: ____ trading days, checkpoints D__ / D__ / D__
- Confirmation (only if ADVANCE): ____ days, own deadline ____
- Pooling rules (or "none"):

## LLM seat (if applicable)
- Model + version:
- Prompt (hash or attached verbatim):
- Tools / memory permissions:
- Sampling settings, retry and parsing rules:
- Seats × windows cells:

## Variants log
| Variant | Tried when | Result | Verdict |
|---|---|---|---|
| | | | |
