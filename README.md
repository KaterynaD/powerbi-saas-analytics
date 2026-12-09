# Power BI SaaS Analytics

A Power BI analytics solution for an educational technology (EdTech) subscription business, bringing together bookings, recurring revenue, customer retention, product adoption, and engagement in a shared semantic model.

The project explores a problem that is easy to underestimate when building business intelligence reports: metrics that look straightforward on a dashboard often require very different rules for calculating, aggregating, and interpreting the underlying data.

**Technology:** Power BI Desktop · Power Query (M) · DAX · PBIP · TMDL · PBIR

[Complete report (PDF)](docs/SaaS%20Analytics%20Report.pdf) · [Semantic model](#semantic-model) · [Revenue and retention](#revenue-and-retention) · [Product usage](#product-usage-and-licensing) · [Report gallery](#report-gallery)

![Executive Overview](docs/images/02-executive-overview.png)

## Data and business context

The project represents a fictional SaaS company providing digital learning products to schools and school districts. **The data is illustrative and should not be interpreted as the financial or operational performance of any real company.**

Three characteristics of the education business shape the analytical model:

- **Customers are not necessarily the users of the product.** A high level organization may purchase subscriptions on behalf of multiple school districts, while the districts and their schools use the product. Financial performance is therefore analyzed in the context of the purchasing customer, and adoption in the context of the organizations actually using the software.
- **The business is highly seasonal.** Both the fiscal and academic year run from July through June. Subscription purchases, renewals, and classroom activity follow the school calendar. Comparing August with July, for example, may say more about the start of the school year than about business growth. Year-over-year comparisons for the same month or equivalent year-to-date period provide a much more meaningful benchmark.
- **Licenses are an estimate of the potential student population, not an enforced seat limit.** The licensed capacity provides a reference point for evaluating how much of the intended audience has been reached.

The financial datasets retain opportunity-line-level detail, allowing bookings and ARR to be aggregated in Power BI by customer, period, geography, and business classification. Product usage follows a different approach.

The volume of lesson-level activity makes importing raw events into a reporting model impractical for this use case. Instead, monthly and school-year-to-date usage metrics are calculated upstream at the organizational, geographic, product, and grade levels required for analysis. This keeps the reporting dataset manageable, avoids expensive repeated distinct-count calculations, and, importantly, keeps individual student identities and activity histories out of Power BI. There is no need for a business analyst to have access to identifiable student records to understand product adoption.

The trade-off is analytical flexibility: exact distinct counts are available for the combinations and levels calculated upstream. Arbitrary subsets of overlapping populations cannot necessarily be combined into an exact distinct total without returning to the underlying data.

## Semantic model

The model integrates several business processes with different grains through shared account and month dimensions. It is a fact constellation rather than a single star schema. Each fact table retains the detail and aggregation behavior appropriate to its subject area.

| Table | Business content and grain |
| --- | --- |
| `DIM_ACCOUNT` | Customer, district, school, and geographic attributes, providing both commercial and usage-related organizational context. |
| `DIM_MONTH` | Month-end reporting dates and calendar, fiscal, and academic year attributes. |
| `FACT_BOOKING` | Opportunity-line-level booking data by reporting month, business classification, and record type. |
| `FACT_ARR` | Opportunity-line-level recurring revenue snapshots and movements by reporting month, ARR type, and record type. |
| `DIM_ARR_AUDIT` | Audit issue assignments associated with opportunity/month records. |
| `DIM_ARR_ISSUE` | Business-facing descriptions and classifications of ARR audit issues. |
| `FACT_USAGE_SNAPSHOTS` | Pre-calculated monthly and school-year-to-date usage metrics for supported organizational levels, products, and grades. |
| `FACT_LICENSE_MONTHLY` | Estimated licensed student capacity by district and month. |
| `RPT_*` | Presentation-specific tables supporting selectors, custom chart axes, and report calculations. |

These are logical descriptions of the data, not declarations of physical primary keys.

The following diagrams show the individual subject areas of the same semantic model. Shared dimensions appear in multiple diagrams.

### Bookings

![Bookings model](docs/models/01-booking-model.png)

### Recurring revenue and ARR audit

![ARR model](docs/models/02-arr-model.png)

### Product usage

![Usage model](docs/models/03-usage-model.png)

### Licensing

![Licensing model](docs/models/04-licensing-model.png)

## Revenue and retention

### Bookings: sales performance and seasonality

Bookings reflect the commercial performance of the business, capturing sales commitments at the opportunity line-item level. This granularity allows financial results to be analyzed across customers, geographic regions, fiscal periods, and sales categories.

Bookings are classified along two business dimensions:

- **Sales activity:** new business, upsell, and renewal.
- **Revenue nature:** recurring and non-recurring sales.

In educational technology, sales activity is highly seasonal, following school purchasing cycles, budget allocations, and academic calendars. Comparing the same fiscal periods across multiple years provides a more meaningful understanding of business performance than comparing consecutive months.

The report offers two complementary analytical perspectives:

#### Booking Trends

Monthly and fiscal year-to-date bookings across multiple fiscal years reveal seasonal patterns, historical performance, and changes in sales momentum.

![Booking Trends](docs/images/08-booking-trends.png)

#### Booking Monthly Explorer

A monthly breakdown of bookings by sales classification reveals the composition of sales, distinguishing customer acquisition, expansion, and renewal activity, as well as recurring and non-recurring business.

![Booking Monthly Explorer](docs/images/09-booking-monthly-explorer.png)
#### Booking Trends

Monthly and fiscal year-to-date bookings across multiple fiscal years reveal seasonal patterns, historical performance, and changes in sales momentum.

![Booking Trends](docs/images/08-booking-trends.png)

#### Booking Monthly Explorer

A monthly breakdown of bookings by sales classification reveals the composition of sales, distinguishing customer acquisition, expansion, and renewal activity, as well as recurring and non-recurring business.

![Booking Monthly Explorer](docs/images/09-booking-monthly-explorer.png)

### Why three versions of ARR?

Annual Recurring Revenue (ARR) represents the annualized value of recurring subscriptions at a particular point in time. In education, a contract can reach its expiration date before the customer has completed its purchasing process. The delay does not necessarily indicate that the customer has stopped using the product or intends to leave.

A single ARR definition cannot adequately describe both the confirmed financial position and the expected continuity of the recurring revenue base. The model therefore supports three complementary views:

| ARR perspective | Business interpretation |
| --- | --- |
| **True ARR** | The confirmed recurring revenue position, based on invoice and closure timing, without assumptions about pending renewals. |
| **Preliminary ARR** | An operational view that retains eligible pending renewals for a limited period. Grace periods depend on the type of customer and purchasing process, with longer windows for state initiatives and certain markets. |
| **Backdated ARR** | A retrospectively adjusted view that assigns confirmed renewals and late-arriving changes to the appropriate contract period. Historical balances can be revised within a rolling 12-month window. |

Consider a contract that expires in July but is renewed and invoiced in September. True ARR can reflect the gap, Preliminary ARR can retain the contract during its eligible grace period, and Backdated ARR can subsequently reflect the confirmed continuity of the subscription in the appropriate historical period.

These are alternative interpretations of the same recurring revenue base, not separate revenue streams. The detailed contract lifecycle and timing rules are applied upstream; Power BI exposes the resulting perspectives consistently across ARR, customer counts, historical trends, and applicable retention metrics.

![ARR Types](docs/images/11-arr-types.png)

### Semi-additive financial metrics

ARR is a **semi-additive measure**. Opportunity-line amounts belonging to the same ARR perspective and reporting month can be aggregated, but monthly balances cannot be added across time. A fiscal-year ARR figure represents the closing balance, not the sum of twelve month-end balances.



### Understanding changes in ARR

The closing ARR balance alone does not explain how the business is performing. Growth from new customers, expansion of existing subscriptions, reductions, and lost customers need to be distinguished.

```text
Closing ARR = Opening ARR
            + New Business + Upsell + Price Increase
            - Downsell - Cancellation - Expiration
```

Ordinary renewals maintain the recurring revenue base. The waterfall on the Executive Overview page shows the incremental contributions to ARR, while the ARR Monthly Explorer provides a more detailed view of the business classifications behind the balance.

### Rolling 12-month retention

Net Dollar Retention (NDR) and Gross Dollar Retention (GDR) evaluate changes in the recurring revenue base independently of revenue generated by new customers. NDR includes expansion as well as losses; GDR excludes expansion and concentrates on the revenue that has been retained.

In this model, retention is calculated from the opening ARR balance and the applicable movements over the subsequent twelve months. For a selected month `t`, the opening balance is looked up at the end of month `t - 12`, rather than taken from the first visible month in a report.

```text
NDR = (Opening ARR + Expansion - Revenue Losses) / Opening ARR
GDR = (Opening ARR - Revenue Losses) / Opening ARR
```

The movement-based definitions exclude new business; the reduction amounts in these formulas are expressed as positive losses. Preliminary and Backdated ARR are used for retention analysis, providing operational and retrospectively adjusted views of the existing revenue base.

An additional challenge is presenting a rolling retention trend while maintaining a single-select month slicer. The selected month represents the reporting period as of which retention is evaluated and serves as the endpoint of the trailing 12-month trend.

Each point on the trend requires its own 12-month historical lookback, independently of the month selected in the slicer. This requires separating the reporting period selection from the chart's time axis and the historical calculation window.

A disconnected month axis allows the chart to display twelve historical points, each with its own twelve-month opening-balance lookup and movement window. Consequently, a twelve-point retention chart requires almost two years of underlying ARR history.

![TTM ARR and Retention](docs/images/03-ttm-arr-and-retention.png)

### ARR audit issues and many-to-many relationships

Financial records are not always equally reliable. An opportunity may contain inconsistencies or have several unresolved data quality issues. Automatically discarding every flagged opportunity could materially distort ARR, while including severely compromised records could be equally misleading.

The report therefore gives the analyst control over which opportunities participate in the calculation. All opportunities can be included, or selected issue categories can be excluded to assess the effect of questionable records on ARR, customer counts, and retention. This makes data quality part of the financial analysis instead of concealing it behind a fixed filter.

An opportunity/month can have several audit issue assignments and multiple corresponding ARR fact records. This is why `FACT_ARR` and `DIM_ARR_AUDIT` have a many-to-many relationship, with `DIM_ARR_ISSUE` providing the issue descriptions used in the report.

A physical join at this grain could multiply financial amounts. The relationship is used to filter the relevant ARR records rather than to treat each issue assignment as a separate financial transaction. 

## Product usage and licensing

### Non-additive usage across organizational levels and products

A student can launch multiple lessons, be active in multiple months, and attend more than one school in different districts or states. The distinct number of students in a district is therefore not generally obtainable by summing school-level distinct counts. Similarly, the number of students active since the beginning of the school year cannot be calculated by adding monthly active student counts.

Product usage introduces another complication: a lesson may belong to several products or learning paths. A single launch can therefore contribute to multiple product categories. Neither student counts nor lesson launches can be summed across overlapping products to calculate overall usage.

The upstream snapshots contain independently calculated student and launch metrics at the following levels:

```text
Company
└── Country
    └── State / Province
        └── District
            └── School
```

Monthly and school-year-to-date (SYTD) measures are available at each supported level, with product and grade-level breakdowns. Dedicated `(All)` values contain independently calculated totals across products or grades, not sums of their individual categories.

The DAX measures determine the organizational level in the current report context and retrieve the corresponding pre-calculated metric. Scope detection (`ISINSCOPE`) and single-value retrieval (`SELECTEDVALUE`) help avoid summing higher-level totals repeated on lower-grain rows. The model can thus support geographic drill-down and product comparisons without assuming that the underlying populations are mutually exclusive.

The Product Adoption & Engagement page uses individual product bars and a scatter chart rather than presenting overlapping product categories as parts of a single whole.

![Product Adoption & Engagement](docs/images/07-product-adoption-and-engagement.png)

### Adoption, engagement, and estimated license utilization

Adoption describes how many students have used the product, while engagement describes how actively they use it. The model exposes distinct active students, lesson launches, and launches per student at monthly and SYTD scope. Newly active districts are identified by comparing district activity in the current and preceding months. This measures a change in usage status, not necessarily a new customer acquisition.

Because the purchasing customer may be a higher-level organization rather than an individual district, financial customer counts are not a substitute for adoption metrics. Licensing and usage are compared at a compatible organizational level, independently of who purchased the subscription.

```text
Launches per Student = Lesson Launches / Active Students
Estimated Utilization = SYTD Active Students / Licensed Student Capacity
```

The license count represents an estimate of the student population expected to have access to the product. Comparing it with the distinct population reached since the beginning of the school year indicates how widely the product has been adopted. It does not measure occupied seats, concurrent usage, or compliance with a hard licensing limit.

The license denominator is a monthly district-level capacity snapshot, not a value to sum across months or automatically allocate to individual schools and products.

![Districts Engagement & Utilization](docs/images/06-districts-engagement-and-utilization.png)

## Semantic model design and report interactions

The model keeps reusable business measures separate from calculations created solely to support a particular visualization. For example, Preliminary ARR is a business measure; the measure that chooses an ARR perspective based on a report slicer is presentation logic. The distinction makes the semantic model easier to maintain and leaves its business vocabulary independent of individual report pages.

Presentation-specific `RPT_*` tables support ARR and usage selectors, custom waterfall categories, rolling-month axes, and parameter-driven rankings. Dynamic DAX measures and titles allow the same visuals to present different business perspectives without creating separate pages for every combination.

A shared monthly calendar and a time-comparison calculation group support prior-year evaluations across business domains. The calculation logic preserves the meaning of the selected measure, whether it is a point-in-time balance, an incremental flow, or a cumulative school-year snapshot. Fiscal month ordering allows several years to be compared along the same July–June axis.

The report also exposes separate data freshness indicators for bookings, ARR, and usage, since these subject areas do not necessarily become available at the same time.

## Report gallery

The report consists of fourteen pages. The PNG previews and the [complete PDF](docs/SaaS%20Analytics%20Report.pdf) provide a static view of the interactive Power BI report without requiring Power BI Desktop or access to the original datasets.

| Report page | Focus |
| --- | --- |
| [Executive Overview](docs/images/02-executive-overview.png) | Financial and operational KPIs, prior-year comparisons, ARR movement, and adoption. |
| [TTM ARR and Retention](docs/images/03-ttm-arr-and-retention.png) | Rolling twelve-month ARR, NDR, and GDR trends. |
| [Top Customers and Districts](docs/images/04-top-customers-and-districts.png) | Dynamic rankings of purchasing customers and product-using districts. |
| [GEO Business Performance](docs/images/05-geo-business-performance.png) | Geographic distribution of financial metrics. |
| [Districts Engagement & Utilization](docs/images/06-districts-engagement-and-utilization.png) | District adoption and engagement comparisons. |
| [Product Adoption & Engagement](docs/images/07-product-adoption-and-engagement.png) | Comparisons of usage across overlapping product categories. |
| [Booking Trends](docs/images/08-booking-trends.png) | Monthly and fiscal YTD bookings across years. |
| [Booking Monthly Explorer](docs/images/09-booking-monthly-explorer.png) | Booking composition by business class. |
| [ARR Trends](docs/images/10-arr-trends.png) | Recurring revenue and customer trends across fiscal years. |
| [ARR Types](docs/images/11-arr-types.png) | Comparison of True, Preliminary, and Backdated ARR. |
| [ARR Monthly Explorer](docs/images/12-arr-monthly-explorer.png) | ARR business classifications and movement analysis. |
| [Usage Trends](docs/images/13-usage-trends.png) | Monthly and school-year-to-date usage across academic years. |
| [Usage Explorer](docs/images/14-usage-explorer.png) | Usage drill-down from country to school. |
| [Info](docs/images/01-info.png) | Business context and metric interpretation. |

## Repository structure

```text
powerbi-saas-analytics/
├── README.md
├── .gitignore
├── powerbi/
│   ├── SaaS Analytics.pbip
│   ├── SaaS Analytics.Report/        # PBIR report definitions
│   └── SaaS Analytics.SemanticModel/ # TMDL and Power Query definitions
└── docs/
    ├── SaaS Analytics Report.pdf
    ├── images/                     # Report page previews
    └── models/                     # Subject-area model diagrams
```

The Power BI Project (PBIP) format keeps the report and semantic model definitions in source control. The TMDL files expose DAX measures, relationships, model metadata, and Power Query expressions for review, while PBIR describes the report pages and visuals.

This repository contains project definitions and documentation, not a distributable dataset. Source extracts, imported data caches, and data-bearing PBIX files are intentionally excluded. The source can be inspected directly on GitHub; refreshing the project in Power BI Desktop requires compatible source data and updated Power Query source paths.
