<p align="center">
  <img src=".github/readme/banner.svg" width="100%" alt="Broadcom (AVGO). Equity research initiation: DCF, sum of the parts, comparables and Monte Carlo behind a BUY with a $475 twelve-month target. NYU MSFE team project, April 2026.">
</p>

<p align="center">
  <img src="https://img.shields.io/static/v1?label=rating&message=BUY&color=BF8A24&labelColor=0B0A11&style=flat-square" alt="Rating: BUY">
  <img src="https://img.shields.io/static/v1?label=12M%20target&message=%24475&color=2A2140&labelColor=0B0A11&style=flat-square" alt="12-month target $475">
  <img src="https://img.shields.io/static/v1?label=course&message=FRE-GY%206273&color=2A2140&labelColor=0B0A11&style=flat-square" alt="Course FRE-GY 6273">
  <img src="https://img.shields.io/static/v1?label=model&message=10%20sheets&color=2A2140&labelColor=0B0A11&style=flat-square" alt="10-sheet Excel model">
  <img src="https://img.shields.io/static/v1?label=report&message=LaTeX%20PDF&color=2A2140&labelColor=0B0A11&style=flat-square" alt="LaTeX PDF report">
</p>

<p align="center">
  <b><a href="report/AVGO_Equity_Research_Report.pdf">Report (PDF)</a></b> ·
  <a href="presentation/AVGO%20PPT.pdf">Presentation</a> ·
  <a href="output/AVGO_Financial_Model.xlsx">Excel model</a> ·
  <a href="#how-to-run">Rebuild</a>
</p>

**Initiating at BUY, 12-month price target $475, +18.8% against the $399.83 close on 29 April 2026.**

Washington Square Research Partners (NYU MSFE): Tanishk Yadav, Martin Baretto, Ramana Sriram. Report dated 29 April 2026.

A full equity research initiation on Broadcom Inc. (NASDAQ: AVGO), built for FRE-GY 6273 Corporate Valuation at NYU. The package: a tearsheet-style PDF report, a 10-sheet Excel model with 258 live formulas, a Python valuation engine (DCF, sum of the parts, comparables, Monte Carlo), 12 figures and the market-data CSVs behind them.

## Valuation

Six methods, one football field. US dollars per share.

| Method | Low | Mid | High |
|:---|---:|---:|---:|
| DCF (5-year FCFF, Gordon terminal value) | $402 | $436 | $474 |
| Sum of the parts (FY27E EV/EBITDA) | $321 | $401 | $482 |
| Comparables, forward P/E | $339 | $414 | $490 |
| Comparables, EV/EBITDA | $316 | $409 | $503 |
| Monte Carlo (P25, median, P75) | $378 | $456 | $544 |
| Street, last 30 days | $430 | $469 | $500 |
| **12-month price target** | | **$475** | |

<table>
  <tr>
    <td width="50%"><img src="figures/fig4_football_field.png" alt="Football field of implied prices per share by method, with spot at $399.83"></td>
    <td width="50%"><img src="figures/fig5_monte_carlo.png" alt="Histogram of 10,000 simulated intrinsic prices, median $456"></td>
  </tr>
  <tr>
    <td><sub>Implied price per share by method; the vertical line is spot, $399.83.</sub></td>
    <td><sub>10,000 simulated intrinsic prices. Median $456, mean $471, P(intrinsic above spot) 68.3%.</sub></td>
  </tr>
</table>

**Monte Carlo.** 10,000 paths; FY27 AI revenue drawn from N($125B, $25B), centered on the Street midpoint. The mean intrinsic value is $471, the median $456, and 68.3% of paths land above spot.

**Discount rate.** WACC 9.5%: risk-free 4.31% (10-year Treasury, 29 April 2026), equity risk premium 5.0%, levered beta 1.20 (Bloomberg two-year weekly), cost of debt 5.0%, tax 18%, debt weight 15%. The DCF uses a 3.0% perpetuity growth rate.

## How it was built

<p align="center"><img src=".github/readme/pipeline.svg" width="100%" alt="Pipeline: data from yfinance, the valuation engine, twelve figures, the Excel model, the LaTeX report."></p>

## How to run

Needs Python 3.10 or later (tested on 3.12), a LaTeX distribution with `pdflatex`, and optionally `make`.

```bash
pip install -r requirements.txt     # pandas, numpy, yfinance, matplotlib, seaborn, openpyxl, scipy

python scripts/01_data_fetch.py     # optional: refresh market data from yfinance
python scripts/02_valuation.py      # DCF, SOTP, comparables, Monte Carlo; writes CSVs and summary.json
python scripts/03_figures.py        # the 12 figures
cp figures/*.png report/            # LaTeX expects them next to the .tex
python scripts/04_excel_model.py    # the Excel model

cd report
pdflatex AVGO_Equity_Research_Report.tex
pdflatex AVGO_Equity_Research_Report.tex   # second pass for cross-references
```

Or with the Makefile:

```bash
make data        # refresh data (slow, calls yfinance)
make valuation
make figures     # also copies the PNGs to report/
make excel
make report      # pdflatex twice
make all         # valuation through report, skipping the data fetch
make clean       # remove generated outputs
```

The scripts locate the project root from their own path, so the folder can live anywhere.

<details>
<summary><b>Repository layout</b></summary>

```
AVGO/
├── data/              raw market data from yfinance: prices, peers, statements, betas, risk-free rate
├── scripts/           01_data_fetch, 02_valuation, 03_figures, 04_excel_model (run in order)
├── output/            AVGO_Financial_Model.xlsx, projection, sensitivity, sotp, football_field,
│                      mc_distribution CSVs and summary.json
├── figures/           fig1_price_chart through fig12_analyst_pts
├── report/            the LaTeX source, the compiled PDF and copies of the figures
├── presentation/      the class deck (PPTX and PDF)
├── resources/         drop analyst PDFs here (not read by the scripts)
├── Makefile
└── requirements.txt
```

</details>

<details>
<summary><b>Replacing the placeholder cover images</b></summary>

The cover uses two files in `report/`:

- `broadcom_logo.png`: a placeholder, reserved but not yet placed on the cover.
- `team_photo.png`: a placeholder banner (1800 × 400 px) at the bottom of the cover.

Drop replacements at the same paths, keep the team photo near a 4.5 : 1 aspect ratio so the cover does not shift, and compile twice.

</details>

<details>
<summary><b>Sources</b></summary>

- Broadcom Inc. Q1 FY2026 8-K (4 March 2026); Broadcom 10-K FY2025
- JPMorgan Equity Research (H. Sur, 5 March 2026 and 25 January 2026)
- Mizuho Securities (V. Rakesh, 4 March 2026)
- UBS Equities (T. Arcuri, 5 March 2026)
- Wells Fargo Securities (A. Rakers, 4 March 2026)
- Deutsche Bank Research (R. Seymore, 4 March 2026)
- Barclays Research (T. O'Malley, 5 March 2026)
- Bloomberg equity tearsheet (12 March 2026), as a layout reference
- Yahoo Finance via `yfinance`
- Damodaran, NYU Stern (2025 implied equity risk premium)

</details>

## Disclaimer

A **student-prepared educational exercise** by NYU MSFE students, shared publicly as coursework. It is **not investment advice** and **not a recommendation to transact in AVGO securities**. Data as of 29 April 2026.

<br>

<p align="center"><sub>Tanishk Yadav · MS Financial Engineering, New York University · <a href="https://www.tanishkyadav.me">tanishkyadav.me</a></sub></p>
