# Mattia Mariani

MSc Applied Economics and Finance, Copenhagen Business School 

Empirical macroeconomics and systematic macro strategies,
with a focus on monetary policy, interest rates and FX.

### 📊 [Macro Strategy Monitor](https://gabsmm18.github.io/Macro-Strategy-Monitor/) – live dashboard

A live dashboard that runs all my strategies together and updates itself every week from FRED, the ECB Data Portal and Statistics Denmark. It shows current signals, a central-bank map of Taylor-rule mispricing, performance and risk statistics, an interactive Taylor-rule calculator, upcoming catalysts and a weekly note. Combined in an equal-risk portfolio with ex-ante volatility targeting.


## Systematic Macro Strategies

- [G10 Macro Momentum](https://github.com/gabsmm18/g10-macro-momentum) – Systematic global macro strategy trading G10 bonds, equities and currencies on 12-month trends in growth, inflation, competitiveness,         monetary policy and risk sentiment (Sharpe 0.66, t-stat 3.7, 1990–2026, net of costs).
  Uncorrelated with equities and FX carry, it gained on average +4.6% per quarter in the 10 worst quarters for US equities; based on Brooks (2017, AQR).
- [Fed-ECB-policy-divergence-strategy](https://github.com/gabsmm18/fed-ecb-policy-divergence-strategy): A rates and FX strategy that trades Fed–ECB policy divergence: Taylor-rule gaps, floored at the lower bound,   signal when markets misprice each central bank and drive 2-year duration, US–EUR spread and EUR/USD positions. On euro 2-year bonds it lifts Sharpe from 0.01 to 0.59 (+5.8% in 2022, when buy-and-hold lost 5.8%).
- [Danish-mbs-rate-neutral-carry](https://github.com/gabsmm18/Danish-mbs-rate-neutral-carry):
  Rate-neutral relative value on Danish mortgage bonds, 1987–2026. Beta-hedging removes the hidden rate exposure of the yield spread (Sharpe 0.34 to 0.86, 1.21 with value timing) and reveals the negative            convexity of callable mortgages.
- [Predicting the Nationalbank](https://github.com/gabsmm18/Predicting-the-Nationalbank)
  A trading signal for Danish rates: an exchange-market pressure index anticipates the direction of Danmarks Nationalbank's unilateral rate moves (38 of 43 since 2001) and significantly predicts cuts and hikes      (logit t = 4.7 and −3.1)
- [Taylor-rule-duration-strategy](https://github.com/gabsmm18/Taylor-rule-duration-strategy): A US Treasury duration strategy driven by Taylor-rule deviations. On 10-year Treasuries it beats buy-and-hold (Sharpe     0.41 vs 0.28) with a third less drawdown; in 2022 it returned +6.1% while long duration lost 6.1%.
- [G10 FX Carry, Value & Momentum](https://github.com/gabsmm18/g10-fx-carry-value-momentum) – Cross-sectional G10 currency strategy ranking 9 currencies on carry, real-exchange-rate value and 12-month momentum    (Sharpe 0.33 vs 0.22 for my earlier carry + momentum-filter strategy, 2000–2026).
  Includes crash-episode analysis (2008, 2013, COVID) and a factor regression showing the composite is diversified FX smart beta rather than alpha, with a crash-protection overlay as the next step.
- [Macro-Regimes-Asset-Allocation](https://github.com/gabsmm18/Macro-Regimes-Asset-Allocation): A regime-switching allocation strategy: classifies the economy into growth and inflation regimes and rotates across    assets, backtested with walk-forward machine learning on US data, 2007–2026.

## Macroeconomic Analysis

- [Taylor-rule-tracker](https://github.com/gabsmm18/Taylor-rule-tracker): Estimates monetary policy reaction functions for the Federal Reserve and the ECB from 1987 to 2026, using data from FRED and the ECB Data    Portal. The project measures how each central bank responds to inflation and economic slack, assesses whether the current policy stance is tight or loose relative to the rule, compares the rule-implied path       with market pricing, and runs forward-looking policy scenarios.
- [Okun-law-analysis](https://github.com/gabsmm18/Okun-law-analysis): Estimates Okun's law, the link between output growth and unemployment, for the US, the euro area, Germany, France, Italy, Spain and Denmark.     The project compares how strongly labour markets respond to the business cycle across countries, tests whether the relationship has remained stable over time, and applies the estimates to diagnose current         labour-market conditions.
- [Yield-Curve-Recession-Model](https://github.com/gabsmm18/Yield-Curve-Recession-Model): Estimates the probability of a US recession twelve months ahead from the slope of the Treasury yield curve. The project      tests whether the signal would have worked in real time, using only information available at each date, and examines every yield-curve inversion in the sample to assess the reliability of one of the most widely   followed recession indicators.


## Tools and Data Science

- [Market-bot](https://github.com/gabsmm18/Market-bot):
  Automated alert bot on ~700 equities, running on GitHub Actions.
- [pLTV-PROTOTYPE](https://github.com/gabsmm18/pLTV-PROTOTYPE):
  Predicting customer lifetime value from first-order data.


