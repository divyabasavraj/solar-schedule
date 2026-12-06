# SolarSchedule

**What do forecast errors cost a 100 MW solar plant as India's grid rules tighten to 2031, and what's the cheapest way to cut that cost?** A day-ahead solar forecast for a plant at Pavagada, Karnataka, turned into ₹ answers for a CFO under CERC's Deviation Settlement Mechanism (DSM).

> **The answer.** With the free weather forecast, deviation losses are **₹316 lakh a year** under this year's rules. My forecasting model cuts that to **₹201 lakh (−36%)**. The same forecast quality gets more expensive every year as the rules tighten: by FY31-32 the free forecast would cost ₹607 lakh, against ₹356 lakh with my model (−41%). A paid forecasting agency is worth its fee only if it beats my model's error by about 11%. A battery used only to absorb deviations never pays back.

![Deviation losses grow every year the rules tighten](docs/figures/cost_to_2031.png)

## The decision

Every grid-connected solar plant must tell the grid a day ahead how much it will produce in each of the day's 96 fifteen-minute blocks. If actual output misses the schedule, the plant loses money. CERC's 2024 rules tighten in steps: the tolerance bands narrowed in April 2026, and the formula moves from measuring error against plant capacity to measuring it against the schedule itself, reaching 100% by April 2031.

| | |
|---|---|
| **Who decides** | CFO / Head of Asset Management of a company owning a 100 MW plant at Pavagada Solar Park |
| **What they decide** | 1) How to set the daily schedule. 2) Build forecasting in-house or pay a Qualified Coordinating Agency (QCA). 3) Whether a battery pays back. 4) How exposed the plant is to 2031. |
| **Options** | Schedule the median forecast or a higher/lower percentile · in-house model vs QCA at ₹/MW/month · no battery vs 5 / 10 / 20 MWh |
| **How we'll know it worked** | Live forecasts saved every day before the 09:00 IST deadline, then scored against what happened |

## Findings

All ₹ figures are lakh per year for the 100 MW plant at a contract rate of ₹2.82/kWh, tested out-of-sample on days the models never saw.

**1. Better forecasting is worth ₹115 lakh a year now, and ₹251 lakh a year by 2031.**

| Forecast | FY26-27 | FY28-29 | FY31-32 |
|---|--:|--:|--:|
| Persistence (tomorrow = today) | 507 | 547 | 713 |
| Free weather forecast → plant model | 316 | 365 | 607 |
| **My gradient-boosted model + optimiser** | **201** | **231** | **356** |

**2. Scheduling the median forecast is nearly as good as anything cleverer.** I built an optimiser that picks a different percentile per season. It saves only ₹1–10 lakh a year over simply scheduling the median.

**3. Cloudy monsoon days drive the loss, not small early-morning schedules.** I expected losses to move to low-output blocks as the rules tighten, because the same MWh error becomes a bigger percentage of a small schedule. The data said no. Blocks scheduled below 20 MW carry 0.6% of the loss now and 6.3% at the 2031 rules. About 60% of the loss falls in the monsoon, and midday still costs the most.

![Share of annual loss by hour of day](docs/figures/where_money_goes.png)

**4. Build vs buy:** at ₹3,870/MW/month (the only public per-MW QCA price, from a 2021 Gujarat tender), an agency must cut my model's error by **11%** to pay for itself. That bar falls slightly, to 9%, by 2031.

**5. A battery for deviations alone doesn't pay back.** A 10 MWh battery avoids ₹22–37 lakh a year but costs ₹89–126 lakh a year to lease at current tender prices. Storage would need to get about 60% cheaper, or the battery would need a second income such as energy arbitrage.

**6. Pooling with a neighbouring plant saves at most 9%,** because the two plants' forecast errors are highly correlated (0.83).

**7. If the court challenge succeeds, none of this matters.** Under the older 2014 rules the loss would be ₹14 lakh a year. The rules are under challenge in the Delhi and Karnataka High Courts, so the regime is a setting in the code, not an assumption.

Full tables for all seven analyses: [`docs/ANALYSIS.md`](docs/ANALYSIS.md).

