# William Hetzinger — Quantitative Finance Portfolio

Quantitative finance and software engineering: derivatives pricing, volatility modelling, risk, and the systems that run them. Every project is tested against analytic limits, published benchmarks or independent methods, and runs in CI.

## quant-lab: quantitative finance projects, one per folder

Source: [github.com/wchetz13/quant-lab](https://github.com/wchetz13/quant-lab)

| Project | Highlights |
|---|---|
| [Heston stochastic volatility](https://github.com/wchetz13/quant-lab/tree/main/heston) | Fourier pricing with the "little Heston trap" characteristic function; Andersen QE Monte Carlo agrees within 1 s.e. when the Feller condition is violated; calibration with identifiability diagnostics |
| [SVI volatility smiles](https://github.com/wchetz13/quant-lab/tree/main/svi) | Quasi-explicit calibration, Durrleman's butterfly condition, calendar checks, and the implied risk-neutral density |
| [Dupire local volatility](https://github.com/wchetz13/quant-lab/tree/main/dupire) | Local vol extracted from an arbitrage-free SVI surface; the local-vol Monte Carlo reprices the input smile |
| [SABR](https://github.com/wchetz13/quant-lab/tree/main/sabr) | Hagan's implied vol expansion checked against Monte Carlo, with calibration and the negative-density failure at long expiries |
| [American options](https://github.com/wchetz13/quant-lab/tree/main/american-options) | Longstaff–Schwartz regression Monte Carlo as an out-of-sample lower bound; a Bermudan tree reproduces the original paper's Table 1 |
| [Binomial and trinomial trees](https://github.com/wchetz13/quant-lab/tree/main/trees) | CRR, Jarrow–Rudd and Leisen–Reimer lattices, Broadie–Detemple smoothing with Richardson extrapolation, tree Greeks, convergence study |
| [Yield curves](https://github.com/wchetz13/quant-lab/tree/main/yield-curve) | Bootstrapping discount curves from deposits and par swaps; Nelson–Siegel–Svensson fitting by variable projection |
| [VaR and Expected Shortfall](https://github.com/wchetz13/quant-lab/tree/main/var-backtest) | Historical, Gaussian, EWMA and filtered historical simulation forecasters, scored with Kupiec, Christoffersen, Basel traffic-light and Acerbi–Székely backtests |
| [GARCH volatility forecasting](https://github.com/wchetz13/quant-lab/tree/main/garch) | GARCH and GJR-GARCH maximum likelihood, multi-step forecasts, out-of-sample comparison with QLIKE and Diebold–Mariano tests |
| [Portfolio optimization](https://github.com/wchetz13/quant-lab/tree/main/portfolio-opt) | Mean-variance frontier, risk parity, Black–Litterman, and a Monte Carlo study of estimation error with Ledoit–Wolf shrinkage |
| [Purged cross-validation (ML)](https://github.com/wchetz13/quant-lab/tree/main/purged-cv) | Purged k-fold with embargo for financial machine learning; shuffled k-fold finds AUC 0.70 in pure noise, purged CV correctly reports chance |

## Engineering

| Repository | Highlights |
|---|---|
| [order-matching-engine](https://github.com/wchetz13/order-matching-engine) | TypeScript limit order book: price-time priority, IOC/FOK/market orders, event-sourced deterministic replay, HTTP API |
| [derivatives-pricing-engine](https://github.com/wchetz13/derivatives-pricing-engine) | Typed Python pricing engine: Black–Scholes, binomial and Monte Carlo, with Greeks for every model; CLI, FastAPI service, Docker, CI |

## Earlier projects

1. [Monte Carlo Simulation for Pricing Under Uncertainty](https://github.com/wchetz13/monte-carlo-options-pricing): antithetic and control variates, pathwise, likelihood-ratio and bump-and-revalue Greeks
2. [Options Payoff & Greeks Modeling](https://github.com/wchetz13/options-payoff-greeks): Greeks surfaces, multi-leg strategies, and a safeguarded Newton implied volatility solver
3. [Time Series Forecasting of Margin & Returns](https://github.com/wchetz13/margin-returns-forecasting): ARIMA, Prophet and GARCH forecasting with walk-forward validation and Diebold–Mariano tests
