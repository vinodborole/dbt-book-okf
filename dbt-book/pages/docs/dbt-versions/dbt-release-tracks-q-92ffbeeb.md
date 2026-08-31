---
type: Web Page
title: Release tracks in dbt platform | dbt Developer Hub
description: Learn how to get automatic upgrades to dbt in the dbt platform. Access
  new features and enhancements as soon as they become available.
resource: https://docs.getdbt.com/docs/dbt-versions/dbt-release-tracks?version=2.0
timestamp: '2026-08-31T12:02:36.702022+00:00'
---

# Release tracks in dbt platform

Since May 2024, new capabilities in the dbt framework are delivered continuously to dbt. Your projects and environments are upgraded automatically on a cadence that you choose, depending on your dbt plan.

Previously, customers would pin to a minor version of dbt Core, and receive only patch updates during that specific version's active support period. Release tracks ensure that your project stays up-to-date with the modern capabilities of dbt and recent versions of dbt Core.

This will require you to make one final update to your current jobs and environments. When that's done, you'll never have to think about managing, coordinating, or upgrading dbt versions again.

By moving your environments and jobs to release tracks you can get all the functionality in dbt as soon as it's ready. On the **Latest** release track, this includes access to features *before* they're available in final releases of dbt Core OSS.

## Which release tracks are available?

### Fusion release tracks

The dbt platform has four Fusion release tracks available to give you control over stability vs. velocity.

`Fusion Stable` is the default for all new Fusion-powered projects.

