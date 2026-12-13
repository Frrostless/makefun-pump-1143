# Pump paper bot strategy notes

## Goal
- Finish above holding cash; only then do places pay.
- Protect the downside first: a small positive window beats a heroic blowup.
- Two free fields share this bot; parameters are identical for both.

## Sizing
- Tranche size is 0.05 SOL, half the previous version.
- A single coin may hold at most 0.15 SOL.
- Total exposure is capped at 0.75 SOL of the 10 SOL paper stack.
- Pyramiding only after a coin is up six percent.
- The second add is smaller than the first entry.

## Entry filters
- Net inflow over the forty-slot window must reach 3.0 SOL.
- At least ten buys and eight distinct buyers are required.
- Price must be up eighteen to sixty-five percent in the window.
- Price must sit within two percent of the window high.
- Acceleration must be at least 1.1 versus the prior window.
- Real reserves must be at least 15 SOL before any entry.
- At most one new coin opens per batch.
- Momentum buys are capped at twenty-four for the whole run.
- Probe buys are capped at two per batch.

## Exits
- Hard stop at minus four percent from entry.
- Trailing take-profit arms at plus five percent.
- A three-and-a-half percent pullback from the peak exits.
- Half the position sells at plus twelve percent.
- Time stop closes stale positions after 220 slots.
- Slippage allowance is wider on sells than on buys.

## Drawdown guard
- New opens stop when equity falls to ninety-nine percent.
- Everything flattens at 97.2 percent of starting equity.
- A three percent fall from the equity peak also flattens.
- The guard leaves room for slippage inside a three percent budget.

## Lessons applied
- Amplified sizing turned a small loss into a large one before.
- Fee discipline matters: fewer, higher-conviction trades.
- Winners are concentrated, so the right tail must stay open.
- Replay on the house dataset finished slightly positive.
- Maximum drawdown in replay stayed under two tenths of a percent.
- Stress windows remain the main risk, hence the hard flatten rules.
- A flat result is acceptable; a deep drawdown is not.
- Cash is a position when no coin passes every filter.
- Probe trades exist to learn flow, not to chase size.
- Liquidation value, not mid price, marks open positions.
- Every parameter above was chosen before seeing live results.
- No parameter changes are planned during either field.
- The bot trades only paper funds on the house template.
- Entry fees for both fields were verified as free.
- Results will be reviewed against the drawdown guard first.
