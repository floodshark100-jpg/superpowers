---
name: cbbsim-daily
description: Use when your human partner mentions college basketball, NCAAB, CBB, cbbsim or "college hoops", or asks to simulate, price or recalibrate college games for today or tomorrow, even without naming the tool — runs the cbbsim men's college basketball model (refresh ESPN results, simulate a day's slate for fair spreads, totals and moneylines, optionally price against market odds, recalibrate, build the local page). Not for NBA work (that is nbasim).
---

# cbbsim: college basketball daily handoff

cbbsim is a team-level possession model for men's Division I basketball. It lives in `cbbsim/`
on the `cbbsim` branch (design: `docs/cbbsim-design.md`, tests: `tests/cbb/`). It answers
game questions only — spreads, totals, moneylines — not player props.

## Ground rules (these came from your human partner; keep them)

- **Odds cost money; results don't.** ESPN's scoreboard is free. An Odds API pull is about
  3 credits (`basketball_ncaab` h2h, spreads, totals). Before any `--pull`, run `--estimate`,
  tell your human partner the credit cost and which key, and wait for a yes. If they say "don't
  pull data" or "no odds", run without `--pull` — the slate is then simulated offline and nothing
  is sent to the odds service.
- **Never ask for, print, log or store an API key.** Load it for one command from the Windows
  User environment and remove it afterwards (see "Pulling odds").
- **No betting advice.** Report fair numbers and model-vs-market gaps as model output. No stake
  sizing, no "bet this", never place bets.
- **Say whether it's calibrated.** `output_cbb/<date>/meta.json` has `calibrated` and the six
  checks. If it's false, say the numbers are uncalibrated when you report them.
- **Ask before outward actions**: publishing the page, pushing to GitHub, sending anything.
- Your human partner often works over Remote Control: put any question and its choices in the
  closing text.

## Superpowers skills to use with this one

- **Before reporting any run** — REQUIRED: superpowers:verification-before-completion. Read the
  numbers from `games.csv`, `edges.csv` and `meta.json` that this run wrote; never report a slate,
  calibration status or credit count you haven't seen in this session's output.
- **Changing cbbsim code** (model, fetchers, page) — REQUIRED: superpowers:test-driven-development,
  with `tests/cbb/` as the suite. For anything bigger than a fix, start with
  superpowers:brainstorming and superpowers:writing-plans.
- **A run fails, or numbers look wrong** (a failing test, a calibration check that regressed,
  a game with an absurd line) — REQUIRED: superpowers:systematic-debugging before changing code
  or settings.
- **The slow calibration** — run it in the background (below) and keep doing other work; don't
  sit waiting on it.
- **Merging or wrapping up the `cbbsim` branch** — superpowers:finishing-a-development-branch.

## Environment

PowerShell, from the repo root:

```powershell
$env:PYTHONPATH='.'; $env:PYTHONIOENCODING='utf-8'
$py = 'C:/Users/Flood/.venvs/nbasim/Scripts/python.exe'
```

Make sure the `cbbsim` branch is checked out (`git branch --show-current`); the package
doesn't exist on `main` until it's merged.

## The daily run

"Tomorrow" means the calendar day after today's date in the session. Dates are ISO (`2026-12-10`).

1. **Refresh results** (free): `& $py -m cbbsim update`
   It re-fetches from two days before the last stored date through today into `data/cbbsim.db`.
2. **Simulate the slate** (free, offline unless `--pull`):
   `& $py -m cbbsim slate --date D`
   This also fetches that day's schedule from ESPN, fits ratings from all finished games before D,
   simulates each scheduled game 10,000 times (`--sims`, `--seed` to change), and writes
   `output_cbb/D/games.csv`, `edges.csv`, `meta.json`. Without odds, `edges.csv` is empty — normal.
3. **Build the page** (local only): `& $py -m cbbsim page --date D` → `cbb_page/index.html`.
   It is not published; publish it only if your human partner asks.
4. **Report** a table per game, sorted by start time:

   | Game (away @ home) | Sim score | Fair line | Fair total | Home win |

   from `games.csv`: `away_pts`/`home_pts` rounded, fair line = home `fair_spread` written as
   "Team −X" for the favourite, `fair_total`, `p_home` as a percent. Flag games where
   `home_known` or `away_known` is false — those are non-D-I visitors (pooled into one `NON_D1`
   rating) or teams with no history, and their numbers are the least reliable. Then state the
   calibration status and that no odds were pulled (or the credits used).

