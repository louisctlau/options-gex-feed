# options-gex-feed

Trimmed SPY/QQQ/IWM nearest-3-expiries option-chain snapshots, refreshed every 15 minutes in market hours by a VM job. Feeds the gamma-exposure (GEX) tab of the US Market Sentiment dashboard, whose cloud host cannot fetch Yahoo chains directly (shared-IP rate limit).

`data/gex_trimmed.csv` columns: snapshot_date, fetched_at_utc, ticker, expiry, option_type, strike, volume, open_interest, gamma (model Black-Scholes from IV, r=5%), underlying_price. OI>0 rows only.

For educational and experimental purposes only. Not investment advice.
