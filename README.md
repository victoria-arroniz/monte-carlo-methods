# Monte Carlo Methods — Simulation, Integration and MCMC

Three projects covering the full spectrum of Monte Carlo techniques: from basic random variable generation and variance reduction to a from-scratch Metropolis-Hastings MCMC sampler for Bayesian inference.

## Context

MSc in Statistics & Data Science, University College Dublin — Monte Carlo Methods module.

## Notebooks

### [01 — Direct Simulation, Rejection and Inversion Sampling](notebooks/01-direct-mc-rejection-inversion.qmd)

Explores the distribution of $Y = X_1 + X_2$ (sum of two Binomials, itself non-Binomial) via three sampling strategies drawing $R = 20{,}000$ samples each:

- **Direct MC** — simulate $X_1$ and $X_2$ independently and sum
- **Rejection sampling** — construct an envelope density and accept/reject proposals
- **Inversion sampling** — derive and apply the inverse CDF

Results compared to theoretical moments; histograms and summary statistics reported for each method.

### [02 — Importance Sampling and Variance Reduction](notebooks/02-importance-sampling-variance-reduction.qmd)

Estimates the expected basic reproductive rate $\mathbb{E}[R_0]$ for a disease model where $R_0 = zx + (1-z)\exp(\epsilon + x)$:

- **Analytical derivation** — closed-form expression for $\mathbb{E}[R_0]$
- **Direct Monte Carlo** — naive estimator; convergence rate as a function of sample size
- **Importance sampling** — proposal distribution chosen to reduce variance
- **Control variates** — variance reduction via a correlated auxiliary variable

Efficiency of each estimator compared via MC standard errors across varying sample sizes.

### [03 — Metropolis-Hastings MCMC for Bayesian Regression](notebooks/03-mcmc-bayesian-regression.qmd)

Full Bayesian linear regression on sales data (`data/sales.csv`, 100 companies, 3 marketing channels) using a custom MH sampler written from scratch:

- **Posterior derivation** — full conditionals for $\beta$ and $\sigma$ under conjugate priors
- **MH acceptance ratio** — derivation for multivariate $\beta$ (Normal proposals) and $\sigma$ (Gamma proposals)
- **MH implementation** — 4 independent chains; trace plots; autocorrelation analysis
- **Posterior summaries** — means, SDs and standard errors for all parameters
- **Convergence diagnostics** — Brooks–Gelman–Rubin $\hat{R}$ statistic; chains converge to $\hat{R} \approx 1$ for all parameters

## Tech stack

| Layer | Tools |
|---|---|
| Language | R (Quarto documents) |
| Core methods | Custom R functions (no MCMC packages) |
| Diagnostics | `coda` (BGR $\hat{R}$), `cor.test` |
| Visualisation | Base R graphics |

## Key results

- Rejection and inversion sampling recover the same distribution as direct MC, validating all three implementations
- Importance sampling reduces MC standard error by ~40% vs direct estimation for $\mathbb{E}[R_0]$
- MH sampler achieves $\hat{R} < 1.01$ for all three $\beta$ parameters and $\sigma$ after 50,000 iterations with autoburnin; chains mix well with low autocorrelation

## Data

`data/sales.csv` — synthetic marketing and sales data for 100 companies (YouTube spend, Facebook spend, newspaper spend, sales volume). No PII.
