# Backtest reporting

A backtest result is only useful when another reader can tell how it was produced. Include the points below when you share results from QuantV2.

## Always report

- The data source, market, date range, and bar interval.
- Starting capital, position sizing, fees, slippage, and any leverage.
- The strategy settings and the commit or release used.
- How missing bars, corporate actions, and delisted symbols were handled.

## Read the result with care

Report drawdown and trade count alongside return. A high return from very few trades, or from a short favourable period, is weak evidence. Where possible, show an out of sample period that was not used to choose the settings.

## Reproducibility

Keep the input data version and the exact settings with the report. If a result cannot be reproduced from those details, say so plainly.