## Updating the dashboard artifact

The dashboard (https://claude.ai/artifact/VNd31XkdYxxnc8r7YYb7GL, slug
`e5c4b572-fd6e-45dd-8134-025cecb957f1`) reads every date from its data, so an update never
touches the page:

1. `& $py -m cbbsim dashboard --date D` (D = today). It refreshes results, simulates D and the
   day after, records D's picks and grades finished ones in `data/cbb_pick_log.csv`, and writes
   `dashboard_cbb/today.json`, `tomorrow.json`, `recent.json`, `checks.json`, `teams.json`
   (season points per game for and against, per team), `daily.json` (win-loss record by day and
   the running total) and `picks.json` (every graded pick).
2. Upload the seven files to the artifact, then point datasets `today`, `tomorrow`, `recent`,
   `checks`, `teams`, `daily` and `picks` at the new urls with `updated.at` set to now (one
   write, each with its `ifVersion`).
3. Delete the uploads they replaced, and read the page's check before reporting.
4. Commit `data/cbb_pick_log.csv` on the `cbbsim` branch and push it: the record lives in that
   file. A graded pick is never rewritten, so the record is what was published before tip-off.

A scheduled task ("Daily cbbsim dashboard refresh", 4:58 am Eastern) does this every morning in
a fresh cloud session.

"Today" is the session's date: a day whose games haven't finished has no results yet, so
`recent` covers the seven days before D.

## Pulling odds (only after your human partner approves the cost)

```powershell
& $py -m cbbsim slate --date D --estimate
$env:ODDS_API_KEY=[Environment]::GetEnvironmentVariable('ODDS_API_KEY_4','User')
& $py -m cbbsim slate --date D --pull
Remove-Item Env:ODDS_API_KEY
```

Pick a key with credits left: `& $py tools/key_balance.py ODDS_API_KEY ODDS_API_KEY_3 ODDS_API_KEY_4 ODDS_API_KEY_5`
(prints balances only). The run prints `credits used` / `remaining` — pass those on. Pulls are
cached for a few minutes, so re-running the slate right after reuses the cache. Unmatched odds
events are listed in `meta.json` → `unmatched_odds`; mention them if there are many.

`edges.csv` columns to report: `away_team` @ `home_team`, `market` (h2h / spreads / totals),
`side`, `point` (the line), `best_price` at `best_book`, `sim_prob` (model chance; `push_prob` for
whole-number lines), `sharp_prob` (sharp books' no-vig chance, blank if none posted), and `ev`
per $1, where ev = win·decimal − (1 − push).
Present these as gaps between the model and the market, not as picks.

## Recalibrating

`& $py -m cbbsim calibrate` tunes on `--fit-season` (default 2022-23 2023-24 2024-25) and tests on
`--test-season` (default 2025-26), then writes `data/cbb_calibration.json`, which `slate` reads
automatically. It is slow (well over an hour), so run it in the background and log it:

```bash
PYTHONPATH=. PYTHONIOENCODING=utf-8 C:/Users/Flood/.venvs/nbasim/Scripts/python.exe -m cbbsim calibrate > reports/cbb_calibrate.log 2>&1
```

Tuning needs the fit seasons in the database. The earliest stored season only serves as history
for the next one. To add an older season, backfill it (free, ~160 ESPN calls a season):
`& $py -m cbbsim update --start 2021-11-01 --end 2022-04-10`.

Read the result as: the six checks (margin bias within 1.0, margin spread ratio 0.95–1.05,
total bias within 1.5, total spread ratio 0.95–1.05, win log loss below the home-rate baseline,
win reliability within 0.05) and `grid_edges` — any setting that ended on the first or last grid
value in `cbbsim/backtest.py` (`RATE_GRIDS`, `SIM_GRIDS`) means the best value may lie beyond it,
so widen that grid and rerun. Report checks as a table with pass/fail, plus the current-season
scores, which are usually worse early in the year (many games against weak non-D-I teams).

## When something breaks

- `no odds: no cached odds ... nothing was sent` on an offline run is expected, not an error.
- ESPN fetch failures retry three times. If a day keeps failing, report it and carry on with the
  games already stored.
- Anything else: superpowers:systematic-debugging — find the root cause before changing code.
- Run `& $py -m pytest tests/cbb -q` after any code change, and show the output before saying it
  passes. Commit on the `cbbsim` branch and end commit messages with
  `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`. Pushing needs your human partner's
  GitHub repo URL.
