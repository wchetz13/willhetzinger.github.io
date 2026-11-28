# William Hetzinger — Quantitative Finance & ML Portfolio

This repository serves as a curated portfolio of applied quantitative finance, stochastic modeling, numerical methods, and production-style analytical systems built in Python.

These projects are designed to demonstrate practical understanding of:

- Derivatives pricing and sensitivity analysis
- Monte Carlo methods and variance reduction
- Time series modeling and risk analytics
- Optimization under constraints
- Data pipelines and analytical system design

Each project is self-contained with full documentation, reproducible code, and visual validation.

---

## Projects

### [quant-lab](https://github.com/wchetz13/quant-lab): one self-contained project per folder

Heston stochastic volatility (Fourier pricing, QE Monte Carlo, calibration), SVI smiles, Dupire local volatility, SABR, American options (Longstaff–Schwartz), binomial/trinomial trees, yield-curve bootstrapping with Nelson–Siegel–Svensson, VaR/ES backtesting, GARCH forecasting, portfolio optimization, and purged cross-validation. Each project has a README with the math, a test suite checked against analytic limits or independent methods, and CI.

---

### [Monte Carlo Simulation for Pricing Under Uncertainty](https://github.com/wchetz13/monte-carlo-options-pricing)
Monte Carlo option pricing with antithetic and control variates, Black–Scholes validation, standard error reporting, convergence analysis, and pathwise, likelihood-ratio and bump-and-revalue Greeks.

---

### [Options Payoff & Greeks Modeling](https://github.com/wchetz13/options-payoff-greeks)
Black–Scholes Greeks and Greeks surfaces, multi-leg strategies, payoff diagrams, and a safeguarded Newton implied volatility solver.

---

### [Time Series Forecasting of Margin & Returns](https://github.com/wchetz13/margin-returns-forecasting)
ARIMA/Prophet/GARCH forecasting of returns with walk-forward validation, baselines and Diebold–Mariano tests.

---

### Engineering
[order-matching-engine](https://github.com/wchetz13/order-matching-engine) (TypeScript limit order book) and [derivatives-pricing-engine](https://github.com/wchetz13/derivatives-pricing-engine) (typed Python pricing engine with CLI, FastAPI service and CI).

---

## About

I work at the intersection of pricing strategy, quantitative modeling, and applied data science.  
These projects reflect a focus on using mathematical, statistical, and computational methods to analyze uncertainty, model financial risk, and build decision systems that translate theory into practical application.

