# Contributing

Thanks for looking. This is a small, opinionated kit — contributions
that keep it small and opinionated are the most likely to land.

## Ground rules (not up for negotiation in a PR)

- **Paper only.** No broker connections, no order placement, no
  live-trading approval paths — in code, templates, or wording.
- **No return promises, no financial advice.** Examples must be
  anonymized, clearly historical/paper, and framed as illustrations
  of the rubric. Never present a strategy as profitable or
  recommended.
- **No extensions.** A change that lets a strategy continue past its
  pre-registered deadline, re-judge a finished run, or switch
  benchmarks after seeing results is a change to the point of the
  kit, not an improvement to it. Propose it as a discussion first.
- **No personal data or secrets.** No names, emails, account IDs,
  API keys, or identifiable strategy/vendor details in examples,
  issues, or PRs.

## What is welcome

- Clarity fixes, translation improvements (English / 中文), and
  broken-link repairs.
- New anonymized worked examples that exercise a verdict the current
  cases don't (e.g. `ARCHIVED-UNPROVEN`, `ADOPTED-PAPER`).
- Data-trap notes (§7 of the skill) from real backtest/paper runs,
  with the failure mode stated generally enough to transfer.
- Threshold challenges **with evidence**: which threshold, what it
  misjudged, and the numbers. Thresholds are policy judgments, so
  argue the policy — don't just move a number.

## How

Open an issue describing the problem before a large PR. For small
fixes, a PR against `main` with a one-line rationale is enough.
Keep the templates copy-pasteable plain Markdown, and keep the
English and Chinese README sections in sync when you touch either.
