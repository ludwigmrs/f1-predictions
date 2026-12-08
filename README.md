# F1 predictions

Each driver's probability of winning the Formula 1 World Championship, updated
automatically after every Grand Prix.

**Live site: [ludwigmrs.github.io/f1-predictions](https://ludwigmrs.github.io/f1-predictions/)** (in French)

The site shows:
- **Title odds** for every driver, from 200,000 simulations of the rest of the season.
- **Points still up for grabs** (remaining GPs and sprints), and the drivers already
  mathematically eliminated.
- **How the odds evolved** race after race over the season.
- **A detail table**: current points, maximum reachable points, expected points, title probability.
- **A "Méthode" (method) page** explaining the model and its measured accuracy.

## How it works

```mermaid
flowchart LR
    A[Jolpica F1 API<br/>results since 2014] --> B[Features<br/>known before each race]
    B --> C[LightGBM<br/>finishing position]
    B --> D[LightGBM<br/>retirement probability]
    C --> E[Monte Carlo<br/>rest of the season]
    D --> E
    E --> F[Title odds<br/>+ static site]
```

### 1. One model per race

Two LightGBM models are trained on every race since 2014: one predicts the finishing
position (regression), the other the probability of retiring (classification). They only use
information known **before** the race ([`features.py`](f1pred/features.py)):

| Feature | Meaning |
|---|---|
| `drv_form3`, `drv_form5` | Driver's average finishing position over the last 3 and 5 races |
| `team_form5` | Team's average position over the last 5 races |
| `circuit_hist` | Driver's past average on this circuit |
| `teammate_delta` | Gap to the teammate over the last 5 races |
| `dnf_rate10` | Retirement rate over the last 10 races |
| `points_share` | Driver's share of the points scored so far this season |

Grid position is deliberately left out: it is unknown for future races.

### 2. Weighting for the 2026 regulations

New engines and new cars mean that pre-2026 history predicts the current pecking order
poorly. Races from the current season weigh **5×** more in training, and older seasons
weigh less and less (×0.8 per year) ([`model.py`](f1pred/model.py)).

### 3. Simulating the rest of the season

For each remaining race ([`simulate.py`](f1pred/simulate.py)): start from each driver's
predicted position, add random noise, draw retirements, then award points using the
official scoring (GP and sprint, [`rules.py`](f1pred/rules.py)). Repeat 200,000 times. A
driver's title probability is the share of simulations they finish on top of, with the
official tie-break (number of wins, then 2nd places, and so on).

A season is not a series of independent races: a car can stay slow for several weekends,
an engine can fail again and again. So each simulated season draws its own **persistent
shocks**: a form shift per driver, a form shift per team, and a reliability multiplier.
Their size is measured, not guessed ([`shocks.py`](f1pred/shocks.py)): after each race of
past seasons, the model forecasts the next 6 races, and the errors against actual results
are split into team form, driver form and race-to-race noise.

### 4. Measured accuracy

A backtest replays the last races of the season: after each one, the next race is predicted
using only the data available at that time. The Brier score for the race winner and the
podium is compared with a baseline that gives everyone the same chance. The results are on
the site's method page.

### Edge cases handled

- **Postponed races** are ordered by race date, not by round number ([`chrono.py`](f1pred/chrono.py)).
- **Cancelled races**: a round still not run 7 days after its date is treated as cancelled.
- **Partial results**: a round with fewer than 15 results is treated as not published yet.
- **Season decided**: once the leader can no longer be caught, the site announces the champion.

## Limitations

The model ignores qualifying, weather, engine penalties and in-season technical upgrades.
It assumes races are run over the full distance. The probabilities describe uncertainty,
not certainty.

## Code layout

| File | Role |
|---|---|
| [`f1pred/data.py`](f1pred/data.py) | Downloads and caches results, calendar and lineups from the Jolpica API |
| [`f1pred/features.py`](f1pred/features.py) | Per-race, per-driver features, using only earlier races |
| [`f1pred/model.py`](f1pred/model.py) | The two LightGBM models and the season weighting |
| [`f1pred/shocks.py`](f1pred/shocks.py) | Estimates persistent form and reliability shocks from past forecast errors |
| [`f1pred/simulate.py`](f1pred/simulate.py) | Vectorized Monte Carlo simulation of the rest of the season |
| [`f1pred/rules.py`](f1pred/rules.py) | 2026 sporting rules: points scales, tie-break |
| [`f1pred/chrono.py`](f1pred/chrono.py) | Chronological race order, postponed and cancelled races |
| [`f1pred/pipeline.py`](f1pred/pipeline.py) | Full run: data, training, history, backtest, site |
| [`f1pred/site.py`](f1pred/site.py), [`templates/`](f1pred/templates) | Static site (Jinja2 + Plotly) |

Python 3.12+, managed with [uv](https://docs.astral.sh/uv/). Main dependencies: pandas,
NumPy, LightGBM, scikit-learn, Jinja2, Plotly.

## Run locally

```bash
uv sync
uv run python -m f1pred run            # downloads new data and generates site/
uv run python -m f1pred run --offline  # no network, from data/raw/
uv run pytest
```

Other options of `run`:

| Option | Effect |
|---|---|
| `--force` | Recompute even when there is no new race |
| `--sims N` | Simulations per race for the history and the backtest (default 10,000) |
| `--sims-final N` | Simulations for the latest race, shown on the site (default 200,000) |
| `--seed N` | Random seed (default 0) |
| `--data-dir`, `--out` | Data folder (default `data`) and site folder (default `site`) |

## Automation

- `.github/workflows/update.yml`: Monday and Tuesday at 8:00 UTC (and on demand). The `build`
  job updates and commits `data/`, then prepares `site/`; the `deploy` job publishes it to
  GitHub Pages, only when there is something new.
- In the off-season, if the last commit is more than 45 days old, `build` pushes an empty
  `chore: keepalive` commit so that GitHub does not disable the cron.
- `data/residuals_<season>.parquet` (versioned, a few dozen KB) caches the forecast errors of
  the previous, frozen season: it is recomputed automatically if the results change, or if
  `CACHE_VERSION` (`f1pred/pipeline.py`) is incremented. Increment it whenever the model, the
  features or the forecast change.
- `.github/workflows/test.yml`: ruff + pytest on every push and every pull request.
- The cron and the `github-pages` environment only work on the default branch.

## First deployment

1. Merge the work into the default branch (`main`).
2. Settings → Pages → Source = "GitHub Actions".
3. No branch protection requiring a PR on `main`: the bot pushes `data/` to it.
4. Run `gh workflow run update -f force=true` once. `data/state.json` is versioned: without
   `force`, the first scheduled run sees no new race and publishes nothing (the site stays
   a 404 until the next GP).

## If deployment failed

If the `deploy` job fails after `build` has already committed the data, the next scheduled
run does nothing: the race and the results fingerprint are already in `data/history.json`
and `data/state.json`. On the same day, "Re-run failed jobs" on that run is enough (the Pages
artifact is only kept for one day). Otherwise, force a new computation and deployment by
running the `update` workflow manually with `force` checked:

```bash
gh workflow run update -f force=true
```

## Data

Results come from the [Jolpica F1 API](https://github.com/jolpica/jolpica-f1).
Unofficial project, not affiliated with Formula 1 or the FIA.
