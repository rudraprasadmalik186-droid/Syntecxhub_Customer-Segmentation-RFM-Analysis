# AdventureWorks Customer Segmentation (RFM Model)

An end-to-end RFM (Recency · Frequency · Monetary) segmentation analysis built on the AdventureWorks Internet Sales data, packaged with a ready-to-use dashboard and clean CSV exports for BI tools.

## 📊 What This Project Does

Using **60,398 order lines** from **18,484 customers** (July 2005 – July 2008), each customer is scored on three dimensions and grouped into **11 distinct behavioral segments** — from high-value loyalists to customers who've gone quiet.

- **Recency** — days since the customer's last order (anchor date: 2008-08-01, one day after the final order in the dataset)
- **Frequency** — number of distinct orders placed
- **Monetary** — total amount spent

Each metric is scored 1–5 by quintile, combined into a 3-digit RFM code, and mapped to a segment through a complete 128-combination scoring matrix — every possible code in the data resolves to a segment, no exceptions.

## 🔍 Headline Insight

| Segment | Share of Customers | Share of Revenue |
|---|---|---|
| Champions | 10.3% | **29.9%** |
| At Risk | 15.1% | **28.9%** |
| Loyal | 8.5% | 19.6% |
| Cannot Lose Them | 5.1% | 8.8% |
| Potential Loyalist | 15.5% | 2.4% |
| Hibernating | 13.2% | 1.5% |

Revenue splits almost evenly between two opposite groups: **Champions**, who are actively buying, and **At Risk** customers, who spent heavily in the past but have stopped ordering. Roughly 30 cents of every revenue dollar sits with customers who've gone quiet — making win-back campaigns just as critical as loyalty rewards for top spenders.

## 📁 Repository Contents

| File | What's Inside |
|---|---|
| `AW_RFM_Dashboard.xlsx` | Pre-built, ready-to-open dashboard |
| `AW_RFM_Customer_Segments.csv` | Per-customer table — RFM scores, segment label, and demographics (country, income, occupation, gender) |
| `AW_Transactions.csv` | Cleaned order-line data for trend/time-series charts |
| `AW_Segment_Summary_Full.csv` | Segment-level rollup — customer counts, revenue share, average RFM, and recommended marketing actions |
| `AW_Power_BI_Dashboard_Guide.md` | Full walkthrough for rebuilding the dashboard in Power BI or Tableau |

## 🗂️ Segments Identified

Champions, Loyal, Potential Loyalist, Promising, New Customers, About to Sleep, Hibernating, Need Attention, At Risk, Cannot Lose Them, and Lost Customers — each with its own profile description and suggested marketing action in `AW_Segment_Summary_Full.csv`.

## 🛠️ Building the Dashboard Yourself

**Power BI**
1. Import all three CSVs (`Get Data → Text/CSV`)
2. Set `CustomerKey` to Whole Number with "Do not summarize"
3. Create relationships:
   - `AW_Transactions[CustomerKey]` → `AW_RFM_Customer_Segments[CustomerKey]` (many-to-one)
   - `AW_RFM_Customer_Segments[Segment]` → `AW_Segment_Summary_Full[Segment]` (many-to-one)
4. Sort `Segment` by `SegmentOrder` for a consistent Champions → Lost display order

Full visual recommendations and DAX formulas are in `AW_Power_BI_Dashboard_Guide.md`.

**Tableau**
Import `AW_RFM_Customer_Segments.csv` and `AW_Transactions.csv`, join on `CustomerKey`, build matching worksheets, and combine into a dashboard with a Segment filter action.

## ⚙️ Data & Tools

- **Source data:** AdventureWorksDW (`FactInternetSales`, `DimCustomer`, `DimGeography`)
- **Analysis techniques:** RFM scoring, quintile binning, segment lookup mapping
- **Tools used:** Excel, Power BI / Tableau, DAX

## 📌 Repo Layout

```
├── AW_RFM_Dashboard.xlsx
├── AW_RFM_Customer_Segments.csv
├── AW_Transactions.csv
├── AW_Segment_Summary_Full.csv
├── AW_Power_BI_Dashboard_Guide.md
└── README.md
```
