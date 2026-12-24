# Double-Discrepancy Stock Watch

A rule-based system for watching AI/semiconductor stocks and only buying
sentiment-driven mispricing, never company blowups.

## Core rules
- Fixed watch list with pre-set buy zones (first entry + add zone per name).
- Trigger only when price enters the zone or drops >=5% in a day; then check
  WHY it fell before suggesting any amount.
- Classify every drop: sentiment/policy mispricing (may stage in) vs.
  fundamental deterioration (do not catch).
- Staged entries: first position capped, single-name total capped, cash
  reserve always kept. No margin, no options, no shorting.
- Scheduled checks (premarket / midday / close) with dedupe: same tier is
  never re-alerted; only a new tier, a further ~3% drop, or a changed
  attribution triggers a new alert.
- A separate news-sentinel agent scans headlines; the decision agent verifies
  prices against the broker and explains in plain language.
- Every order needs explicit human confirmation of symbol, price, amount and
  order type. Default limit orders. Price alerts notify only, never auto-buy.
- Re-evaluate each holding at every +5% tier vs. cost; pause new buys if the
  trial drawdown hits a pre-set line; monthly review vs. a QQQ benchmark.
