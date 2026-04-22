# Monte Carlo 10-day VaR on a linear book, run in parallel via [burla](https://burla.dev)

A single executed Jupyter notebook that:

1. Simulates the 10-trading-day terminal return of a stylized 5-asset book under
   multivariate GBM with constant drift and covariance.
2. Uses a path-independent kernel with antithetic variates — one Cholesky matmul per
   path instead of H daily steps, and every Z paired with its negation.
3. Fans the simulation out to a burla cluster via `remote_parallel_map`, aggregates the
   sample, and computes 95/99% VaR, 95/99% Expected Shortfall, Monte Carlo standard
   errors on the VaR quantiles, and a linearized-normal parametric VaR cross-check.
4. Runs a 20-point vol-shock stress sweep as an independent `remote_parallel_map`
   pipeline.

## What this isn't

Gaussian log-returns with constant covariance are the wrong tail model for a real desk.
A production VaR would want fat tails (Student-t, EVT), time-varying covariance (EWMA /
GARCH / HAR), or historical simulation, and would decompose the book into risk factors
rather than use raw asset returns. The point of this repo is the `burla` parallelism
pattern and the MC mechanics, not the risk model.

## Run it

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
burla login    # one-time browser-based auth
jupyter nbconvert --to notebook --execute --inplace \
    --ExecutePreprocessor.timeout=1800 monte_carlo_var_burla.ipynb
```

## Where burla actually wins (and where it doesn't)

On a well-vectorized numpy kernel, a single fast local core will typically out-throughput
one remote worker once RPC + pickling + wire time is counted. `burla` is not a drop-in
"make my laptop faster" — it wins when

- the aggregate workload exceeds local wall time or memory (e.g. 10³ scenarios × 10⁷
  paths), or
- the work decomposes into many independent sub-jobs that map onto one
  `remote_parallel_map` call each (stress-test families, parameter grids, per-factor
  risk runs).

The vol-shock sweep in the notebook is the natural-shape use case. The single-stream
remote run is mainly a sanity check that the remote kernel produces the same distribution
as the local one.

## Operational note on `remote_parallel_map`

The **first** call uses `grow=True` so burla's autoscaler boots a node. **Every
subsequent call** uses `grow=False` to pin to the already-warm workers. `grow=True` on
every call re-invokes the autoscaler per call and adds ~60s of round-trip even when
capacity is already there.

## Artifacts

- [`monte_carlo_var_burla.ipynb`](monte_carlo_var_burla.ipynb) — executed, with inline
  plots and prints.
- [`outputs/results.json`](outputs/results.json) — timings, VaR/ES ± MC SE, parametric
  cross-check, full scenario sweep.
- [`outputs/return_distribution.png`](outputs/return_distribution.png) — terminal return
  histogram with VaR lines and ES(95) tail shaded.
- [`outputs/scenario_sweep.png`](outputs/scenario_sweep.png) — 95% VaR vs. vol-shock
  multiplier.
