# EU Freight Rate Risk Monitor

[![analysis](https://github.com/khareparag/freight-rate-risk-monitor/actions/workflows/analysis.yml/badge.svg?branch=main)](https://github.com/khareparag/freight-rate-risk-monitor/actions/workflows/analysis.yml)

Air vs road freight rate risk, quantified for procurement decisions.

Air rates run about 1.6x road's volatility inside a 7.0% annual band with a hard Q2 peak.
Built on open Eurostat and INSEE data, six EU markets, every chart backed by a statistical
test. The result is a set of contracting rules: fix, tender or ride spot.

**Last refreshed: 28 December 2026.** Air data runs to 2026-Q3. Eurostat road data still ends
in 2023-Q4 (France 2024-Q1), so the air versus road comparison window is unchanged.
[Open the live monitor](https://khareparag.github.io/freight-rate-risk-monitor/).

## Who this is for
- Freight category managers: when to tender and how wide to budget - dedicated edition: [freight-tender-timing](https://github.com/khareparag/freight-tender-timing).
- Pricing and tender teams: volatility, the Q2 peak, the trough-lock edge - dedicated edition: [freight-pricing-volatility](https://github.com/khareparag/freight-pricing-volatility).
- Forward Deployed Engineers: the same study set in motion - [freight-rate-stream](https://github.com/khareparag/freight-rate-stream).

This repo stays the canonical home of the analysis. The editions present it per audience and sync from here.

## The decision
Air and road freight carry different rate risk, so they should be contracted and budgeted
differently. Index-link or shorten air agreements and tender them into the Q4-Q1 trough.
Hold road on longer fixed terms. Budget air as a band, not a point.

## The evidence (three numbers)
1. Air rate volatility is about 1.6x road's (CV 0.153 vs 0.094) on six EU markets,
   2005 to 2024. The monitor's CV ratio gauge reads 1.62. The variance gap is statistically significant (Levene p below 1e-14) and
   survives removing the pandemic years: ratio 1.35 excluding 2020-2022, 1.41 pre-COVID.
2. In a typical year air moves inside a 7.0% band, road 2.6%. On 10 million euro of air
   spend the band is about 703,000 euro of rate movement a buyer plans for or explains later.
3. Air peaks in Q2, climbing about 3.2% into the spring quarter. Backtested across 85
   market-years: locking air at trough-season levels beat peak-season locks in 75% of
   years, average edge 1.8%, Germany 8 of 9 years. Out of sample, the Q2 climb repeated
   in 10 of 12 market-years in 2024-2025, and in 5 of 6 markets in 2026 (France slipped 0.2%
   on provisional data).

The rule is not uniform, and this is the point. In Poland road is the volatile mode
(CV 0.167 vs air 0.120). In France the timing rule fails (44% hit rate on a freight-only
series). Segment by market, validate per lane, then contract.

**Definitions.** The figures above use the population standard deviation for CV, and a band
averaged per market first, incomplete years included. The unrounded CV ratio is 1.627.
`results/results_6.json` also carries a second set: sample standard deviation (0.155 vs 0.095)
and a band pooled over complete market-years (6.7% vs 2.8%). Both give the same conclusion.

![CV by market](figures/fig4_cv_ranking.png)

## The monitor
A ten-sheet Power BI Rate Risk Monitor: a plain-language verdict, market ranking,
history, tender timing, a cost sheet, a shock register, per-market drill-through,
method and actions.

Open it live, no sign-in needed: https://app.powerbi.com/view?r=eyJrIjoiMjMxOTdkMjEtOTRiYi00MjJlLTgzNWQtNDQxNGQ4NDlmZDU5IiwidCI6IjYzNWM3N2Y5LTkxM2ItNDU5YS1hMmU5LWEzYTY3ZDFkNTIxMiJ9&pageName=ReportSectiond6382b440339abaec5beae51

Power BI Desktop file: [dashboard/Rate_Risk_Monitor.pbix](dashboard/Rate_Risk_Monitor.pbix).
Full write-up: [dashboard/Freight_Rate_Risk_Monitor_Report.pdf](dashboard/Freight_Rate_Risk_Monitor_Report.pdf).
Presentation: [dashboard/Freight_Rate_Risk_Monitor_Presentation.pdf](dashboard/Freight_Rate_Risk_Monitor_Presentation.pdf).

Live interactive monitor: https://khareparag.github.io/freight-rate-risk-monitor/
Earlier five-page cut: [dashboard/Report_2_Dashboard.pdf](dashboard/Report_2_Dashboard.pdf).
Interactive source: [dashboard/Report_2_Dashboard.html](dashboard/Report_2_Dashboard.html).
The Power BI file, report and presentation were not rebuilt in the December 2026 refresh. That
refresh covers the data, the results files and figure 14.

Streaming extension: [freight-rate-stream](https://github.com/khareparag/freight-rate-stream)
rebuilds this study as an event-driven pipeline: Kafka topics, rolling z-score scoring in
motion, bi-directional HMAC-signed webhooks.

## Related live benchmarks
The same maintainer runs two separate live contract rate benchmarks. They are independent
products with their own data, not part of this repo.
- Air freight: https://air.rfq.ch/ - its [tender-timing page](https://air.rfq.ch/tender-timing) cites this study.
- Road freight: https://road.rfq.ch/

## Method
Two official producer price index series (Eurostat SPPI H51 air, H49.4 road), INSEE CPF
51.21 for French air. Cleaning and alignment on overlapping windows per market, z-score
standardisation, coefficient of variation and rolling volatility, Levene variance test,
seasonal decomposition, Kruskal-Wallis quarter tests, per-year tender-timing backtest,
out-of-sample check on the post-window air tail. Each visual carries its test.

## How this maps to industry tools
The demo runs on open data so anyone reproduces it end to end. Inside a company the same
pipeline points at the rate feeds buyers already use (TAC or BAI air indices, Xeneta, Ti or
Upply road benchmarks, or the firm's own rate cards) and the monitor becomes lane-level.
It is built from practice: I have run freight tenders daily through Transporeon,
TiContract, Keelvar, Coupa, SAP, Freightos, Alpega TMS, SHIPSTA, Cargoclix and TenderEasy
among others, and configured tender scoring logic on the platform side. The monitor is
the rate-risk layer those workflows are missing.

## Data and limits
Open data, no API key, no paywall. The air index (NACE H51) includes passenger transport,
a broad proxy. French air comes from INSEE (CPF 51.21, freight only), a purer but spikier
definition, stated wherever France appears. Road has no EU aggregate, so the comparison is
member-state level. Figures are index tendencies, not one firm's realised savings.
Sources and re-download steps: [data/DATA_SOURCES.md](data/DATA_SOURCES.md).

## Reproduce it
```
pip install -r requirements.txt
python code/analysis_fr.py        # six-state pipeline, writes results_6.json
python code/analysis_upgrades.py  # backtest, robustness, out-of-sample (stops if the baseline differs)
python code/check_results.py      # README figures and committed results still hold
```
The inputs are stored in data/, so this runs offline. To pull newer quarters first, run
`python code/fetch_data.py`. GitHub Actions runs the same three scripts on every push.

code/Report_1_Analysis.ipynb is the original executed notebook, kept as a record. Its input
paths are local to the machine it ran on, so use the scripts to reproduce. results/ holds the
machine-readable outputs.

## Use, cite, contribute
- **Who should use it:** freight buyers, pricing teams and analysts who need an open, tested
  baseline for air and road rate risk in Europe.
- **Cite it:** Khare, P. (2026). *EU Freight Rate Risk Monitor*.
  https://github.com/khareparag/freight-rate-risk-monitor. Please also credit Eurostat and INSEE.
- **Report a data issue or contribute:** open an
  [issue](https://github.com/khareparag/freight-rate-risk-monitor/issues) or read
  [CONTRIBUTING.md](CONTRIBUTING.md).
- **Licence:** code and documentation are MIT. The data under data/ stays subject to the
  Eurostat and INSEE reuse terms, see [data/DATA_SOURCES.md](data/DATA_SOURCES.md).

Maintained by Parag Khare: [LinkedIn](https://www.linkedin.com/in/khareparag/), [rfq.ch](https://rfq.ch/).
