---
type: Web Page
title: Setting up dbt State | dbt Developer Hub
description: Learn how to install and configure dbt State across dbt Core, dbt platform,
  and Fusion.
resource: https://docs.getdbt.com/docs/deploy/dbt-state-setup
timestamp: '2026-07-27T09:26:00.902932+00:00'
---

# Setting up dbt State [Preview](https://docs.getdbt.com/docs/dbt-versions/product-lifecycles)

This page walks you through setting up dbt State across dbt Core, dbt platform, and Fusion.

## Prerequisites

Before you set up dbt State, make sure you have:

- **A supported dbt version**: dbt State is natively available in dbt platform and the dbt Fusion engine. It's also available as a plugin for dbt Core v1.7–1.12.
- **A supported data platform**: Snowflake, Databricks, BigQuery, or Redshift. More warehouses are on the roadmap.
- **A dbt State account**: Authenticate through a dbt platform account or a- [standalone dbt State account](https://app.state.dbt.com). Refer to- [About dbt State](/docs/deploy/dbt-state-about#signing-up-for-dbt-state)to choose the right option, and- [dbt State usage and pricing](/docs/platform/billing/dbt-state-usage)for pricing details. Note that dbt State isn't available on- [legacy Starter](/docs/platform/billing/plans-and-billing#legacy-plans)plan. Please- [contact dbt Labs](https://www.getdbt.com/contact)if that applies to you.

## Setting up dbt State

Set up dbt State either in dbt platform or locally in dbt Core by using the following steps depending on how you're using dbt.

- dbt platform
- Fusion
- dbt Core 1.7–1.12

#### Enabling dbt State on your account

**Prerequisite**: You must be an admin in your dbt platform account.

To enable dbt State:

- 
In your dbt platform account, click your account name in the lower-left corner above your username and click **Account settings**.
- 
Under **Settings**, go to**Billing & Usage**>**Usage-based features**.
- 
Under the **State**tab, click**Start free trial**.Once started, you cannot pause the trial. After 30 days, you must add a credit card or enterprise contract to continue. For information about how the trial period and billing work, refer to [dbt State trial and billing](/docs/deploy/dbt-state-trial).Extended trial for state-aware orchestration usersIf you're using state-aware orchestration prior to June 1, 2026, your dbt State trial will be extended until the billing period begins on September 1, 2026. If the extension isn’t applied to your account, contact your account team. 
- 
Review and agree to the terms of service. 
- 
Click **Start 30-day trial**.
- 
Click **Enable dbt State**.
- 
Select the jobs to enable dbt State for. You can either enable: - **By environment**: Enables dbt State on all existing jobs within the selected environment at once. New deploy jobs created in that environment will have dbt State enabled automatically.
- **By specific jobs**: Enables dbt State on individual jobs. To enable it on additional jobs later, refer to- [Enabling dbt State on individual jobs](/docs/deploy/dbt-state-enable-jobs).
 
- 
Click **Enable dbt State**.

For next steps, see:

- 
Navigate to your project: `cd to/your/project`
- 
Log in to dbt State: `dbt login`This opens a browser window where you can log in with your dbt platform account or the [standalone dbt State app](https://app.state.dbt.com). For details on authentication behavior and how it affects`user_settings.yml``dbt login`with dbt State

dbt State is now enabled and will run automatically on every `dbt run` or `dbt build`.

You can also enable or disable dbt State per run using [CLI flags](/reference/global-configs/about-global-configs): `--manage-state` or `--no-manage-state`, or set the `DBT_ENGINE_MANAGE_STATE` environment variable.

To enable dbt State for everyone on your project, add [ manage_state: true](/reference/global-configs/about-global-configs) to the 

`flags:` block in `dbt_project.yml`:```
flags:
  manage_state: true
```
dbt State is available as a plugin for dbt Core v1.7+. If you are running on dbt Core v1.9 or older, we encourage you to upgrade to a [more recent version with ongoing support](/docs/dbt-versions#latest-releases).

To install the plugin:

- 
Navigate to your project: `cd to/your/project`
- 
Create and activate a virtual environment: `python3 -m venv .venv`
 source .venv/bin/activate
- 
Install the dbt State plugin: `pip install dbt-state`

dbt State is now enabled. The first time you execute `dbt run` or `dbt build`, a browser window opens where you can log in with your dbt platform account or the [standalone dbt State app](https://app.state.dbt.com). After authenticating, dbt State runs automatically on every `dbt run` or `dbt build`.

The CLI flags `--manage-state` and `--no-manage-state` are not available in older dbt Core versions. Use the environment variable (`DBT_ENGINE_ENABLE_STATE`) or project flag (`enable_state`) to enable or disable dbt State.

To see how dbt State optimizes your runs, refer to [dbt State usage examples](/docs/deploy/dbt-state-examples).

## Configuring lag tolerance

Lag tolerance allows you to set a tolerance level for older data at the project, environment, or model level. If not configured, `lag_tolerance` defaults to `45m`. We recommend starting with the following Jinja expression:

```
models:
  +state:
    lag_tolerance: "{{ '4h' if target.name == 'prod' else '7d' }}"
```
In this example, models in the `prod` target rebuild only when upstream data is more than 4 hours old. In all other environments, models wait 7 days before rebuilding.

For more details, refer to the [ lag_tolerance config reference](/reference/resource-configs/lag-tolerance).

## Inviting team members

The more team members you have using dbt State, the better it gets; more team members means more opportunities to clone existing nodes rather than rebuilding them.

- **For**: Click the invite link in the upper-right corner of the- [standalone app](https://app.state.dbt.com)users- **Users**page.
- **For dbt platform users**: Have your colleagues run- `dbt login`

## Debugging dbt State

If dbt State is behaving unexpectedly, you can prepend your run command with the `DBT_ENGINE_MANAGE_STATE` environment variable to isolate the issue:

```
DBT_ENGINE_MANAGE_STATE=0 dbt run --target dev --select "customers"
```
## Next steps

- [Migrate from state-aware orchestration](/docs/deploy/dbt-state-migration)
- `dbt login`with dbt State
- [Configure deferral](/docs/deploy/dbt-state-deferral)
- [Non-interactive environment setup](/docs/deploy/dbt-state-cicd)
- [dbt State configs](/reference/resource-configs/dbt-state-configs)

## Was this page helpful?

This site is protected by reCAPTCHA and the Google [Privacy Policy](https://policies.google.com/privacy) and [Terms of Service](https://policies.google.com/terms) apply.

# Citations

1. Source page: https://docs.getdbt.com/docs/deploy/dbt-state-setup