## How it works

```mermaid
flowchart LR
    rules["CERC rules<br/>(read from the notified text)"] --> loss[₹ loss calculator<br/>slab-wise, per block]
    om([Open-Meteo weather<br/>ECMWF, GFS, ICON]) --> plant["pvlib plant model<br/>calibrated on real plant data"]
    om --> gbm["Quantile gradient-boosted trees<br/>P10 to P90"]
    plant --> gbm
    gbm --> opt[Schedule optimiser<br/>picks a percentile]
    opt --> loss
    loss --> dec([7 decision analyses<br/>FY26-27 to FY31-32])
```

1. **The rules, from source.** I read CERC's notified regulations and orders directly ([`docs/RULES.md`](docs/RULES.md), PDFs in `docs/sources/`). This caught a press report quoting the draft path instead of the final one. The loss calculator is tested against hand-worked examples for every band, side and year.
2. **Plant model.** A `pvlib` model calibrated on a real Indian solar plant's data from Kaggle: 1.8% mean error out-of-sample.
3. **Forecast ladder.** Four models, each tested walk-forward over 839 days (Jul 2024 – Oct 2026), refitting monthly on only what was known before each day's deadline:

   | Model | Error (MAE, % of capacity) |
   |---|--:|
   | Persistence | 8.6 |
   | Clear-sky × cloud cover | 9.4 |
   | Weather forecast → plant model (best of 3) | 7.4 |
   | **Gradient-boosted quantile model** | **5.8** |

   Details, seasonal errors, calibration and SHAP: [`docs/BACKTEST.md`](docs/BACKTEST.md).
4. **Live.** A GitHub Actions job saves the next day's forecast before the 09:00 IST deadline every day. It has run daily since 22 October (`data/live/`). It tries from 01:17 IST because GitHub delays scheduled runs by hours.

## Status

Milestones 1–5 are done: rules and loss calculator, data, plant model, forecast backtest and all seven decision analyses. Still to do: scoring the live forecasts against actual output, a weekly report, the one-page decision memo and a dashboard.

## Limitations

- **Plant output at Pavagada is modelled, not metered.** The Kaggle plants are real but cover only 34 days, and their location is unknown.
- **The weather data is not on-site measurement.** Real plants use their own sensors and satellite nowcasts, so their forecasts could beat mine.
- **The rules are in court and still being amended.** Every regime is a setting, with the 2014 rules as a sensitivity case.
- **The battery model is simple:** no degradation, a fixed 88% round-trip efficiency, and no other income.
- **QCA fees vary.** Build vs buy is a break-even price, not a quote.
- **The contract rate is a parameter.** Loss scales linearly with it; ₹4.79/kWh is shown as a sensitivity case.

## AI use, checked

AI sped up the work, and code and primary sources checked it. [`docs/AI_LOG.md`](docs/AI_LOG.md) lists every AI mistake that was caught and how. For example, an AI summary said "under-producing is penalised more, so always under-promise". Reading Regulation 8(4) showed the ₹ loss is symmetric. The loss calculator's tests were mutation-checked: changing one rate breaks 14 tests.

## Run it

```bash
uv sync
uv run pytest
uv run python scripts/backfill.py      # Open-Meteo history
uv run python scripts/get_kaggle.py    # needs a Kaggle token
uv run python scripts/quality.py       # DuckDB views + docs/DATA_QUALITY.md
uv run python scripts/plant_model.py   # calibrate the plant model
uv run python scripts/backtest.py      # walk-forward backtest -> docs/BACKTEST.md
uv run python scripts/analysis.py      # decision analyses -> docs/ANALYSIS.md + charts
```

**More:** [plan and scope](PLAN.md) · [data sources](docs/DATA.md) · [data quality](docs/DATA_QUALITY.md) · [project log](docs/PROJECT_LOG.md)

Stack: Python 3.12 · pvlib · scikit-learn (HistGradientBoosting) · SHAP · DuckDB · pandas · GitHub Actions · ₹0 budget.

Weather data by [Open-Meteo.com](https://open-meteo.com/) (CC BY 4.0).
