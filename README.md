# Trading Skills for Claude Code

A repaired copy of [everything-claude-trading](https://github.com/brainbytes-dev/everything-claude-trading) by Brain Bytes (MIT), changed so that it installs in Claude Code. The trading content is theirs; [CHANGELOG.md](CHANGELOG.md) lists what was repaired.

## Install

In a terminal:

```bash
claude plugin marketplace add NezGoo1/trading-skills
claude plugin install trading-skills@trading-skills
```

Then start a new Claude Code session. If this repository is private, git on that computer must be signed in to a GitHub account that can read it.

Skills load by themselves when a request matches. Run a command by its full name, for example `/trading-skills:backtest momentum strategy on SPY, daily bars`.

The pack is reference material. It includes no market data, broker connection or ready-made strategy, and nothing in it is financial advice.

## Commands

| Command | What it does |
|---|---|
| `/trading-skills:alpha-decay` | Analyze signal half-life, alpha decay curves, and strategy capacity |
| `/trading-skills:backtest` | Backtest a trading strategy with rigorous validation and overfitting checks |
| `/trading-skills:correlation-check` | Analyze portfolio correlations, detect regime breaks, and identify hidden exposures |
| `/trading-skills:crypto-analysis` | Analyze crypto assets, DeFi protocols, on-chain metrics, and yield opportunities |
| `/trading-skills:data-pipeline` | Design and validate financial data ingestion, cleaning, and transformation pipelines |
| `/trading-skills:execution-plan` | Plan trade execution with optimal scheduling, venue selection, and TCA targets |
| `/trading-skills:factor-analysis` | Decompose portfolio returns by factor exposures and identify unintended bets |
| `/trading-skills:hedging-plan` | Design hedging strategies for portfolio risk or single-name exposure |
| `/trading-skills:macro-outlook` | Assess macroeconomic outlook and cross-asset market impact |
| `/trading-skills:market-regime` | Detect and classify the current market regime for strategy selection |
| `/trading-skills:options-analysis` | Analyze options strategies including pricing, Greeks, vol surfaces, and trade structuring |
| `/trading-skills:pairs-scan` | Scan for pairs trading opportunities using cointegration and mean-reversion analysis |
| `/trading-skills:portfolio-optimize` | Optimize portfolio allocation using mean-variance, risk parity, or factor-based methods |
| `/trading-skills:position-size` | Calculate optimal position sizes using Kelly criterion, volatility targeting, or risk budgeting |
| `/trading-skills:risk-report` | Generate a comprehensive portfolio risk report with VaR, stress tests, and exposure analysis |
| `/trading-skills:signal-research` | Research and validate alpha signals with statistical rigor |
| `/trading-skills:strategy` | Design a systematic trading strategy from concept to implementation |
| `/trading-skills:stress-test` | Run historical and hypothetical stress test scenarios on a portfolio |
| `/trading-skills:trade-review` | Review trading performance with execution quality analysis and lessons learned |
| `/trading-skills:vol-analysis` | Analyze volatility surfaces, term structure, and skew for trading opportunities |

## Agents

| Agent | What it does |
|---|---|
| `algo-strategist` | Algorithmic trading strategist for systematic strategy design, rule-based systems, and execution algorithm development. Use for strategy design or systematic trading approaches. |
| `backtesting-engineer` | Backtesting and simulation specialist for strategy validation, walk-forward optimization, Monte Carlo simulation, and overfitting prevention. Use when validating any trading strategy. |
| `commodities-analyst` | Commodities analyst for futures curve analysis, seasonality patterns, supply/demand fundamentals, and commodity trading strategies. Use for commodity market analysis. |
| `crypto-defi-analyst` | Crypto and DeFi analyst for on-chain analytics, protocol analysis, tokenomics evaluation, and yield strategy assessment. Use for cryptocurrency or DeFi analysis. |
| `derivatives-analyst` | Derivatives specialist for options pricing, volatility surface construction, exotic option analysis, and structured product evaluation. Use for any derivatives-related analysis. |
| `execution-specialist` | Trade execution specialist for order management, execution algorithm selection, transaction cost analysis, and smart order routing. Use for execution planning or TCA. |
| `financial-data-scientist` | Financial data science specialist for feature engineering, ML model development, alternative data analysis, and quantitative research infrastructure. Use for ML-based trading research or data pipeline design. |
| `fixed-income-analyst` | Fixed income specialist for bond analysis, yield curve modeling, duration/convexity management, and credit spread analysis. Use for bond portfolio or fixed income strategy work. |
| `fx-strategist` | FX strategy specialist for currency analysis, carry trade design, macro-driven FX strategies, and hedging. Use for foreign exchange strategy or currency risk management. |
| `market-microstructure` | Market microstructure specialist for order flow analysis, liquidity assessment, market making, and price discovery research. Use for execution optimization or market structure analysis. |
| `options-strategist` | Options strategy specialist for spread design, volatility trading, hedging strategies, and options portfolio management. Use for options trade structuring or vol trading. |
| `portfolio-manager` | Portfolio construction specialist for asset allocation, optimization, rebalancing, and performance attribution. Use for portfolio design or optimization tasks. |
| `quant-researcher` | Quantitative researcher for alpha signal discovery, factor model construction, and systematic strategy research. Use PROACTIVELY for signal research, factor analysis, or alpha generation. |
| `regulatory-compliance` | Trading compliance specialist for MiFID II, Dodd-Frank, position limits, best execution, and regulatory reporting. Use for compliance questions or regulatory risk assessment. |
| `risk-manager` | Market risk manager for VaR calculation, stress testing, exposure analysis, and risk limit monitoring. Use PROACTIVELY when any trading strategy or position is being evaluated. |
| `stat-arb-specialist` | Statistical arbitrage specialist for pairs trading, mean reversion strategies, cointegration analysis, and market-neutral portfolio construction. Use for stat-arb strategy development. |
| `technical-analyst` | Technical analysis specialist for chart patterns, indicators, price action analysis, and support/resistance identification. Use for technical market analysis. |
| `volatility-trader` | Volatility trading specialist for vol surface analysis, variance swaps, dispersion trading, and VIX strategies. Use for volatility-focused analysis or trading. |

## Skills

### Backtesting

- `live-trading-monitoring`: Live trading monitoring — drift detection, performance tracking, kill switches.
- `monte-carlo-simulation`: Monte Carlo Simulation for Strategy Evaluation. Use when estimating confidence intervals for strategy performance metrics (Sharpe, drawdown, CAGR); assessing ruin probability and worst-case drawdown distributions.
- `overfitting-prevention`: Overfitting Prevention. Use when evaluating whether a backtest result reflects genuine alpha or data mining artifacts; applying statistical tests to adjust for multiple hypothesis testing.
- `research-notebooks`: Research Notebook Best Practices. Use when setting up Jupyter/research notebook workflows for quantitative research; ensuring reproducibility in strategy research and backtesting.
- `strategy-evaluation`: Strategy Evaluation Framework. Use when conducting comprehensive evaluation of a trading strategy before deployment; adjusting Sharpe ratios for autocorrelation, non-normality, and multiple testing.
- `walk-forward-optimization`: Walk-Forward Optimization. Use when validating trading strategy parameters using robust out-of-sample testing; designing in-sample/out-of-sample split methodologies for backtests.

### Crypto

- `cross-chain-arbitrage`: Cross-Chain and CEX-DEX Arbitrage. Use when identifying and evaluating arbitrage opportunities between centralized and decentralized exchanges; analyzing cross-chain price discrepancies and bridge-based arbitrage.
- `crypto-derivatives`: Crypto Derivatives. Use when analyzing perpetual swap mechanics, funding rates, and basis trading opportunities; evaluating crypto futures across venues (CME, Deribit, Binance).
- `defi-protocols`: DeFi Protocol Analysis. Use when analyzing DeFi protocol mechanics for trading or yield opportunities; evaluating AMM designs (Uniswap v3, Curve), lending protocols (Aave, Compound), or staking systems.
- `mev-strategies`: MEV Strategies. Use when analyzing Maximal Extractable Value (MEV) opportunities or risks in DeFi transactions; understanding frontrunning, sandwich attacks, and DEX arbitrage mechanics.
- `on-chain-analytics`: On-Chain Analytics. Use when analyzing blockchain data for trading signals (whale movements, exchange flows, network health); evaluating crypto asset fundamentals using on-chain metrics.
- `stablecoin-analysis`: Stablecoin Analysis. Use when evaluating stablecoin peg mechanisms, reserve compositions, and risk profiles; assessing depeg risk factors and historical depeg events.
- `tokenomics`: Tokenomics Analysis. Use when evaluating a token's supply dynamics, emission schedule, and value accrual mechanisms; assessing vesting unlock schedules and their potential market impact.
- `yield-farming`: Yield Farming Analysis. Use when evaluating DeFi yield opportunities across protocols and chains; calculating true APY/APR including impermanent loss and compounding effects.

### Data

- `alternative-data`: Alternative data for trading — satellite, credit card, web traffic, app usage.
- `data-quality`: Financial data quality — survivorship bias, look-ahead bias, point-in-time.
- `data-vendors`: Financial data vendors — Bloomberg, Refinitiv, Polygon, Alpha Vantage.
- `feature-engineering`: Feature engineering for financial ML — lag features, rolling stats, ranks.
- `sentiment-analysis`: Sentiment analysis for trading — news NLP, social media, earnings calls.
- `web-scraping-finance`: Web scraping for financial data — SEC filings, earnings, macro releases.

### Derivatives

- `binomial-trees`: Binomial Option Pricing: CRR model, multi-step trees, American options, early exercise boundary, calibration, and convergence to BSM. Use when pricing American options where closed-form solutions do not exist; teaching or explaining option pricing intuition through discrete models.
- `black-scholes`: Black-Scholes-Merton Model and Extensions: BSM derivation intuition, formula, put-call parity, Greeks, limitations, and extensions for dividends, American options, and implied volatility. Use when pricing European options or computing implied volatility; deriving or interpreting BSM Greeks for hedging.
- `credit-derivatives`: Credit derivatives — CDS, CDO, credit indices, default correlation.
- `exotic-options`: Exotic Options: Barriers, Asians, lookbacks, digitals, cliquets, autocallables, and quanto options. Pricing, hedging, and risk management. Use when pricing or hedging barrier options (knock-in, knock-out); pricing Asian options (arithmetic or geometric average).
- `hedging-strategies`: Derivatives hedging — delta-neutral, gamma scalping, vega hedging.
- `interest-rate-derivatives`: Interest Rate Derivatives: Swaps, swaptions, caps/floors, curve construction, OIS discounting, and multi-curve framework. Use when pricing interest rate swaps or computing swap rates; constructing yield curves from market instruments (bootstrapping).
- `monte-carlo-pricing`: Monte Carlo Methods for Derivatives Pricing: Random number generation, GBM simulation, path-dependent options, variance reduction, Longstaff-Schwartz for Americans, and convergence analysis. Use when pricing path-dependent or exotic derivatives (Asian, barrier, lookback); pricing options on multiple underlyings (basket, rainbow, worst-of).
- `structured-products`: Structured products — autocallables, reverse convertibles, capital protected.
- `vol-surfaces`: Volatility Surface Construction and Analysis: Implied vol surface, smile/skew, SVI parameterization, SABR model, sticky strike vs sticky delta, surface dynamics, and arbitrage constraints. Use when constructing or calibrating an implied volatility surface; analyzing volatility smile, skew, or term structure patterns.
- `vol-trading`: Volatility trading — straddles, variance swaps, dispersion, VIX.

### Execution

- `execution-algos`: Execution algorithms — TWAP, VWAP, IS, POV, Iceberg for optimal trade execution. Use when the user needs to execute large orders with minimal market impact; choosing between execution algorithm types (benchmark, scheduled, opportunistic).
- `latency-optimization`: Low-latency trading infrastructure — co-location, FPGA, kernel bypass, network optimization. Use when the user is building or evaluating low-latency trading systems; optimizing tick-to-trade latency for market making or arbitrage.
- `market-microstructure-theory`: Market microstructure theory — limit order books, price discovery, bid-ask spread economics. Use when the user needs to understand how prices form in electronic markets; analyzing bid-ask spread components (adverse selection, inventory, order processing).
- `order-flow-analysis`: Order flow analysis — volume profile, footprint charts, delta for short-term price prediction. Use when the user is analyzing intraday order flow for trading signals; building volume profile analysis (POC, value area, single prints).
- `performance-metrics`: Trading Performance Metrics: Sharpe, Sortino, Calmar, Information Ratio, and comprehensive performance measurement. Use when the user needs to evaluate or compare trading strategy performance; computing risk-adjusted return metrics (Sharpe, Sortino, Calmar, IR).
- `smart-order-routing`: Smart order routing — dark pools, lit markets, internalization, and best execution. Use when the user needs to route orders across multiple venues for best execution; evaluating dark pool strategies and hidden liquidity.
- `tick-data-processing`: Tick data processing — cleaning, aggregation, bar construction from raw market data. Use when the user is working with raw tick-level trade and quote data; cleaning tick data (outliers, splits, corporate actions, bad prints).
- `transaction-cost-analysis`: Transaction cost analysis (TCA) — slippage, market impact, benchmarks for measuring execution quality. Use when the user needs to measure and decompose execution costs; evaluating broker or algorithm performance.

### Macro

- `central-bank-analysis`: Central Bank Analysis. Use when parsing central bank communications (statements, minutes, press conferences, speeches); analyzing dot plots, SEP projections, and forward guidance.
- `commodities-fundamentals`: Commodities Fundamental Analysis. Use when analyzing commodity futures term structure (contango, backwardation) and roll yield; evaluating supply-demand balances for energy, metals, or agricultural commodities.
- `economic-indicators`: Economic Indicators for Trading. Use when interpreting economic data releases and their market implications; building nowcasting models or tracking economic momentum.
- `fx-fundamentals`: FX Fundamental Analysis. Use when analyzing currency valuation using fundamental models (PPP, interest rate parity, balance of payments); evaluating central bank policy divergence and its impact on exchange rates.
- `geopolitical-risk`: Geopolitical Risk for Trading. Use when assessing the market impact of geopolitical events (conflicts, sanctions, elections); building scenario analysis frameworks for geopolitical uncertainty.
- `yield-curve-analysis`: Yield Curve Analysis. Use when analyzing term structure of interest rates for trading signals or macro assessment; designing curve trades (steepeners, flatteners, butterflies).

### Portfolio

- `alternative-allocations`: Alternative investment allocation — PE, VC, hedge funds, real assets in portfolio context. Use when the user is allocating to private equity, venture capital, hedge funds, or real assets; modeling illiquidity premiums and J-curve effects.
- `benchmark-tracking`: Benchmark Tracking: Index tracking and replication strategies — full replication, sampling, and optimization. Use when the user is building an index-tracking portfolio or ETF; minimizing tracking error against a benchmark with fewer securities.
- `black-litterman`: Black-Litterman model for portfolio allocation — combining equilibrium returns with investor views. Use when the user wants to incorporate subjective or model-driven views into portfolio optimization; standard MVO produces extreme or unintuitive weights and the user needs a better starting point.
- `factor-investing`: Factor investing and smart beta strategies — systematic exposure to return drivers. Use when the user is building factor-based portfolios (value, momentum, quality, low-vol, size); designing smart beta strategies or evaluating factor ETFs.
- `markowitz-optimization`: Markowitz Optimization: Mean-variance optimization and efficient frontier construction for portfolio allocation. Use when the user needs to construct an optimal portfolio from a universe of assets; building efficient frontiers or finding minimum-variance portfolios.
- `portfolio-attribution`: Decomposing portfolio returns into allocation, selection, and factor contributions. Use when the user needs to explain why a portfolio outperformed or underperformed its benchmark; implementing Brinson-Fachler attribution for equity portfolios.
- `rebalancing-strategies`: Portfolio rebalancing methodologies — when, how, and how much to trade. Use when the user needs to decide how often and by what rules to rebalance a portfolio; comparing calendar vs threshold vs tactical rebalancing.
- `risk-parity`: Risk parity and equal risk contribution portfolios — balancing risk, not capital. Use when the user wants a portfolio where each asset contributes equally to total risk; building an All Weather-style portfolio across asset classes.

### Quant methods

- `alpha-research`: Alpha signal discovery, testing, and evaluation. Use when researching new trading signals.
- `bayesian-methods`: Bayesian inference for trading — prior selection, posterior updating, Bayesian portfolio optimization. Use for probabilistic trading analysis.
- `deep-learning-trading`: Deep learning for trading — LSTM, transformers, sequence models for price prediction. Use when applying neural networks to financial data.
- `factor-models`: Factor model construction and analysis — Fama-French, Carhart, Barra, custom factors. Use when building or analyzing factor-based strategies.
- `kalman-filters`: Kalman filter applications in finance — dynamic beta estimation, pairs trading, state-space models. Use for dynamic parameter estimation.
- `ml-for-finance`: Machine learning for trading — supervised models, feature importance, cross-validation for time series. Use when applying ML to trading problems.
- `regime-detection`: Market regime detection using HMM, Markov switching, and structural break methods. Use when identifying market environments.
- `reinforcement-learning-trading`: Reinforcement learning for trading — Q-learning, policy gradient, reward shaping for portfolio management. Use when exploring RL-based trading systems.
- `signal-processing`: Signal processing for financial data — wavelets, Fourier analysis, noise filtering. Use when extracting signals from noisy financial data.
- `time-series-analysis`: Time series analysis for financial data — ARIMA, GARCH, cointegration, stationarity. Use when modeling financial time series.

### Risk

- `correlation-risk`: Regime-dependent correlation, diversification failure, dynamic correlation models, and correlation trading strategies. Use when the user analyzes portfolio diversification and correlation assumptions; correlation breakdown during market stress events.
- `counterparty-risk`: Counterparty Credit Risk: Margin, collateral, CVA/DVA/FVA, central clearing, netting, wrong-way risk, and credit support framework. Use when evaluating counterparty exposure in OTC derivative portfolios; computing CVA, DVA, or FVA for derivative pricing.
- `drawdown-management`: Max drawdown, recovery analysis, conditional drawdown at risk, stop-loss design, de-leveraging rules, and drawdown-based position sizing. Use when analyzing drawdown characteristics of a strategy or portfolio; designing stop-loss or de-leveraging rules.
- `expected-shortfall`: Expected Shortfall calculation, advantages over VaR, regulatory adoption under FRTB, extreme value theory, and tail dependence modeling. Use when the user needs a coherent risk measure that captures tail losses beyond VaR; regulatory capital computation under FRTB (Fundamental Review of the Trading Book).
- `greeks-management`: Options Greeks Management: Delta, gamma, vega, theta hedging and higher-order Greeks. Portfolio-level risk management, dynamic hedging, and rebalancing strategies. Use when the user manages an options portfolio and needs to hedge or analyze risk; delta-neutral portfolio construction or adjustment.
- `liquidity-risk`: Bid-ask spreads, market impact, Amihud illiquidity, liquidity-adjusted VaR, and the illiquidity premium. Use when evaluating the liquidity profile of a portfolio or individual positions; estimating market impact costs for large trades.
- `position-sizing`: Kelly criterion, optimal-f, fixed fractional, volatility targeting, risk parity position sizing, and practical implementation. Use when designing position sizing rules for a trading strategy; applying Kelly criterion or fractional Kelly to determine bet size.
- `stress-testing`: Historical, hypothetical, and reverse stress testing. Scenario design, regulatory frameworks, crisis replay, and integration with risk management. Use when the user needs to design stress test scenarios for a portfolio or trading desk; regulatory stress testing requirements (CCAR, DFAST, EBA, PRA).
- `tail-risk-hedging`: Put spreads, VIX calls, tail risk parity, cost-effective crash protection, and systematic tail hedging programs. Use when the user wants to protect a portfolio against extreme market declines; evaluating cost-effective hedging instruments for left-tail events.
- `var-models`: Value at Risk Models: Parametric, historical simulation, and Monte Carlo VaR. Confidence levels, holding periods, backtesting, regulatory requirements, and known limitations. Use when the user asks about VaR calculation for a portfolio or single position; risk reporting requires VaR numbers at specific confidence levels.

### Strategies

- `carry-strategies`: Carry strategies across asset classes — FX carry, yield curve carry, commodity roll.
- `event-driven`: Event-driven trading — earnings, M&A arb, index rebalancing, spin-offs.
- `market-making`: Market making strategies — bid-ask management, inventory risk, Avellaneda-Stoikov framework. Use for market-making strategy design.
- `mean-reversion`: Mean reversion strategies — Bollinger, Z-score, Ornstein-Uhlenbeck, and statistical approaches. Use when designing mean-reversion systems.
- `momentum-strategies`: Momentum strategy design — time-series, cross-sectional, and dual momentum approaches. Use when building momentum-based systems.
- `multi-asset-strategies`: Multi-asset systematic strategies — risk premia, CTA, global macro systematic.
- `pairs-trading`: Pairs trading methodology — cointegration, distance, copula methods. Use when designing market-neutral pairs strategies.
- `relative-value`: Relative value strategies — cross-asset, capital structure, convertible arb.
- `stat-arb`: Statistical arbitrage — PCA-based, factor-neutral, sector-neutral portfolio construction. Use for stat-arb strategy development.
- `trend-following`: Trend-following strategies — CTA-style, moving averages, breakout systems, Turtle Trading. Use when designing trend-based systems.

## License

MIT, see [LICENSE](LICENSE). Original work by [Brain Bytes](https://github.com/brainbytes-dev) and the Everything Claude Trading contributors.
