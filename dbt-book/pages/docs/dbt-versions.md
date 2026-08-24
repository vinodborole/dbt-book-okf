---
type: Web Page
title: About dbt versions | dbt Developer Hub
description: Learn about semantic versioning for dbt engines, and how long those versions
  are supported.
resource: https://docs.getdbt.com/docs/dbt-versions
timestamp: '2026-08-24T06:33:53.608046+00:00'
---

# About dbt versions

v2 is the current generation of dbt — installing or upgrading gives you dbt Fusion engine, the default experience. dbt Core 2.0 is the Apache 2.0 foundation underneath Fusion. dbt Core v1.x (Python-based, open-source) remains on the 1.x series and follows semantic versioning; v2 uses the 2.x series. This page covers versioning for local dbt installations.

If you're using the dbt platform (including the dbt CLI), you don't need to manage dbt versions yourself. [Release tracks](/docs/dbt-versions/dbt-release-tracks) automatically keep you up to date and provide early access to new features.

## dbt Fusion engine versioning

The dbt Fusion engine uses semantic versioning starting with version 2.0. To install or update Fusion, see [Install dbt](/docs/local/install-dbt?version=2).

### Semantic versioning

Fusion follows [semantic versioning](https://semver.org/):

- **Major versions** (for example, v2 to v3) may include breaking changes. Deprecated functionality will stop working.
- **Minor versions** (for example, v2.0 to v2.1) add features and are backwards compatible. They will not break project code that relies on documented functionality.
- **Patch versions** (for example, v2.0.0 to v2.0.1) include fixes only: bug fixes, security fixes, or installation fixes.

### Release channels

Fusion is distributed through release channels during the preview period:

| Channel | Description | Stability | 
|---|---|---|
| `latest` | The stable, "known good" version | ✅ Recommended for most users | 
| `canary` | The latest officially released version | ⚠️ Most recent stable version but still undergoing thorough testing | 
| `dev` | The latest development build | ❌ May not have passed all tests | 

Run `dbt system update` to get the latest stable release, or specify a channel with `dbt system update --version canary`.

For current versions and release history, see [Fusion releases](/docs/fusion/fusion-releases).

### Checking your version

Run `dbt --version` to check your installed version:

```
$ dbt --version
dbt Fusion 2.0.0-preview.126
```
### Further reading

- [Install Fusion](/docs/local/install-dbt?version=2) : Install or update the dbt Fusion engine.
- [Fusion releases](/docs/fusion/fusion-releases) : View current versions and release history.
- [Get started with Fusion](/docs/fusion/get-started-fusion) : Learn about Fusion features and migration.

## dbt Core versioning

The dbt Core engine uses semantic versioning for the 1.x release series. To install or update dbt Core, see [Install dbt](/docs/local/install-dbt?version=1).

- **[Active](/docs/dbt-versions#current-version-support)** : In the first few months after a minor version's initial release, we patch it with bugfix releases. These include fixes for regressions, new bugs, and older bugs / quality-of-life improvements. We implement these changes when we have high confidence that they're narrowly scoped and won't cause unintended side effects.
- **[Critical](/docs/dbt-versions#current-version-support)** : When a newer minor version ships, the previous one transitions to "Critical Support" for the remainder of its one-year window. Patches during this period are limited to critical security and installation fixes. After the one-year window ends, the version reaches end of life.
- **[End of Life](/docs/dbt-versions#end-of-life-versions)** : Minor versions that have reached EOL no longer receive new patch releases.
- **Deprecated** : dbt Core versions that are no longer maintained by dbt Labs, nor supported in the dbt platform.

### Latest releases

| dbt Core | Initial release | Support level and end date | 
|---|---|---|
| [**v2.0**](/docs/dbt-versions/core-upgrade/upgrading-to-v2) | Currently in [beta](/docs/dbt-versions/product-lifecycles) | TBD | 
| [**v1.12**](/docs/dbt-versions/core-upgrade/upgrading-to-v1.12) | Jul 16, 2026 | **Active support — July 15, 2027** | 
| [**v1.11**](/docs/dbt-versions/core-upgrade/upgrading-to-v1.11) | Dec 19, 2025 | **Critical support — Dec 18, 2026** | 
| [**v1.10**](/docs/dbt-versions/core-upgrade/upgrading-to-v1.10) | Jun 16, 2025 | Deprecated ⛔️ | 
| [**v1.9**](/docs/dbt-versions/core-upgrade/upgrading-to-v1.9) | Dec 9, 2024 | Deprecated ⛔️ | 
| [**v1.8**](/docs/dbt-versions/core-upgrade/upgrading-to-v1.8) | May 9, 2024 | Deprecated ⛔️ | 
| [**v1.7**](/docs/dbt-versions/core-upgrade/upgrading-to-v1.7) | Nov 2, 2023 | End of Life ⚠️ Deprecation date: January 31, 2027 | 
| [**v1.6**](</docs/dbt-versions/core-upgrade/Older versions/upgrading-to-v1.6>) | Jul 31, 2023 | End of Life ⚠️ Deprecation date: January 31, 2027 | 
| [**v1.5**](</docs/dbt-versions/core-upgrade/Older versions/upgrading-to-v1.5>) | Apr 27, 2023 | End of Life ⚠️ Deprecation date: January 31, 2027 | 
| [**v1.4**](</docs/dbt-versions/core-upgrade/Older versions/upgrading-to-v1.4>) | Jan 25, 2023 | End of Life ⚠️ Deprecation date: January 31, 2027 | 
| [**v1.3**](</docs/dbt-versions/core-upgrade/Older versions/upgrading-to-v1.3>) | Oct 12, 2022 | End of Life ⚠️ Deprecation date: January 31, 2027 | 
| [**v1.2**](</docs/dbt-versions/core-upgrade/Older versions/upgrading-to-v1.2>) | Jul 26, 2022 | Deprecated ⛔️ | 
| [**v1.1**](</docs/dbt-versions/core-upgrade/Older versions/upgrading-to-v1.1>) | Apr 28, 2022 | Deprecated ⛔️ | 
| [**v1.0**](</docs/dbt-versions/core-upgrade/Older versions/upgrading-to-v1.0>) | Dec 3, 2021 | Deprecated ⛔️ | 
| **v0.X** ⛔️ | (Various dates) | Deprecated ⛔️ | 

All functionality in dbt Core since the v1.7 release is available in [dbt release tracks](/docs/dbt-versions/dbt-release-tracks), which provide automated upgrades at a cadence appropriate for your team.

<sup>1</sup> Release tracks are required for the Developer and Starter plans on dbt. Accounts using older dbt versions will be migrated to the **Latest** release track.

For customers of dbt: dbt Labs strongly recommends migrating environments on older and unsupported versions to [release tracks](/docs/dbt-versions/dbt-release-tracks) or a supported version. On January 31, 2027, dbt Labs will deprecate dbt Core versions v1.3 through v1.7, removing them from availability in dbt platform.

### How dbt Core uses semantic versioning

dbt follows [semantic versioning](https://semver.org/):

- **Major versions** (for example, v1 to v2) may include breaking changes. Deprecated functionality will stop working.
- **Minor versions** (for example, v1.8 to v1.9) add features and are backwards compatible. They will not break project code that relies on documented functionality.
- **Patch versions** (for example, v1.8.0 to v1.8.1) include fixes only: bug fixes, security fixes, or installation fixes.

We are committed to avoiding breaking changes in minor versions for end users of dbt. There are two types of breaking changes that may be included in minor versions:

- 
Changes to the Python interface for adapter plugins. These changes are relevant only to adapter maintainers, and they will be clearly communicated in documentation and release notes. For more information, refer to [Build, test, document, and promote adapters guide](/guides/adapter-creation) .
- 
Changes to metadata interfaces, including [artifacts](/docs/deploy/artifacts) and[logging](/reference/events-logging) , signalled by a version bump. Those version upgrades may require you to update external code that depends on these interfaces, or to coordinate upgrades between dbt orchestrations that share metadata, such as[state-powered selection](/reference/node-selection/syntax#about-node-selection) .

### Adapter plugin versions

dbt releases `dbt-core` and adapter plugins (such as `dbt-snowflake`) independently. Their minor and patch version numbers may not match, but they coordinate through the `dbt-adapters` interface so you won't get a broken experience. For example, `dbt-core==1.8.0` can work with `dbt-snowflake==1.9.0`.

If you're building or maintaining an adapter, refer to the [adapter creation guide](/guides/adapter-creation) for details on the `dbt-adapters` interface.

Run `dbt --version` to check your installed versions:

```
$ dbt --version
Core:
  - installed: 1.8.0
  - latest:    1.8.0 - Up to date!
Plugins:
  - snowflake: 1.9.0 - Up to date!
```
You can also find the registered adapter version in [logs](/reference/global-configs/logs). For example, in `logs/dbt.log`:

```
[0m13:13:48.572182 [info ] [MainThread]: Registered adapter: snowflake=1.9.0
```
Refer to [Supported data platforms](/docs/supported-data-platforms) for the full list of adapters.

### Further reading

- [Choosing a dbt Core version in dbt](/docs/dbt-versions/upgrade-dbt-platform-version) : Learn how to use dbt Core versions in dbt.
- [Install dbt Core](/docs/local/install-dbt?version=1) : Install or update dbt Core.
- [`require-dbt-version`](/reference/project-configs/require-dbt-version) and[`dbt_version`](/reference/dbt-jinja-functions/dbt_version) : Restrict your project to work with a specific range of versions.

## End-of-life versions

On January 31, 2027, dbt Core versions v1.3-v1.7 will be deprecated and removed from availability in dbt platform. Upgrade any environments still on these versions to a supported version or a [release track](/docs/dbt-versions/dbt-release-tracks) before then.

Once a dbt version reaches end-of-life (EOL), it no longer receives patches, including for known bugs. We recommend upgrading to a newer version in [dbt](/docs/dbt-versions/upgrade-dbt-platform-version), [Fusion](/docs/local/install-dbt?version=2), or [dbt Core](/docs/local/install-dbt). All versions prior to v1.0 have been deprecated.

## Current version support

dbt supports each minor version (for example, v1.8) for *one year* from its initial release. During that window, we release patches with bug fixes and security updates. When we refer to a minor version, we mean its latest available patch (v1.8.x).

After a newer minor version ships, the previous one transitions to **critical support** (security and installation fixes only) for the remainder of its one-year window. After the one-year window ends, the version reaches **end of life** and no longer receives patches.

While a minor version is officially supported:

- You can use it in dbt. For more on dbt versioning, see [Choosing a dbt version](/docs/dbt-versions/upgrade-dbt-platform-version) .
- You can select it from the version dropdown on this website to see documentation that is accurate for use with that minor version.

## Upgrading

Upgrade to new patch versions as soon as they're available. Upgrade to new minor versions when you're ready because you can only get some features and fixes on the latest minor version.

dbt makes all versions available as prereleases before the final release. For minor versions, we aim to release one or more betas 4+ weeks before the final release so you can try new features and share feedback. Release candidates are available about two weeks before the final release for testing in production-like environments. Refer to the [`dbt-core` milestones](https://github.com/dbt-labs/dbt-core/milestones) for details.

## Was this page helpful?

This site is protected by reCAPTCHA and the Google [Privacy Policy](https://policies.google.com/privacy) and [Terms of Service](https://policies.google.com/terms) apply.

# Citations

1. Source page: https://docs.getdbt.com/docs/dbt-versions
