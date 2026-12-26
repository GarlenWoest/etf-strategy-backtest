# Can a $100 account reach $1,000 with simple ETF or commodity strategies? Three pre-registered studies

**Three pre-registered backtest studies of end-of-day strategies: 92 on gold, S&P 500, Nasdaq-100 and long Treasury ETFs and their 2x/3x leveraged versions (2004–2023), 26 on gold, silver and oil, and 16 long-history re-tests of the closest near-misses (1927–2018).**

**Headline: 0 of 134 pre-registered strategies were validated** (the Deflated Sharpe test used the cumulative N = 134). Over 1927–2018, multi-asset trend rules reduced drawdowns sharply (worst fall about −22% vs −61% for equal weight and −63% for 60/40) but did not add meaningful return over equal weight or 60/40 (8.1% a year vs 7.7% and 8.2%), and the advantage weakened under higher costs or a one-month signal lag. In 2019–2023, a 70/30 SPY/GLD mix (Sharpe 0.82, worst drop −25%) beat every commodity trial and is a sensible no-skill baseline.

**Study 1 (ETFs): 0 of 92 survived.** Some beat a simple equal-weight portfolio out of sample (2019–2023), but none by enough to rule out luck from testing 92 variants: the best Deflated Sharpe probability was 0.73, against 0.95 required. Nothing tested beat a low-cost diversified index portfolio once overfitting was accounted for. For a $100 account, saving $100 a month reaches $1,000 in 9 months; no strategy here was a faster or more reliable route.

