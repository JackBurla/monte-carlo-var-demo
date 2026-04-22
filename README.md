# Monte Carlo Portfolio VaR — demo using [burla.dev](https://burla.dev)

A single self-contained Jupyter notebook that uses `burla.remote_parallel_map` to run a large-scale Monte Carlo simulation of portfolio returns, computes 10-day Value-at-Risk (VaR) and Expected Shortfall (CVaR), and stress-tests it against a volatility-shock sweep — all in parallel across a remote burla cluster.

## What it shows

- A **local baseline** (1 CPU) simulating 1,000,000 future return paths of a 5-asset portfolio.
- A **remote run** using `remote_parallel_map` to simulate **10,000,000 paths** across parallel workers on burla.
- A **bonus stress-test pipeline**: a second `remote_parallel_map` call that sweeps 20 volatility-shock multipliers in parallel — the "data-pipeline" pattern burla is built for.

## Measured performance ([outputs/results.json](outputs/results.json))

| step | paths | wall time | throughput |
|---|---|---|---|
| Local baseline (1 CPU) | 1,000,000 | ~1.2 s | ~0.86 M/s |
| Remote warmup (boots a node) | 1,000 | ~1 s | — |
| Remote main run (10-day VaR) | 10,000,000 | ~5 s | ~1.9 M/s |
| Scenario sweep (20 stress multipliers) | 10,000,000 | ~2 s | ~4.6 M/s |

Tail-risk numbers at 10M paths: 95% VaR ≈ **4.04%**, 99% VaR ≈ **5.72%**, 95% CVaR ≈ **5.07%**.

## Repo layout

- [`monte_carlo_var_burla.ipynb`](monte_carlo_var_burla.ipynb) — the demo notebook (reads top-to-bottom).
- [`requirements.txt`](requirements.txt) — pinned minimum deps.
- [`outputs/results.json`](outputs/results.json) — full numeric record of the last run.
- [`outputs/return_distribution.png`](outputs/return_distribution.png) — histogram of terminal returns with VaR/CVaR tails shaded.
- [`outputs/scenario_sweep.png`](outputs/scenario_sweep.png) — VaR vs. volatility-shock line plot.

## Running it

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
burla login                         # one-time browser-based auth
jupyter notebook monte_carlo_var_burla.ipynb
```

Or execute the whole thing headlessly and rewrite the notebook in place with fresh timings:

```bash
jupyter nbconvert --to notebook --execute --inplace \
    --ExecutePreprocessor.timeout=1800 monte_carlo_var_burla.ipynb
```

## Key design note: `grow=True` vs. `grow=False`

- The **first** `remote_parallel_map` call uses `grow=True` so the cluster auto-boots any nodes it needs. This pays the one-time node-boot cost.
- **Subsequent** calls use `grow=False` so they reuse the already-warm nodes instead of re-triggering the autoscaler. This is what drops per-call overhead from ~70 s to ~5 s for the same 10 M-path workload, and is the difference between a demo that looks slow and a demo that looks fast.
