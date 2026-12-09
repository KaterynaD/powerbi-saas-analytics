# Power BI SaaS Analytics

**A semantic-model-driven analytics solution for a fictional educational technology (EdTech) SaaS company.**

Designed and developed by **Kateryna (Kate) Drogaieva**.

This portfolio project demonstrates how financial, customer, licensing, and product usage data can be integrated into a single Power BI semantic model. The emphasis is on business metric definitions, correct aggregation behavior, time intelligence, and reusable DAX logic, rather than on report design alone.

**Technology:** Microsoft Power BI Desktop · Power Query (M) · DAX · Power BI Project (PBIP) · TMDL · PBIR

[View the complete 14-page Power BI report (PDF)](docs/SaaS%20Analytics%20Report.pdf) | [Report gallery](#report-gallery) | [Semantic model](#semantic-model-architecture) | [Business metrics](#business-metrics-and-aggregation-rules)

## Executive overview

![Executive Overview](docs/images/02-executive-overview.png)

The report integrates bookings, recurring revenue, customer retention, student adoption, engagement, and estimated license utilization. Financial and product metrics share common business and fiscal context while retaining their own fact grains and aggregation rules.

## Data and business context

The demonstration represents a subscription-based digital learning business serving schools and school districts. Financial values have been randomly adjusted at the account level; customer and district names displayed in the report are masked. The report is intended for demonstration and educational purposes, not as a statement of the financial or operational performance of any real company.

The fiscal and academic year runs from **July through June**. The month-end date is the common reporting time key. A conformed account dimension provides customer, district, school, and geographic context across the subject areas.

Source data consists of prepared financial and operational extracts loaded through Power Query. Large event-level product usage data is represented by pre-aggregated monthly snapshots rather than imported at individual lesson-event grain.

**Data availability:** This is a source-code and documentation portfolio, not a self-contained downloadable dataset. No source CSV or Parquet files, imported model caches, or data-bearing PBIX files are distributed. The report PDF and images show illustrative results; the project cannot refresh or reproduce those results without compatible source data.

## Semantic model architecture

The model uses a constellation of fact tables sharing conformed dimensions. The domain-specific model diagrams below show relationships without requiring the reader to inspect the entire model at once.

| Model object | Purpose / logical grain |
| --- | --- |
| `DIM_ACCOUNT` | Account and conformed customer/district/school context, including geography. |
| `DIM_MONTH` | Monthly calendar, fiscal year, fiscal month, and calendar reporting attributes. |
| `FACT_BOOKING` | Account-related booking records by month, business class, and record type. |
| `FACT_ARR` | Opportunity/account-related ARR snapshots and movements by month, ARR type, and record type. |
| `FACT_USAGE_SNAPSHOTS` | Pre-calculated usage at monthly and school-year-to-date scope, across geographic levels, grades, and product categories. |
| `FACT_LICENSE_MONTHLY` | Licensed student capacity by district and month. |
| `DIM_ARR_AUDIT` | ARR audit assignments associated with opportunity/month records; multiple issues may apply to a single opportunity. |
| `DIM_ARR_ISSUE` | Issue identifiers, categories, and business-facing issue descriptions. |
| `RPT_*` | Presentation-specific selectors, axes, and helper tables that support report interactions. |

The descriptions above are logical business grains, not assertions about physical primary-key uniqueness.

### ARR and data quality model

![ARR semantic model](docs/models/02-arr-model.png)

The ARR model includes shared account and month dimensions, ARR issue classification, and disconnected reporting helpers for the ARR scenario selector, rolling-month calculations, and waterfall categories.

### Bookings model

![Bookings semantic model](docs/models/01-booking-model.png)

Bookings use the shared account and fiscal calendar context, with one-to-many dimension-to-fact relationships. Monthly bookings and cumulative fiscal-year bookings are interpreted separately.

### Product usage model

![Product usage semantic model](docs/models/03-usage-model.png)

The usage model contains pre-calculated aggregates for company, country, state, district, and school. Two relationships to the account dimension support different organizational keys; the diagram distinguishes active and inactive relationships. Disconnected reporting tables support metric selection and adoption-capacity visualization.

### Licensing model

![Licensing semantic model](docs/models/04-licensing-model.png)

Licensed student capacity is modeled separately at district/month scope and analyzed alongside student usage using the shared dimensions.

## Business metrics and aggregation rules

### 1. Three perspectives on Annual Recurring Revenue (ARR)

ARR is a month-end snapshot of annualized recurring subscription value, not a sum of invoices or bookings. A single definition is insufficient when school district renewal decisions, invoices, and contract effective dates do not align.

The model therefore supports three alternative perspectives on the **same recurring revenue base**:

| ARR type | Definition and purpose |
| --- | --- |
| **True ARR** | Confirmed recurring revenue without a renewal grace period. Closed-won opportunities are recognized according to invoice timing, and closed-lost opportunities according to closure timing. Useful for a strict view of confirmed recurring revenue. |
| **Preliminary ARR** | An operational view that temporarily retains eligible open renewals during a business-defined grace period, rather than immediately treating all delayed renewals as lost revenue. The grace period is up to six months for state/business development initiatives, 90 days for Texas, and 60 days for other districts, ending earlier when the renewal is invoiced or closed. |
| **Backdated ARR** | A historically restated view that attributes confirmed recurring revenue to the appropriate original contract period. Late renewals and other corrections can revise historical ARR within a rolling 12-month window. It does not use the preliminary renewal grace-period assumption. |

For example, a district contract may reach its renewal date in July, but the renewal may not be invoiced until September. True ARR can reflect the gap in confirmed revenue, Preliminary ARR can retain the eligible renewal during its grace period, and Backdated ARR can attribute the confirmed renewal to the appropriate contract period once it is known.

These are **scenario definitions, not three independent revenue streams**. They must never be summed. Eligibility, effective-date logic, and historical adjustments are prepared upstream; DAX selects the appropriate scenario, record type, and reporting month rather than reconstructing the complete subscription lifecycle.

![ARR Types](docs/images/11-arr-types.png)

### 2. Semi-additive ARR and fiscal-year snapshots

ARR is additive across compatible, non-overlapping accounts at a single reporting date, but **not across time**. Summing July, August, and September ARR would count the same recurring revenue multiple times.

The ARR measures return the snapshot for the last month in the applicable reporting context. At an individual month on a trend chart, this is that month's ARR; for a period-level result, it is the closing snapshot rather than the sum of monthly balances. Customer counts similarly represent distinct customers in the relevant ARR scenario and reporting period, not a sum of monthly customer counts.

Bookings have a different aggregation behavior. Incremental monthly bookings can be summed across compatible months; cumulative fiscal YTD booking records must be evaluated at the selected reporting month rather than added to one another. Separate record types distinguish monthly transactions or movements from accumulated/snapshot values.

| Metric | Time aggregation |
| --- | --- |
| Monthly bookings | Additive across months, using incremental booking records. |
| YTD bookings | Closing cumulative fiscal-year value. |
| ARR | Closing month-end snapshot for one ARR type. |
| ARR movement | Sum qualifying incremental movements over a period, not cumulative snapshot records. |
| Customer count | Distinct customers for the selected scenario and period. |
| Monthly active students | Distinct students for the month; not additive across months. |
| SYTD active students | Distinct students since the academic year began; not a sum of monthly counts. |
| Licensed capacity | Month-specific capacity, not a sum of successive monthly capacities. |
| Retention / utilization / launches per student | Ratios calculated from the appropriate component metrics, not summed or averaged indiscriminately. |

### 3. ARR movement analysis

ARR is also explained through business events rather than only through the closing balance: new business, upsell, price increase, downsell, cancellation, expiration, and renewal-related classifications.

The conceptual reconciliation is:

```text
Closing ARR = Opening ARR
            + New Business + Upsell + Price Increase
            - Downsell - Cancellation - Expiration
```

Ordinary renewals maintain the recurring revenue base; only relevant changes contribute to net movement. Signed adjustment records must be interpreted consistently so a negative movement is not subtracted twice.

The report uses an ordered, disconnected waterfall category table to display positive and negative monthly contributions, and a separate ARR Monthly Explorer to investigate the underlying business classifications. Snapshot records and movement records are not interchangeable.

### 4. Rolling 12-month retention: NDR and GDR

Retention measures answer how the recurring revenue base changes over a 12-month observation period. For any reporting month `t`, the opening balance is retrieved from the month-end **12 months earlier**, and qualifying movements are evaluated across the following 12 months, through `t`.

Let `A` be ARR at `t - 12 months`, `E` qualifying positive expansion (upsell and price increases), and `L` qualifying signed revenue reductions (negative values):

```text
Net Dollar Retention (NDR)   = (A + E + L) / A
Gross Dollar Retention (GDR) = (A + L) / A
```

New business is excluded from retention; GDR also excludes expansion. Ordinary renewals do not count as expansion. A zero or missing opening balance should not produce a misleading percentage. These are the project's movement-based business definitions, rather than a claim that a separate customer-cohort retention calculation is implemented.

The model supports these retention calculations for **Preliminary and Backdated ARR**. True ARR is not used for this retention calculation because its invoice/closure timing can introduce temporary gaps unrelated to the economic retention behavior being measured.

The trailing-twelve-month report adds a second time-context challenge: a user selects one ending month, but the visual needs twelve independently evaluated historical months. A disconnected rolling-month axis (`RPT_ROLLING_MONTH_*`) allows the measures to establish the appropriate month context without the single-month slicer removing the historical points. Each point has its own opening-balance lookup and movement window. The earliest retention point consequently requires history from before the start of the visible chart.

![TTM ARR and Retention](docs/images/03-ttm-arr-and-retention.png)

### 5. ARR audit issues and many-to-many relationships

A recurring-revenue record can be associated with several audit issues, and the same opportunity/month may occur in multiple ARR fact records (for example, across scenarios and record types). The model therefore includes a deliberate **many-to-many relationship between `FACT_ARR` and `DIM_ARR_AUDIT`**, with `DIM_ARR_ISSUE` supplying the issue vocabulary.

The relationship allows users to filter ARR analyses by issue category or issue selection without turning issues into separate revenue streams. This is an analytical audit relationship, not a conventional one-to-many lookup on a unique account key.

Overlapping issues require special care: the same financial record may qualify for multiple issue categories, so issue-level amounts are not necessarily mutually exclusive. Totals must be evaluated in their own filter context, not reconstructed by summing each issue's amount. A physical join of the fact and audit records without controlling grain could introduce fan-out and duplicate financial amounts.

### 6. Pre-calculated, non-additive product usage

Raw usage events represent lesson activity. One student can launch many lessons, be active in several months, and use multiple products. A lesson may also belong to more than one product category. Simply counting rows or summing pre-calculated distinct counts would overstate actual adoption.

Instead of bringing the complete event-level history into Power BI, the source data pre-calculates monthly and school-year-to-date (SYTD) usage metrics for several levels:

```text
Company
  Country
    State / Province
      District
        School
```

The snapshot contains level-specific student and launch measures, with separate product and grade-level reporting slices. Examples include `COMPANY_CNT_STUDENTS`, `STATE_CNT_STUDENTS_MONTH`, `DISTRICT_CNT_STUDENTS`, and `SCHOOL_STUDENTS_LAUNCHES_MONTH`.

DAX measures resolve the appropriate organizational level and retrieve the corresponding pre-calculated metric in the current filter context. The hierarchy-aware measures use scope detection and single-value retrieval rather than blindly summing higher-level totals repeated on lower-grain rows. Separate measures expose monthly and cumulative school-year usage. The result can be drilled down from country to school without assuming that distinct counts are additive.

The explicit source category **`(All)`** represents the independently calculated overall usage across products or grades. It is not equivalent to summing the individual categories and should not be confused with the slicer's generic “all selected” state.

For example, if Product A has 100 distinct students, Product B has 80, and 30 students use both, their combined reach is 150, not 180. Product comparisons are meaningful, but a stacked total or percentage-of-total chart would imply a mutually exclusive product partition that does not exist. The Product Adoption & Engagement page therefore compares products using individual bars and scatter points instead of treating product usage as additive market shares.

Pre-aggregation reduces data volume and avoids repeated expensive distinct-count calculations at report time. Its trade-off is that exact distinct counts are available only for the combinations and levels materialized upstream; arbitrary subsets or overlapping groups cannot necessarily be recombined into an exact distinct total.

![Product Adoption & Engagement](docs/images/07-product-adoption-and-engagement.png)

### 7. Adoption, engagement, and license utilization

The model distinguishes **adoption** (students reached) from **engagement** (lesson launches and launches per active student). Monthly and SYTD measures use matching numerator/denominator scopes. Newly active district analysis compares district activity in the current month with the preceding month; it is not necessarily a count of first-ever customers.

Estimated license utilization is calculated by comparing distinct SYTD active students with the selected month's licensed student capacity. The numerator is a cumulative distinct population, while capacity is a monthly snapshot; both must refer to a compatible district scope.

```text
Launches per Student = Lesson Launches / Active Students
Estimated Utilization = SYTD Active Students / Licensed Student Capacity
```

Licenses are not enforced as a hard usage cap in this demonstration. The utilization measure is an adoption proxy, not a count of occupied seats or proof of contractual compliance. Cross-product or school-level license attribution should not be inferred from district-level capacity.

## Reusable time intelligence and presentation logic

- **Fiscal and calendar context:** a shared month dimension supports July–June reporting, chronological month sorting, comparisons across fiscal years, and calendar-based rolling windows.
- **Prior-year comparisons:** reusable time comparison logic evaluates measures at the corresponding month 12 months earlier; snapshot and cumulative measures preserve their own aggregation semantics.
- **Dynamic ARR scenario selection:** a disconnected selector controls recurring revenue, customer counts, prior-year measures, and related visual labels without duplicating report pages for all three scenarios.
- **Dynamic usage and financial metric selection:** reusable DAX measures respond to slicers; a single visual can show students or launches, or a selected business-performance metric.
- **Parameter-driven Top N:** users can change the number of displayed customers or districts and switch metric context; titles reflect the selected view.
- **Business versus presentation semantics:** `RPT_*` tables distinguish disconnected selectors, chart categories, and visual-specific calculations from the underlying business facts and dimensions. Technical source columns can remain hidden while business-facing measures are organized and documented.
- **Data freshness:** the executive overview exposes separate latest-load indicators for bookings, ARR, and usage, making different refresh dates visible rather than implying every subject area was updated simultaneously.

## Report gallery

The following links open individual high-resolution PNG exports from the same Power BI report. The [complete PDF](docs/SaaS%20Analytics%20Report.pdf) includes all 14 pages. These are static previews of the interactive report.

| Page | Analytical purpose |
| --- | --- |
| [01 — Info](docs/images/01-info.png) | Data disclaimer, business context, and metric interpretation. |
| [02 — Executive Overview](docs/images/02-executive-overview.png) | Financial and operational KPIs, prior-year comparisons, ARR movement, estimated utilization, and freshness. |
| [03 — TTM ARR and Retention](docs/images/03-ttm-arr-and-retention.png) | Rolling ARR, NDR, and GDR trends from a selected end month. |
| [04 — Top Customers and Districts](docs/images/04-top-customers-and-districts.png) | Parameter-driven customer revenue and district usage rankings. |
| [05 — GEO Business Performance](docs/images/05-geo-business-performance.png) | Geographic distribution of selected financial metrics. |
| [06 — Districts Engagement & Utilization](docs/images/06-districts-engagement-and-utilization.png) | District adoption and engagement comparisons. |
| [07 — Product Adoption & Engagement](docs/images/07-product-adoption-and-engagement.png) | Product-level usage and engagement comparisons across overlapping categories. |
| [08 — Booking Trends](docs/images/08-booking-trends.png) | Monthly and fiscal YTD booking comparisons across years. |
| [09 — Booking Monthly Explorer](docs/images/09-booking-monthly-explorer.png) | Booking composition by business class and fiscal month. |
| [10 — ARR Trends](docs/images/10-arr-trends.png) | ARR and customer counts by fiscal year and selected scenario. |
| [11 — ARR Types](docs/images/11-arr-types.png) | Side-by-side comparisons of the three alternative ARR definitions. |
| [12 — ARR Monthly Explorer](docs/images/12-arr-monthly-explorer.png) | ARR business-class analysis and movement interpretation. |
| [13 — Usage Trends](docs/images/13-usage-trends.png) | Monthly and SYTD usage trends across academic years. |
| [14 — Usage Explorer](docs/images/14-usage-explorer.png) | Organizational/geographic drill-down of usage metrics. |

## Repository structure

```text
powerbi-saas-analytics/
├── README.md
├── .gitignore
├── powerbi/
│   ├── SaaS Analytics.pbip
│   ├── SaaS Analytics.Report/        # PBIR report definition and resources
│   └── SaaS Analytics.SemanticModel/ # TMDL semantic model and Power Query
└── docs/
    ├── SaaS Analytics Report.pdf
    ├── images/                     # Individual report pages
    └── models/                     # Domain-specific semantic model diagrams
```

The PBIP project retains its original relative report/model references and generated definition files. TMDL provides a text-based representation of semantic model objects, measures, relationships, and metadata; PBIR provides the report definition. Keeping these definitions in source control makes business logic and report changes inspectable and versionable separately from the imported data.

### Inspecting the project

1. Clone or download this repository and review the PDF or report images.
2. Inspect the semantic model TMDL files and report PBIR files directly in the repository.
3. To execute the report locally, open the PBIP project in a compatible version of Power BI Desktop after supplying schema-compatible source extracts and updating the local Power Query source paths. Refresh the model to rebuild the imported data.

No working source dataset, credentials, live Power BI Service report, or deployment environment is provided. The project demonstrates Power BI development and semantic modeling; it does not claim a deployed Microsoft Fabric workload.

---

**Author:** Kateryna (Kate) Drogaieva · [GitHub profile](https://github.com/KaterynaD)
