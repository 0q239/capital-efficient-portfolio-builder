# capital-efficient-portfolio-builder

An Excel model for a capital-efficient, factor-tilted portfolio that holds world equities ex China at market weight by region, in steps as fine as possible for a small account (from about US$42,000). It runs at Interactive Brokers with CME micro and nano futures and UCITS ETFs, turning NAV, holdings and prices into target positions, collateral needs, trades and a single status.

**The problem:** capital-efficient funds are severely limited, so cheap retail leverage is relatively inaccessible. **The solution:** the model builds it with futures, enabling a constrained MPT approach that levers a diversified mix instead of funding diversifiers out of equities.

## Research notes

The aim is more return than the market, from extra risk or mispricing that may persist, at roughly the market's beta. Neither source is free or certain. The full review, with its sources, is in the Notes tab.

- **Passive core:** active managers as a group earn the market return before fees (Fama & French, 2010).
- **Factors:** momentum and small value have long records, but less is expected to survive publication and costs: about 0.15–0.85% and 0.25–0.9% a year per sleeve.
- **Capital efficiency:** futures free up capital, so diversifiers sit on top of equities instead of replacing them. The price is financing cost and complexity.
  - **Trend:** positive risk-adjusted returns in backtests in every decade from 1880 to 2016 (Hurst, Ooi & Pedersen, 2017). The live record is weaker: the SG CTA Index earned about 2% a year over cash after fees (1999–2025). Its timing skill is disputed (Huang et al., 2020), so it is held for diversification.
  - **Gold:** its premium is weak and hard to test. It is held small, as insurance.
- **Leverage:** half Kelly comes to about 0.85x on current forecasts, so 100% equity is about right.
- **Expected edge:** about 0.65% a year, against 3.9–4.9% tracking error. It can easily trail for five years.

## Example allocation

| Exposure | Held through | Weight |
|---|---|---|
| S&P 500 | MES and NES futures | 34% |
| Developed ex-US | EXUS | 7% |
| Emerging markets ex China | EXCH | 9% |
| Developed momentum | IWMO | 25% |
| Developed small-cap value | AVGS | 25% |
| Trend | DBMF | 24% |
| Gold | 1OZ futures | 6% |
| **Total exposure** | | **130%** |

Default weights on 31 August 2026 market data. Capital not invested in funds covers futures margin, held as cash and ERNA.

## How it works

- **Region matching:** the market sleeve is solved so the whole equity book, looking through IWMO and AVGS, matches market caps for US, developed ex-US and EM ex-China.
- **Futures sizing:** whole MES contracts, with NES (one tenth of MES) filling the remainder. Gold uses 1-ounce contracts.
- **Cash target:** initial margin + 5% of futures notional.
- **Collateral test:** cash + ERNA must cover stressed margin plus a multi-day fall in the S&P and gold positions.
- **Rebalancing:** a sleeve is out of band at 5% of NAV or 25% of its target, whichever is smaller. Every rebalance goes back to target.
- **Leverage dial:** scales the equity sleeves, up to a ceiling set by available capital.
- **Price alert:** the model gives the MES level at which cash would reach margin, to set in IBKR.
- **Checks:** inputs, rounding, capacity, collateral and price freshness are tested before any trade.

## Tabs

| Tab | Purpose |
|---|---|
| Builder | Inputs, sizing, order list, collateral and checks |
| Weights | Regional weighting engine, from factsheet data |
| Prices, Live block | `STOCKHISTORY` prices with manual fallback |
| Testfolio | Current target mapped to testfol.io, for backtests and factor regressions |
| AI Settings, Log | Rules for an AI agent to run a check, and a record of each run |
| README | Operating steps |
| Notes | Evidence, design choices, limitations and Hong Kong personal finance |

## Use

Requires Excel 365 and an IBKR margin account with futures permission. Read the README tab, then fill the shaded cells on Builder. An AI agent can prepare order instructions, but you submit every order.

Futures are leveraged, and IBKR can liquidate positions without a margin call if collateral runs short.

No longer updated (Nov 2026). Personal tool, not financial advice. MIT licence.
