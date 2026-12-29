# Beverage Distribution — Vendor & Stock Performance Analytics

End-to-end commercial analytics project on a drinks business with about 80 stores, following the bottle from vendor to shelf: vendor performance, stock, profit leakage and revenue concentration. It combines SQL Server, Excel, Power BI, out-of-sample forecasting, machine learning, a scheduled monthly management pack and a GenAI insight layer.

## Key Results

**What to act on**

- **Buying, not pricing, is the problem.** 2,127 SKUs (20.3%) show a loss of $4.35M. **$4.10M (94%) of it comes from buying more bottles than were sold**; only $0.25M comes from selling below cost. The answer is to order less, not to drop 2,127 products
- **$15.6M of stock was bought in 2024 and not sold in 2024, and 620 SKUs hold 60% of it ($9.4M).** Avoiding half of that would free about **$4.7M of cash, once** (base case; the half is an assumption)
- **$5.99M controllable leakage** (1.3% of revenue): $4.10M cash tied up in overbought stock, $1.64M freight, $0.25M sold below cost. A further $18.97M is excise tax, which management cannot influence. Martignetti ($0.87M) and Ultra Beverage ($0.81M) account for 28% of the controllable part

**The size and shape of the business**

- **$450.9M revenue** across **10,495 SKUs** and **125 vendors** after outlier exclusion (all rows: $451.6M, 10,692 SKU rows, 126 vendors)
- **Gross margin 28.6%** on sales minus purchases ($129.1M), or **30.7%** on sales minus the cost of the bottles actually sold ($138.3M). The $9.2M between them is stock that grew during the year (see [How to read three measures](#how-to-read-three-measures))
- **24.2% margin after product, freight and excise ($109.1M).** Store wages, rent, interest and tax are not in the data, so this is not a net profit margin
- **Pareto concentration:** 17 of 126 vendors (13.5%) bring 79.8% of revenue ($360.4M); the 91-vendor tail brings 5%
- **Top 10 vendors = 65.0% of revenue**; Diageo alone accounts for 15.2%, a notable concentration risk
- **Slow stock:** 1,280 SKUs (12.2%) sold less than half of what was bought, with $3.3M at cost

**Models**

- **Demand forecast, tested out of sample:** one-month-ahead error is **15–19% MAPE** at SKU level, and the best simple method beats a naive forecast by only about 2 points on one year of history (see [Forecast Accuracy](#forecast-accuracy)). The Excel ETS figure of 9.84% is an in-sample fit and is not used as an accuracy claim
- **Segmentation, re-checked:** K-Means put 7,770 SKUs into three tiers. The best-looking tier showed a 65% margin, but it was selling old stock. Costed per bottle sold, all three tiers earn 29–32% (see [A finding I withdrew](#a-finding-i-withdrew))
- **Random Forest on loss-making SKUs:** 95% accuracy, 0.86 F1 (after resolving data leakage from profit-margin features). Purchase quantity is the top predictor. Part of that is by definition, because the loss is measured as sales minus purchases, so it supports the overbuying finding rather than proving a cause

## How to read three measures

The data has purchases and sales for 2024, but no opening or closing stock count. Three measures need care because of that:

| Name in the SQL and dashboards | What it measures | What it is not |
|---|---|---|
| `GrossProfit` | Sales minus **purchases** of the year | Sales minus the cost of the goods sold. A product bought in bulk looks worse than it is, and one selling old stock looks better |
| `StockTurnover` | Bottles sold ÷ bottles bought (sell-through) | Inventory turnover, which needs average stock |
| `Dead Stock Risk` | Sold fewer bottles than were bought in 2024 | Dead stock. 6,334 SKUs (60.4%) carry this label, but they bring 73.8% of revenue and include 78 of the 100 best sellers |

The dashboards and screenshots still use the original labels. "Net margin" there means the margin after product, freight and excise.

### A finding I withdrew

The segmentation first suggested a premium tier with a 65% margin that "turns stock twice as fast". Checking what the ratio divides showed that these products sold far more bottles than were bought in 2024, so the cost of the older bottles was missing. This query compares both margins:

```sql
SELECT CASE WHEN StockTurnover > 1.5 THEN 'Sold far more than bought'
            ELSE 'The rest' END                                   AS ProductGroup,
       COUNT(*)                                                   AS Products,
       SUM(GrossProfit) * 100.0 / SUM(TotalSalesDollars)          AS MarginOnPurchases,
       (SUM(TotalSalesDollars) - SUM(TotalSalesQuantity * PurchasePrice))
           * 100.0 / SUM(TotalSalesDollars)                       AS MarginPerBottleSold
FROM   dbo.vw_PortfolioHealth
WHERE  GrossProfit > 0 AND TotalSalesQuantity > 0 AND StockTurnover <= 3
GROUP  BY CASE WHEN StockTurnover > 1.5 THEN 'Sold far more than bought'
               ELSE 'The rest' END;
```

| Product group | SKUs | Margin on purchases | Margin per bottle sold |
|---|---|---|---|
| Sold far more than bought | 718 | 63.0% | **29.7%** |
| The rest | 7,052 | 29.6% | **31.0%** |

The advantage disappears once every sold bottle carries its cost. The Pareto, forecast and overbuying results are unaffected.

## SQL Architecture

Built on SQL Server Express (`Vendor_sales` database) in four layers:

1. **Raw:** `dbo.vendor_sales_summary` holds 10,692 SKU-level rows
2. **Vendor standardisation:** `vw_VendorSalesBase` gives each vendor number one canonical name. Every analytical view reads from this base
3. **Cleaned base:** `vw_PortfolioHealth` excludes extreme outliers (StockTurnover > 10, that is, more than ten bottles sold for each one bought), leaving 10,495 SKUs. It adds markup %, freight and excise burden %, margin after excise, and four classifications (HealthStatus, MarginCategory, TurnoverCategory, VolumeCategory). `vw_CleanAnalysis` provides a stricter subset of profitable SKUs with valid pricing
4. **Analytical views**, each answering one business question:

| View | Purpose | Feeds |
|---|---|---|
| `vw_VendorRevenueSummary` | Revenue, gross profit, blended margin and revenue share by vendor | GenAI insight tool |
| `vw_VendorTiering` | Revenue tiers via NTILE quartiles (Premium / Core / Standard / Tail) | Power BI: revenue-tier filter, Commercial Deep Dive |
| `vw_ParetoAnalysis` | Cumulative revenue %, 80/15/5 Pareto bands, critical-vendor flag | Power BI: Executive Summary, Commercial Deep Dive, Pareto-band filter; Excel Executive Summary |
| `vw_ProfitLeakage` | Excise, freight and loss-making leakage per vendor, split into controllable vs non-controllable, with severity rating | Power BI: Risk Dashboard, Commercial Deep Dive, Vendor Detail; Excel Risk tab; GenAI insight tool |
| `vw_LossMakingAnalysis` | SKUs that are loss-making, below 20% margin, or bought faster than they sold | Ad hoc analysis |
| `vw_LogisticsCostSummary` | Purchase cost, freight and excise as % of revenue, margin after these three costs | Power BI: Commercial Deep Dive KPIs |
| `vw_FullCostAnalysis` | Margin after product, freight and excise, benchmarked against the average of vendors with revenue ≥ $10K | Ad hoc analysis |
| `vw_VendorRankings` | DENSE_RANK on revenue, blended margin and sell-through with a composite score, flagging revenue-vs-margin misalignment | Ad hoc analysis |
| `vw_PricingAnalysis` | Markup vs gross margin, within-vendor markup ranking (DENSE_RANK, LAG) to surface pricing inconsistency | Ad hoc analysis |

**Portfolio health breakdown** (from `vw_PortfolioHealth`): Healthy 4,112 SKUs · Profitable but Slow 3,181 · Loss Making 2,127 · At Risk 1,048 · Selling but Thin Margin 27

The script ends with a set of data checks (for example, confirming that gross profit equals sales minus purchases, and that freight is one value per vendor), each with its expected result.

### Key data decisions

- **Vendor names standardised by vendor number.** Two vendors appear under two names each (Southern Wine & Spirits NE / Southern Glazers W&S of NE, and Vineyard Brands Inc / LLC). Freight is recorded per vendor number, so analysing by name would count their freight twice and create false freight burdens of 47% and 140%.
- **Freight is taken once per vendor (MAX, not SUM).** Freight repeats on every SKU row for a vendor; summing it would inflate Martignetti's freight from $145K to $201M.
- **Margins are blended from totals** (total gross profit ÷ total revenue) rather than simple averages of SKU margins, which extreme SKUs distort. Martignetti's simple-average margin is -37.1%, but its blended margin is **+32.0%** on $13.1M gross profit. Margin rankings use blended margin.
- **Micro-vendors excluded from margin averages, benchmarks and rankings:** 21 vendors under $10K revenue, leaving 105.
- **Two data bases, stated explicitly.** Portfolio health metrics use the outlier-cleaned base (StockTurnover ≤ 10). Vendor-level views use all rows, because these outliers are a stock-data issue, not a revenue issue.
- **Leakage is split into controllable and non-controllable.** Total leakage = excise + freight + losses on loss-making SKUs. Excise is a statutory tax, so it is reported as non-controllable. Unsold stock is reported separately and never added to leakage.
- **Risk classifications are independent:** loss-making, bought-more-than-sold and profitable-but-slow overlap, so they are not summed.

## Note on Data

The raw dataset was purchased via Topmate and is not redistributed here, out of respect for the original creator. It describes a drinks retail chain (one product is sold in up to 79 stores in a month) and most likely comes from a teaching case. The vendor names are real companies, but the figures should be read as an exercise in method, not as facts about them. All analysis, SQL, notebooks, dashboards and results in this repo are my own work built on that dataset. The schema covers SKU-level sales, purchase, excise and freight data for ~10,700 SKU rows across 126 vendors; the view definitions in `SQL Analysis/` document the full pipeline for reproduction against a similarly structured dataset.

## Tools Used

- **SQL Server:** layered view architecture, CTEs, window functions (NTILE, DENSE_RANK, LAG, running SUM OVER), NULLIF/COALESCE data-quality guards, built-in validation checks
- **Python** (pandas, scikit-learn, statsmodels): exploratory analysis, vendor segmentation (clustering), Random Forest classification and an out-of-sample forecast backtest
- **Excel:** interactive workbook including a demand forecast (moving averages and ETS) with seasonal index and accuracy tracker, plus Executive Summary, Vendor Analysis, Risk Dashboard, Pricing and Ad Hoc Analysis sheets. Dashboards report blended margins (gross profit ÷ revenue) and separate controllable leakage from non-controllable excise
- **Power BI:** 4-page interactive report (Executive Summary, Commercial Deep Dive, Risk Dashboard, Vendor Detail drillthrough) on a star-schema model with DAX measures, version-controlled as a Power BI Project (PBIP)
- **Anthropic Claude API:** writes the commercial insight summary and the monthly memo from figures already calculated in SQL and Python

## Power BI Report

**Data model: star schema.** `Vendor_Revenue` (one row per vendor, 126 vendors) is the vendor dimension. Every other table, from SKU-level facts (`vw_PortfolioHealth`, 10,495 SKUs) to vendor-level views (`vw_ProfitLeakage`, `vw_LogisticsCostSummary`, Pareto and tiering), relates to it **many-to-one with single-direction filtering**. Vendor attributes used for slicing (revenue tier, Pareto band, leakage severity) live on the dimension, so one filter flows to every fact without bi-directional relationships.

**Pages**

| Page | Question it answers | Highlights |
|---|---|---|
| Executive Summary | How is the portfolio performing? | Revenue, gross profit, blended margin, vendors, top-10 share; top 15 vendors coloured by margin health; margin mix; Pareto bands |
| Commercial Deep Dive | Which vendors drive revenue and margin? | Freight, excise, average margin after freight and excise, leakage %; Pareto curve; controllable vs excise leakage by tier; revenue vs margin scatter; vendor scorecard |
| Risk Dashboard | Where is profit leaking and which stock is at risk? | Total and controllable leakage, loss-making rate, share of SKUs bought faster than sold (labelled "dead stock"); top 10 vendors by controllable leakage; SKU health; severity; loss-making products |
| Vendor Detail (drillthrough) | What does one vendor look like? | Rank, tier, band and severity; revenue share, margins, controllable leakage; health mix; SKUs needing action |

**Interactivity:** left navigation rail, slicers synced across pages (vendor, revenue tier, Pareto band), a Clear filters button, drillthrough to Vendor Detail by right-click or the *Open vendor detail* button, cross-filtering, tooltips, and rule-based colour (margin and severity thresholds defined as DAX measures).

**Stored as a Power BI Project (PBIP).** The model is saved as TMDL and the report as PBIR text files, so every measure, relationship and visual change is reviewable in Git. The imported data cache is excluded by `.gitignore`, so the purchased dataset never enters the repository. Open `Power BI/Vendor Analytics.pbip` in Power BI Desktop and refresh against SQL Server to load data.

## Dashboards

**Power BI — Executive Summary**
![Power BI Executive Summary](Screenshots/PowerBI_Executive_Summary.png)

**Power BI — Commercial Deep Dive**
![Power BI Commercial Deep Dive](Screenshots/PowerBI_Commercial_Deep_Dive.png)

**Power BI — Risk Dashboard**
![Power BI Risk Dashboard](Screenshots/PowerBI_Risk_Dashboard.png)

**Power BI — Vendor Detail (drillthrough, Martignetti)**
![Power BI Vendor Detail](Screenshots/PowerBI_Vendor_Detail.png)


**Excel — Executive Summary**
![Excel Executive Summary](Screenshots/Executive_Summary_Excel.png)

**Excel — Vendor Analysis**
![Excel Vendor Analysis](Screenshots/Vendor_Analysis_Excel.png)

**Excel — Risk Dashboard**
![Excel Risk Dashboard](Screenshots/Risk_Dashboard_Excel.png)

**Excel — Pricing and Margin Analysis**
![Excel Pricing and Margin Analysis](Screenshots/Pricing_Excel.png)

**Excel — Demand Forecast** (best out-of-sample method is the 6-month moving average; the ETS figures are an in-sample fit, see [Forecast Accuracy](#forecast-accuracy))
![Excel Demand Forecast](Screenshots/Demand_Forecast_Excel.png)

**Excel — 2025 Forecast Table and 2024 Fit by Month**
![Excel Forecast Detail](Screenshots/Forecast_Detail_Excel.png)

## Forecast Accuracy

The Excel forecast tab fits `FORECAST.ETS` with a 12-month season, but the data covers only one year (Jan–Dec 2024). One cycle is not enough to estimate seasonality, so Excel sets the seasonal weight to about zero and the projection becomes a straight trend line (the 2025 total is +60% on 2024 only because the trend is extrapolated). Its 9.84% MAPE is also measured on the same months the model was fitted to.

`forecast_backtest.py` measures accuracy properly: each forecast uses only the months before it.

| Series | Best method | Rolling one-month-ahead MAPE (Jul–Dec) | Naive forecast |
|---|---|---|---|
| Jack Daniels No 7 Black (flagship SKU) | 6-month moving average | 15.7% | 17.9% |
| Portfolio total | Naive (last month) | 11.8% | 11.8% |
| Top 50 SKUs by volume (median) | 6-month moving average | 15.4% | 17.5% |

**What this means for planning:** one year of history supports short-term replenishment with a simple moving average and a safety-stock buffer, not a 12-month seasonal forecast. Seasonality is shown descriptively instead: for the flagship SKU, December and July run at 1.36× and 1.35× the monthly average. A second year of data would allow a seasonal model to be fitted and tested.

## Monthly Management Pack

`monthly_pack/` turns the analysis into a report that builds itself. Windows Task Scheduler runs `run_pack.ps1` once a month.

| Step | What happens | AI? |
|---|---|---|
| 1. Pull | Reads the SQL views (`db.py`) | No |
| 2. Check | Ten data checks return PASS, WARN or FAIL. One FAIL and no pack is built (`checks.py`) | No |
| 3. Calculate | KPIs for the month and the full year, plus a price and volume split for any vendor (`kpis.py`, `drivers.py`) | No |
| 4. Value | Ranks what to do next in cautious, base and stretch cases. One-off cash and yearly profit are never added together (`plays.py`) | No |
| 5. Explain | Claude drafts a one-page memo from a fact sheet. Code checks every number against it, asks for one rewrite, and rejects the memo if it fails again (`memo.py`) | **Yes** |
| 6. Deliver | PDF for management and CSV files for Power BI (`build_pack.py`, `pdf.py`) | No |

**The plays it values (base case):** buying discipline, about $4.68M of cash once; freight terms, about $0.16M of profit a year; discount review, about $0.13M of profit a year. Vendor concentration is listed as a risk without a dollar figure, because its probability is unknown.

59 automated tests cover the pack: `python -m pytest tests`.

## GenAI Insight Tool

`vendor_insights.py` turns the SQL results into a written commercial summary using the Claude API:

1. **Python pulls the facts** from three queries: portfolio totals with the leakage split (`vw_ProfitLeakage`), the top 10 vendors by revenue (`vw_VendorRevenueSummary`), and the top 10 vendors by controllable leakage.
2. **Python does the arithmetic.** Every percentage, rank and count (for example, which vendors sit below the portfolio margin) is calculated in code and passed to the model ready-made, so the model never has to count or calculate.
3. **The model writes the narrative under strict evidence rules:** use only the figures provided, cite the figures behind every recommendation, keep each figure with its own vendor, recommend only actions the data supports, and state what the data cannot show. It runs at temperature 0 for repeatable output.
4. **Output is verified against the source data before publishing.** `vendor_insight_output.txt` is a verified sample.

The API key is read from a local `.env` file and never stored in code.

## How to Run

1. Clone this repo
2. Install dependencies: `pip install -r requirements.txt`
3. Copy `.env.example` to `.env` and add your own Anthropic API key (database connections are also set there; no credentials are stored in code or notebooks)
4. Load a similarly structured dataset into SQL Server Express and run `SQL Analysis/Vendor_analysis.sql` to create the views
5. Run `python vendor_insights.py` to generate an AI commercial summary, and `python forecast_backtest.py` to reproduce the forecast accuracy test (the notebooks and the backtest use `requirements-notebooks.txt`)
6. Run `python -m monthly_pack.load_monthly` once, then `python -m monthly_pack.build_pack 7 --no-ai` to build the July pack without an AI call
7. Open `Power BI/Vendor Analytics.pbip` in Power BI Desktop and select **Refresh** to load the report from your SQL Server

## Folder Guide

| Folder / File | Contents |
|---|---|
| `Data/` | Not included; the raw dataset was purchased via Topmate and is not redistributed (see Note on Data) |
| `SQL Analysis/` | Full SQL script: data profiling, view definitions and validation checks |
| `Notebooks/` | EDA, vendor performance analysis, and segmentation/prediction notebooks |
| `Excel Analysis/` | Interactive Excel workbook, including the demand forecast and seasonal index |
| `Power BI/` | Power BI Project: open `Vendor Analytics.pbip`; model in `.SemanticModel` (TMDL), report in `.Report` (PBIR); no data included |
| `Screenshots/` | Dashboard and output screenshots |
| `monthly_pack/` | Monthly management pack: data checks, KPIs, valued actions, checked AI memo, PDF |
| `tests/` | 59 automated tests for the monthly pack |
| `run_pack.ps1` | Script that Windows Task Scheduler runs once a month |
| `vendor_insights.py` | GenAI commercial insight generator (Claude API) |
| `vendor_insight_output.txt` | Verified sample output from the GenAI tool |
| `forecast_backtest.py` | Out-of-sample backtest of the demand forecast (rolling one-month-ahead and three-month holdout) |
| `requirements.txt` | Dependencies for the monthly pack and the insight tool |
| `requirements-notebooks.txt` | Dependencies for the notebooks and the forecast backtest |
| `.env.example` | Template for local settings (Anthropic API key, optional database URLs); copy to `.env` |