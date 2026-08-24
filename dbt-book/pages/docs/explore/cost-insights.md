---
type: Web Page
title: Cost Insights in the dbt platform | dbt Developer Hub
description: Track warehouse compute costs and understand the impact of optimizations
  across your dbt projects and models.
resource: https://docs.getdbt.com/docs/explore/cost-insights
timestamp: '2026-08-24T06:33:53.608046+00:00'
---

# Cost Insights

Cost Insights shows estimated costs and compute time for your dbt projects and models directly in the dbt platform, so you can measure and share the impact of optimizations like [dbt State](/docs/deploy/dbt-state-about) and [state-aware orchestration](/docs/deploy/state-aware-about).

[dbt State](/docs/deploy/dbt-state-about) works with all engines and environments: dbt Core, dbt platform, and Fusion

If you were using state-aware orchestration prior to June 1, 2026, you can continue using it. Once you start your free dbt State trial, it will be extended beyond the standard 30-day period. If the extension isn't applied to your account, contact your account team. To get started, refer to [Migrate from state-aware orchestration](/docs/deploy/dbt-state-migration).

[dbt State](/docs/deploy/dbt-state-about) and [state-aware orchestration](/docs/deploy/state-aware-about) make your dbt workflows more efficient by reusing models and tests instead of running full rebuilds. When either is enabled, Cost Insights helps you demonstrate the resulting cost reductions and efficiency gains. These cost and cost reduction estimates are based on a retroactive analysis of runs after you enable Fusion and dbt State or state-aware orchestration. They reflect actual historical usage, *not* forecasts of future costs or cost reductions.

With Cost Insights, you can see:

- **How much your dbt models cost to run** : See the compute cost and times for each model and job in your warehouse's native units.
- **The cost reductions from using dbt State or state-aware orchestration** : Understand the cost reduction when dbt State or state-aware orchestration reuses unchanged models.
- **Cost trends over time** : Track your warehouse spend and optimization impact across your dbt projects.
- **Asset type filtering** : On Cost Insights charts (**Cost** ,**Usage** ,**Query run time** ,**Builds** ), use the**Assets** dropdown menu to filter data by**Models** ,**Tests** , or**All** . Each tab keeps its own selection.
- **Per-job cost breakdown** : In the Cost Insights table view, use the**All** and**Jobs** buttons to switch between an aggregated view and a per-job cost breakdown.

The Cost Insights section is available in different dbt platform areas and lets you view your cost data and the impact of dbt State and state-aware orchestration optimizations across various dimensions:

## Prerequisities

To view cost data, ensure you have:

- One of the roles listed in [Assign required permissions](/docs/explore/set-up-cost-insights#assign-required-permissions) .
- A supported data warehouse:
  - Snowflake
  - BigQuery
  - Databricks
  - Amazon Redshift [Preview](https://docs.getdbt.com/docs/dbt-versions/product-lifecycles)

For setup instructions, see [Set up Cost Insights](/docs/explore/set-up-cost-insights).

## Understanding cost and reduction estimates

Cost estimates are intended for visibility and optimization, not billing reconciliation.

dbt calculates the cost of running your dbt models using your data warehouse's usage metadata and billing context. dbt computes costs daily using up to the *last seven days of available data*.

### Warehouse-specific logic

The following sections explain how costs are calculated for each supported warehouse. Expand each section to view the details.

### Cost reduction calculation

dbt calculates cost reductions by comparing actual costs to what costs would have been *without model reuse*. To do this, dbt uses data from the last seven days (where available) and performs the following steps:

1. Calculates the average cost per model build.
2. Counts how many times a model was reused instead of rebuilt.
3. Multiplies the reused model count by the average cost per build to determine total cost reduction.

Formula:

```
average_cost_per_build * reuse_count
```
dbt calculates reductions per model and per deployment environment (production and staging), based on recent historical runs.

Additional notes:

- dbt calculates estimated costs and savings daily.
- Pricing inputs come from warehouse system tables (where available), connection-level configuration, or default list prices.

#### Example

The following example shows how dbt calculates cost reductions. Looking back seven days, assuming a model runs on two distinct days:

| Day | Total cost | Total executions | 
|---|---|---|
| Day 1 | $5 | 5 | 
| Day 2 | $10 | 10 | 
| **Total** | **$15** | **15** | 

The average cost per execution: $15 ÷ 15 runs = $1 per run

If the model was *reused* eight times instead of rebuilt during this same period, the estimated cost reduction is: $1 average cost per run * 8 reuses = $8

## Considerations

Keep the following in mind when using Cost Insights:

**Data collection and refresh**

- Cost Insights uses your platform metadata credentials to access warehouse system tables. No separate credentials are needed beyond the platform metadata setup.
  - You need sufficient [permissions](/docs/explore/set-up-cost-insights#configure-platform-metadata-credentials) to query warehouse metadata tables.
- You need sufficient 
- Cost data is calculated *once per day* by a scheduled job that runs at approximately 17:00 UTC.
- The data collection job processes completed calendar days only. It does not include the current day because warehouse usage data may still be incomplete.
  - Jobs that ran yesterday (or earlier) will have cost data available after the next daily refresh.
  - Jobs that ran today will not have cost data until the following day’s refresh, regardless of what time they ran.
- If you don’t see cost data for a recent job, make sure at least one full calendar day has passed since it ran. The **Updated** badge in the**Cost Insights** section shows when the last refresh occurred.

**Cost accuracy**

- dbt calculates costs using warehouse-reported usage data and applies default credit or compute costs based on standard warehouse pricing.
- If you have custom pricing agreements with your warehouse provider, override the default values in your account settings to ensure accurate cost reporting. For more information, see [Set up Cost Insights](/docs/explore/set-up-cost-insights#configure-cost-insights-settings-optional) .
- Update your cost variables whenever your warehouse pricing contracts change to maintain accurate tracking.
- Changes to cost variables only apply to future calculations — historical cost data remains unchanged.

**Optimization data**

- Optimization and usage reduction data is available once dbt State or state-aware orchestration is enabled and begins reusing models across runs.
- For accounts already using dbt State or state-aware orchestration, run at least one full model build within the last 10 days before enabling Cost Insights to establish a baseline for cost reduction calculations. If you don't see cost reduction data, run a full build to establish the baseline.
- Cost Insights currently calculates estimated reductions in warehouse compute usage at the model level and will expand to include tests and seeds in the future.

**Exporting data**

- You can export cost data as a CSV file for further analysis and reporting. For more information, see [Explore cost data](/docs/explore/explore-cost-data) .

## Related FAQs

## Was this page helpful?

This site is protected by reCAPTCHA and the Google [Privacy Policy](https://policies.google.com/privacy) and [Terms of Service](https://policies.google.com/terms) apply.

# Citations

1. Source page: https://docs.getdbt.com/docs/explore/cost-insights
