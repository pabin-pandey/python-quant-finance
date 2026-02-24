# python-quant-finance

Quantitative finance implementations in Python covering derivatives pricing, stochastic modeling, and equity analytics. Each notebook is a self-contained analysis built from financial first principles.

**Live demos and full write-ups:** [prabin-portfolio-4i4v.vercel.app](https://prabin-portfolio-4i4v.vercel.app)

---

## Notebooks

| File | Topic | Key Methods |
|------|-------|-------------|
| [black-scholes-options-pricing.ipynb](notebooks/black-scholes-options-pricing.ipynb) | European options pricing | Black-Scholes, put-call parity, dividend adjustment |
| [black-scholes-greeks-implied-vol.ipynb](notebooks/black-scholes-greeks-implied-vol.ipynb) | Greeks & implied volatility | Δ, Γ, Θ, ν, ρ · Nelson-Siegel · bisection calibration |
| [monte-carlo-gbm-simulation.ipynb](notebooks/monte-carlo-gbm-simulation.ipynb) | Stochastic price simulation | GBM, CRR up/down factors, 1,000 Monte Carlo paths |
| [crr-binomial-tree-pricing.ipynb](notebooks/crr-binomial-tree-pricing.ipynb) | Binomial tree option pricing | CRR model, convergence to Black-Scholes, TSLA stress test |
| [sp100-equity-analytics.ipynb](notebooks/sp100-equity-analytics.ipynb) | S&P 100 cross-sectional analytics | Log returns, 99×99 correlation matrix, heatmap |
| [black-scholes-dividend-extension.ipynb](notebooks/black-scholes-dividend-extension.ipynb) | Payoff curves & dividend sensitivity | Scenario sweep, dividend yield impact, overlay charts |

---

## Selected Results

- Black-Scholes call validated at **$0.3423** against benchmark
- AAPL implied volatility calibrated from June 2020 market price via bisection (< $0.001 tolerance)
- CRR binomial error reduced **72%** with finer grid (5,000 trials × 1,000 steps)
- BAC/JPM identified as highest-correlated S&P 100 pair; DUK/NFLX as lowest
- Monte Carlo simulated annual return of **~0.64%** vs 1% risk-free rate (GBM with drift)

---

## Stack

Python · NumPy · Pandas · SciPy · Matplotlib

---

## How to Run

```bash
git clone https://github.com/pabin-pandey/python-quant-finance.git
cd python-quant-finance
pip install numpy pandas scipy matplotlib jupyter
jupyter notebook notebooks/
```

No external data files required — all inputs are embedded in each notebook.
