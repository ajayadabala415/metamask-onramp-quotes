# MetaMask Buy Quotes: Provider Pricing Analysis

Scrapes MetaMask Buy quotes through the public quote API (no Selenium or Puppeteer), loads them to BigQuery, and analyses provider rankings, pricing and coverage.

## What was scraped
- Assets: ETH (Ethereum Mainnet), USDT (Ethereum), USDT (BNB Chain)
- Markets: US (New Jersey region), UK, DE, in local currencies (USD, GBP, EUR)
- Amounts: bin midpoints of 30–30,000: 45, 90, 185, 375, 750, 1750, 3750, 7500, 20000
- Payment methods: debit/credit card in all markets; rev-pay in US and DE
- Data: 5 snapshots, 2,104 rows: four on Thanksgiving evening (about 6:20 PM to 9:54 PM ET, Nov 26) and one on Friday afternoon (about 2:10 PM ET, Nov 27)
- BigQuery: project `onramp-case`, dataset `onramp`, tables `quotes` and `coverage`

## Notebook
`metamask_quote_scraper.ipynb` covers the scraper, cleaning, the BigQuery load and the EDA charts. Outputs are saved in the notebook, so you can read it without running it.
Re-running the snapshot cell makes live API calls and appends a new snapshot to BigQuery.

## Derived fields
- ref_price = amountOutInFiat / amountOut
- total_cost = amountIn − amountOutInFiat
- explicit_fees = providerFee + extraFee + networkFee
- spread = total_cost − explicit_fees (the implicit fee)

## Notes on the wallet
The API returns quotes only when a wallet address is supplied. The address in the notebook is a throwaway wallet with no funds, used only so the calls return quotes.

## Caveats
- Two short windows (Thanksgiving evening and Black Friday afternoon), so results may not generalise to other days or times.
- US data is New Jersey only. One wallet was used.
- No conversion data, so the pricing strategy relies on assumed elasticity that would be tested with randomized price experiments.
- Some spreads are negative (for example Banxa stablecoins, about −1.2%) and are unexplained, so they need verification.
- Provider rankings use card payments only and calls with 3 or more providers, which excludes some large amounts.
- Charts 2 and 5 pool across assets. Amounts are in local currency, not equivalent sizes.
