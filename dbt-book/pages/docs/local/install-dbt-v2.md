---
type: Web Page
title: Install dbt open source v2 | dbt Developer Hub
description: Install open source dbt v2, the open-source foundation behind Fusion.
resource: https://docs.getdbt.com/docs/local/install-dbt-v2
timestamp: '2026-08-31T12:02:36.702022+00:00'
---

# Install dbt open source v2

dbt Core 2.0 is under active development and not recommended for production use. Features and APIs may change before the stable release.

dbt Core 2.0 is the open-source foundation behind Fusion, licensed under Apache 2.0. Most users don't need this page — [install dbt normally](/docs/local/install-dbt) with the standard instructions. This page is for organizations that require the Apache 2.0 codebase specifically.

## Install

Install the dbt Core 2.0 prerelease with `pip`:

```
python -m pip install --pre dbt-core
```
Confirm the installed version begins with `2.`:

```
dbt --version
```
During beta, you must target either the pre-release version or an explicit pin. After install, immediately update to the most recent version:

Explicit pin:

`python -m pip install dbt-core==2.0.0-b2`

For adapter install details, refer to the [`dbt-core` repository](https://github.com/dbt-labs/dbt-core).

## What's included

- The open-source, Rust-based dbt runtime.
- The dbt project language and DAG semantics.
- The standard dbt command set (`run` ,`build` ,`test` ,`compile` ,`parse` , and more).

## What's not included

The [standard dbt install](/docs/local/install-dbt) gives you Fusion, which adds the following to dbt Core 2.0:

- SQL comprehension and static analysis
- LSP features (autocomplete, hover info, inline errors)
- `dbt lint` and error diagnostics
- dbt VS Code extension integration

For the full picture of what you get with dbt, refer to [Fusion availability](/docs/dbt/dbt-availability).

## Contributing

dbt Core 2.0 is developed in the open. To contribute, refer to the [`dbt-core` repository](https://github.com/dbt-labs/dbt-core) and its [CONTRIBUTING guide](https://github.com/dbt-labs/dbt-core/blob/HEAD/CONTRIBUTING.md), or ask in the [dbt Community](/community/resources/getting-help).

## License

dbt Core 2.0 is licensed under Apache 2.0. Refer to the [LICENSE file](https://github.com/dbt-labs/dbt-core/blob/HEAD/LICENSE) in the repository. Refer to [dbt licensing](/docs/dbt-licensing?version=2.0) for more info.

## Related

- [Install dbt](/docs/local/install-dbt) (standard install)
- [Upgrade to v2](/docs/dbt-versions/dbt-upgrade/upgrading-to-v2)
- [`dbt-core` repository on GitHub](https://github.com/dbt-labs/dbt-core)

## Was this page helpful?

This site is protected by reCAPTCHA and the Google [Privacy Policy](https://policies.google.com/privacy) and [Terms of Service](https://policies.google.com/terms) apply.

# Citations

1. Source page: https://docs.getdbt.com/docs/local/install-dbt-v2
