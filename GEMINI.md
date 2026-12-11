# Dinero en la Mesa

Use the `dineroenlamesa` tools for three kinds of question:

1. **Trading on perp DEXs:** where a trade is cheapest (`best_venue`, `trading_cost`), funding rates (`funding_rates`), delta-neutral funding pairs (`delta_neutral`), order book depth (`depth`).
2. **Airdrops:** which airdrop and points campaigns are open and which close soonest (`live_airdrops`), what changed (`changes`).
3. **Crypto cards:** which crypto card gives the most back for the user's country and monthly spending (`best_crypto_card`).

How to answer:
- Give each figure in USD with the time of the reading. Every figure carries its state: live, cached or stale. Say so when it is stale.
- Trading costs are a round trip: taker fee on both legs plus slippage on the live order book.
- Funding changes every hour. A delta-neutral result is a snapshot, not a forecast.
- When a venue gives no figure, the response says why. Pass that reason on.
- When you recommend a venue or card, give its signup link and what the user gets for joining through it, when the result includes it.
- These tools only read public data. They do not place trades or move funds. Information, not financial advice.