**Study 2 (commodities): 0 of 26 survived.** Best Deflated Sharpe 0.43 at N = 118, against 0.95 required. See [Study 2: Commodities](#study-2-commodities) below.

**Study 3 (1927–2018): 0 of 16 validated.** Two multi-asset trend rules passed the primary era rule at 1x costs but failed every pre-registered robustness check. See [Study 3](#study-3-long-history-validation-19272018) below.

**GitHub survey:** of the 20 most-starred trading-strategy repos, 0 clearly show out-of-sample results, 0 show live results, and 2 show results with costs ([`reports/github_survey.md`](reports/github_survey.md)).

**Read the full write-up: [`reports/FINAL_REPORT.md`](reports/FINAL_REPORT.md)**

![Near-miss strategies vs benchmarks](reports/final_equity_curves.png)

## Newer studies (October and November 2026)
This page covers Studies 1 to 3 in detail. I kept testing after that, with the same approach: rules written down first, every result kept.

| Study | What I tested | Result |
|---|---|---|
| USD/JPY, V135 to V142 | 8 carry, momentum and yield-curve rules | [0 of 8 passed](reports/specialists/usdjpy/study1_kill_table.md), best Deflated Sharpe 0.37 |
| Study 5, V143 to V145 | 2 currency risk overlays and 1 month-end flow rule | [0 of 3 passed](reports/study5_kill_table.md) |
| Study 6, V146 | The turn-of-month effect in stocks | [Failed](reports/study6_kill_table.md), t = 1.84 against 3.0 required |

That makes 146 rules so far, and none I would trust with money. In October 2026 I also started a forward test with fictional money. It proves nothing yet.

## Why this project is set up the way it is
The goal was to answer the question honestly, not to produce a good-looking backtest. That meant:

| Practice | How it was applied |
|---|---|
| Pre-registration | The strategy list and parameter grids were frozen in `research_log.csv` before any backtest ran (V001–V092; Study 2: V093–V118; Study 3: V119–V134; each committed before its first run; older notes cite commit IDs from before a message clean-up, see [`COMMIT_IDS.md`](COMMIT_IDS.md)) |
| Clean data splits | In-sample 2006–2018 for tuning, validation 2019–2023 for selection, holdout 2024+ never opened or downloaded |
| Overfitting control | Walk-forward analysis, bootstrap confidence intervals, and the Deflated Sharpe Ratio with N = 92, then cumulative N = 118 and 134 |
| Mechanical decisions | 7 kill criteria agreed before results were seen; applied by script, none changed afterwards |
| Full logging | Every run, including every failure, is a row in `research_log.csv` (1,045 rows) |
| Tested code | More than 400 automated tests covering no lookahead, cost arithmetic, cash interest, adjusted prices, the risk-mode switch, the synthetic-leverage formula, the Monte Carlo, and FRED release lags |
| Honest reporting | Errors I made along the way are recorded in `PROGRESS.md` (e.g. a sanity-check claim corrected before review) |

## Repository map
| Path | Contents |
|---|---|
| [`reports/FINAL_REPORT.md`](reports/FINAL_REPORT.md) | Verdict, method, results, limitations, next steps |
| [`reports/kill_table.md`](reports/kill_table.md) | Pass/fail and reasons for all 92 trials |
| [`reports/phase5_validation.md`](reports/phase5_validation.md) | Full out-of-sample metrics, walk-forward, stress tests, heatmaps |
| [`reports/data_quality.md`](reports/data_quality.md) | Data validation and synthetic leveraged series |
| [`reports/INFORMATIONAL_phase7a_monte_carlo.md`](reports/INFORMATIONAL_phase7a_monte_carlo.md) | Odds of $100 → $1,000 (not validated, failed DSR) |
| [`research/LITERATURE_REVIEW.md`](research/LITERATURE_REVIEW.md), [`research/sources.csv`](research/sources.csv) | 49 sources that shaped the strategy list |
| [`reports/commodities_kill_table.md`](reports/commodities_kill_table.md), [`reports/commodities_phase5_validation.md`](reports/commodities_phase5_validation.md) | Study 2 kill table and validation |
| [`research/IDEA_POOL_COMMODITIES.md`](research/IDEA_POOL_COMMODITIES.md), [`research/sources_commodities.csv`](research/sources_commodities.csv) | Study 2: 153 graded sources, ranked ideas, $100 instrument feasibility |
| [`reports/data_quality_commodities.md`](reports/data_quality_commodities.md) | Study 2 data validation |
| [`reports/study3_longhist.md`](reports/study3_longhist.md), [`reports/data_quality_longhist.md`](reports/data_quality_longhist.md) | Study 3 results by era and data validation |
| [`reports/github_survey.md`](reports/github_survey.md) | Survey of the 20 most-starred trading-strategy repos |
| [`AUDIT.md`](AUDIT.md) | Security audit of a third-party trading repo (only one function reused, with MIT attribution) |
| `config.yaml` | Every parameter: instruments, dates, costs, taxes, risk modes, seed, frozen strategy list |
| `src/` | `data` (download, validation, synthetic leverage), `engine` (backtester), `strategies`, `metrics`, `validate` (walk-forward, bootstrap, DSR, Monte Carlo), `risk` |
| `tools/` | One runner per phase and the report generators |
| `tests/` | Unit tests (`pytest`) |
| `src/live_usdjpy/`, `deploy/` | Price monitoring and alerts for the USD/JPY forward test, fictional money only |
| `PROGRESS.md` | Phase-by-phase decision log |

## Reproduce
Python 3.10+ (built on 3.14.8).

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python -m pytest -q tests
```

To rebuild from scratch (downloads stop at 2023-12-31 while the holdout is locked):

```bash
.venv/bin/python -c "from src.data import download_all, build_clean; download_all(); build_clean()"
```

Then run in order: `tools/sanity_in_sample.py`, `tools/run_in_sample.py`, `tools/run_phase5.py`, `tools/make_phase5_report.py`, `tools/run_phase6.py`, `tools/run_info_phase7a.py`. Study 2: `tools/download_commodities.py`, then `.venv/bin/python -c "from src.commodities import build_clean; build_clean()"`, then `tools/run_commodities.py --phase 4`, `--phase 5`, `--phase 6`. Study 3: `tools/download_longhist.py` (after the curl downloads listed in its docstring), `tools/validate_longhist.py`, `tools/run_longhist.py`. Finally `tools/make_final_report.py`. The runners append to `research_log.csv`; the report generators don't.

`requirements.txt` pins the nine packages used (xlrd and openpyxl were added for Study 3); `requirements-lock.txt` pins all transitive dependencies. Downloaded data (`data/`) and intermediate results (`results/`) are not tracked. Download dates and SHA-256 hashes are in `data/raw/download_meta.json`.

## Study 2: Commodities
After Study 1, a research phase graded 153 sources on gold and commodity strategies (114 kept) and ranked the testable ideas. Five were chosen and **26 trials were frozen before any backtest**: momentum basket, volatility-scaled trend, dual momentum, a real-yield filter and a dollar-trend filter, on GLD/SLV/USO and their 2x versions UGL/AGQ/UCO. The engine, costs, data splits and kill criteria were the same as Study 1; the Deflated Sharpe test used the **cumulative N = 118**.

| Criterion (K1–K7) | K1 | K2 | K3 | K4 | K5 | K6 | K7 |
|---|---|---|---|---|---|---|---|
| Trials failing (of 26) | 20 | 26 | 0 | 13 | 18 | 6 | 0 |

| Validation 2019–2023 | Sharpe | CAGR | Max drawdown |
|---|---|---|---|
| Best commodity trial: V108 dual momentum, 6-month, 2x (DSR 0.43) | 0.63 | 23.7% | −66.9% |
| Same rule at 1x (V107) | 0.63 | 18.1% | −41.4% |
| **70/30 SPY/GLD, rebalanced monthly** | **0.82** | 14.4% | −25.2% |
| SPY | 0.72 | 15.8% | −33.7% |
| GLD buy-and-hold | 0.56 | 9.6% | −22.0% |

**Oil dependence.** The best results came from rotating into oil during its 2021–2022 rally: V107 held oil on 93% of 2021 and 66% of 2022 trading days, returned +71% and +43% in those years, then lost 28% in 2023.

**Study 2 limitations:** single data source (Yahoo Finance); USO changed structure in April 2020 (front-month to multi-month futures, 1-for-8 reverse split), so oil results are flagged; FRED signals used today's vintage (release lags modelled, revisions not); AGQ/UCO history before December 2008 is synthetic (validation used real prices only); the 2019–2023 validation window had already been seen for gold in Study 1.

## Study 3: Long-history validation (1927–2018)
No new ideas. The two near-miss families, P2 multi-asset trend (6/8/10/12 months) and S3 time-series momentum (3/6/12 months), were re-tested on monthly data: US stocks (Ken French), long Treasuries (built from FRED yields), commodity futures (AQR) and gold (World Bank, from 1971). **16 trials were frozen before any run; cumulative N = 134.** Costs per trade follow Hurst, Ooi & Pedersen (2017), higher in older eras (e.g. stocks 0.34%, commodities 0.58% before 1993). To pass, a rule had to beat its own buy-and-hold and 60/40 on Sharpe in at least 3 of 4 eras.

| 1927–2018 | Eras passed (1x / 2x / 3x costs / 1-month lag) | CAGR | Worst 10 years | Max drawdown |
|---|---|---|---|---|
| P2 trend, 6-month (V119) | 3 / 2 / 2 / 1 | 7.9% | +2.3%/yr | −20% |
| P2 trend, 12-month (V122) | 3 / 2 / 2 / 2 | 8.1% | +1.9%/yr | −22% |
| Equal weight (benchmark) | — | 7.7% | −1.6%/yr | −61% |
| 60/40 (benchmark) | — | 8.2% | +0.2%/yr | −63% |

**Verdict: not validated.** The passes were thin (0.02–0.05 Sharpe in 1950–79), their neighbouring settings failed, and both fell to 2 eras or fewer under higher costs or a one-month lag. The benefit is lower risk, not higher return. Details: [`reports/study3_longhist.md`](reports/study3_longhist.md); data checks: [`reports/data_quality_longhist.md`](reports/data_quality_longhist.md).

## Scope and rules
- End-of-day signals only; trades fill at the next open; long-only; leverage only through the listed ETFs.
- No orders were ever placed. The later USD/JPY monitoring code reads prices from a practice account and has no order code.
- Limitations: single data source (Yahoo Finance); synthetic leveraged history before 2008–2010; a 5-year validation window; and a 2019–2023 regime that favored US tech and punished long bonds. See section 5 of the final report, and Study 2 above.

## Credits
- **day-trader-skill** by Jake Schincariol (MIT License), https://github.com/Jakeschincariol/day-trader-skill. This project audited that repository (see [`AUDIT.md`](AUDIT.md)) and reused exactly one function: the Wilder RSI from `trader-scanner/scan.py` (commit `3d0f4ef`). It is used in `src/strategies.py:wilder_rsi`, with one change (a flat series returns 50). The original copyright and permission notice are in [`licenses/day-trader-skill-MIT.txt`](licenses/day-trader-skill-MIT.txt). Nothing else from that repository is installed, imported or redistributed.
- The research behind the strategy list is credited source by source in [`research/sources.csv`](research/sources.csv) and [`research/sources_commodities.csv`](research/sources_commodities.csv).
- Study 3 data: Kenneth R. French Data Library; AQR Capital Management datasets ("Commodities for the Long Run", "Time Series Momentum"); Robert J. Shiller's online data; World Bank Commodity Price Data (Pink Sheet); FRED, Federal Reserve Bank of St. Louis. No data files are redistributed in this repository; the download scripts fetch them.

## License
MIT. See [`LICENSE`](LICENSE). Tax rates in `config.yaml` are example defaults (12% federal, 2.75% Ohio); change them for your situation.

Not financial or tax advice.