| Release track | Cadence | Description | [Plan availability](https://www.getdbt.com/pricing) | API value | 
|---|---|---|---|---|
| **Fusion Nightly** | Nightly | The latest nightly build. Includes early access to new features. | All plans | `fusion-nightly` | 
| **Fusion Stable** (default) | Weekly | A weekly release that balances stability and feature access. | All plans | `fusion-stable` | 
| **Fusion Extended** | Monthly | The previous month's final Fusion Stable release. Designed for those who want maximum stability and additional testing time. | Enterprise, Enterprise+ | `fusion-extended` | 
| **Fusion Fallback** | Monthly | The previous month's Fusion Extended release. Emergency rollback option for account admins. | Enterprise+ | `fusion-fallback` | 

### dbt Core release tracks

| Release track | Description | Plan availability | API value | 
|---|---|---|---|
| **Latest** | Provides a continuous release of the latest functionality in the dbt platform . Includes early access to new features of the dbt framework before they're available in dbt Core. | All plans | `latest` | 
| **Compatible** | Provides a monthly release aligned with the most recent open source versions of dbt Core and adapters, plus functionality exclusively available in the dbt platform. See [Compatible track changelog](/docs/dbt-versions/compatible-track-changelog) for more information. | Starter, Enterprise, Enterprise+ | `compatible` | 
| **Extended** | The previous month's **Compatible** release. | Enterprise, Enterprise+ | `extended` | 
| **Fallback** | The previous month's **Extended** release. | Enterprise+ | `fallback` | 

To configure an environment in the [dbt Admin API](/docs/dbt-apis/admin-api) or [Terraform](https://registry.terraform.io/providers/dbt-labs/dbtcloud/latest) to use a release track, set `dbt_version` to the release track name:

- `fusion-nightly`
- `fusion-stable` (formerly`latest-fusion` )
- `fusion-extended`
- `fusion-fallback`
- `latest`
- `compatible`
- `extended`

## Which release track should I choose?

### Fusion release tracks

Choose **Fusion Stable** (the default for new projects) for a weekly release cadence that balances stability and feature access. This is the recommended starting point for most customers migrating to dbt Fusion engine.

Choose **Fusion Nightly** if you want the latest features and are comfortable with a daily release cadence. This track ideal for teams prioritizing the most recent features.

Choose **Fusion Extended** if your team needs maximum stability and more time to test before updates roll out. This track generally lags Fusion Stable by one month and is available for Enterprise and Enterprise+ accounts.

Choose **Fusion Fallback** as an emergency measure only. This is a temporary rollback option for Enterprise+ accounts, not for ongoing use.

Account admins can set the org-wide default release track for new projects via a toggle in **Account Settings**. Individual project owners can then override that default per environment.

### dbt release tracks

Choose the **Latest** release track to continuously receive new features, fixes, performance improvements — latest & greatest dbt. This is the default for all customers on dbt.

Choose the **Compatible** and **Extended** release tracks if you need a less-frequent release cadence, the ability to test new dbt releases before they go live in production, and/or ongoing compatibility with the latest open source releases of dbt Core.

### Using the Fallback release track

The **Fallback** release track provides an emergency rollback option for account admins if you suspect a regression in the "Extended" track. This is available only for dbt Fusion engine in Enterprise+ accounts.

1. Go to **Account settings**
2. Click the **Fallback** release track button in the dbt platform interface. This is not accessible through environment settings.
3. Fill in the details in the **Revert to Fallback** pop-up to confirm and share information with dbt Support.

Switching to **Fallback** alerts the dbt Support team, who may reach out to help resolve the issue. This track is meant only as a temporary safety option to unblock you and not for ongoing use. Return to "Extended" or "Stable" (Fusion) / "Compatible" (dbt Core) once the issue is resolved.

### Common architectures

#### Fusion release tracks

**Default** — All plans

- Prioritize a weekly release cadence that balances stability and new features
- Leave all environments on the **Fusion Stable** release track (default for new projects at GA)

**Velocity-focused** — All plans

- Prioritize immediate access to the latest Fusion features and fixes
- Configure all environments to use the **Fusion Nightly** release track

**Cautious** — Enterprise, Enterprise+

- Prioritize maximum stability and additional testing time
- Configure production environments to use **Fusion Extended** (one month behind Stable)
- Configure development environments to use **Fusion Stable** so developers get access to upcoming changes before they reach production

#### dbt release tracks

**Default** — Majority of customers on all plans

- Prioritize immediate access to fixes and features
- Leave all environments on the **Latest** release track (default configuration)

**Hybrid** — Starter, Enterprise, Enterprise+

- Prioritize ongoing compatibility between dbt and dbt Core for development & deployment using both products in the same dbt projects
- Configure all environments to use the **Compatible** release track
- Understand that new features will not be available until they are first released in dbt Core OSS (several months after the **Latest** release track)

**Cautious** — Enterprise, Enterprise+, Business Critical

- Prioritize "bake in" time for new features & fixes
- Configure development & test environments to use the **Compatible** release track
- Configure pre-production & production environments to use the **Extended** release track
- Understand that new features will not be available until *a month after* they are first released in dbt Core OSS and the Compatible track. Developers (on**Compatible** ) will get access to new features before they can leverage those capabilities in production (on**Extended** ), and must be mindful of the additional delay.

**Virtual Private dbt or Single Tenant**

- Changes to all release tracks roll out as part of dbt instance upgrades once per week

## Upgrading from older versions

### How to upgrade

If you regularly develop your dbt project in dbt, and you're still running on a legacy version of dbt Core, dbt Labs recommends that you try upgrading your project in a development environment. [Override your dbt version in development](/docs/dbt-versions/upgrade-dbt-platform-version#override-dbt-version). Then, launch the Studio IDE or dbt platform CLI and do your development work as usual. Everything should work as you expect.

If you do see something unexpected or surprising, revert back to the previous version and record the differences you observed. [Contact dbt support](/docs/dbt-support#dbt-cloud-support) with your findings for a more detailed investigation.

Next, we recommend that you try upgrading your project’s [deployment environment](/docs/dbt-versions/upgrade-dbt-platform-version#environments). If your project has a [staging deployment environment](/docs/deploy/deploy-environments#staging-environment), upgrade and try working with it for a few days before you proceed with upgrading the production environment.

If your organization has multiple dbt projects, we recommend starting your upgrade with projects that are smaller, newer, or more familiar for your team. That way, if you do encounter any issues, it'll be easier and faster to troubleshoot those before proceeding to upgrade larger or more complex projects.

### Considerations

To learn more about how dbt Labs deploys stable dbt upgrades in a safe manner to dbt, we recommend that you read our blog post: [How we're making sure you can confidently switch to the "Latest" release track in dbt](/blog/latest-dbt-stability).

If you're running dbt version 1.6 or older, please know that your version of dbt Core has reached [end-of-life (EOL)](/docs/dbt-versions#eol-version-support) and is no longer supported. We strongly recommend that you update to a newer version as soon as reasonably possible.

dbt Labs has extended the critical support period of dbt Core v1.7 for dbt Enterprise-tier customers to March 2025. At that point, we will be encouraging all customers to select a Release Track for ongoing updates in dbt.

If you have comments or concerns, we’re happy to help. If you’re an existing dbt customer, you may reach out to your account team or [contact support](/docs/dbt-support#dbt-cloud-support).

## Was this page helpful?

This site is protected by reCAPTCHA and the Google [Privacy Policy](https://policies.google.com/privacy) and [Terms of Service](https://policies.google.com/terms) apply.

# Citations

1. Source page: https://docs.getdbt.com/docs/dbt-versions/dbt-release-tracks?version=2.0
