---
type: Web Page
title: Supported features | dbt Developer Hub
description: Feature support and parity information for the dbt Fusion engine.
resource: https://docs.getdbt.com/docs/fusion/supported-features
timestamp: '2026-07-09T12:17:13.936187+00:00'
---

# Supported features

Learn about the features supported by the dbt Fusion engine, including requirements and limitations.

## Requirements

To use Fusion in your dbt project you must:

- Use a supported adapter and authentication method:
- Be able to run your project on the latest version of dbt Core with no deprecation warnings or errors.
- Migrate your Semantic Layer configurations to the [latest YAML spec](/docs/build/latest-metrics-spec).

## Parity with dbt Core

Our goal is for the dbt Fusion engine to support all capabilities of the dbt Core v1 framework, and then some. Fusion already supports many of the capabilities in dbt Core v1.11, and we're working fast to add more.

Note that we have removed some deprecated features and introduced more rigorous validation of erroneous project code. Refer to the [Upgrade guide](/docs/dbt-versions/core-upgrade/upgrading-to-v2) for details.

[dbt Core v2](/docs/dbt-versions/core-upgrade/upgrading-to-v2) is the next major version of dbt Core, built on the Fusion runtime and released as open source under Apache 2.0. It is currently in alpha.

## Features and capabilities

dbt Fusion engine (built on Rust) gives your team up to 30x faster performance and comes with different features depending on where you use it.

- It powers both *engine-level*improvements (like faster compilation and incremental builds) and*editor-level*features (like IntelliSense, hover info, and inline errors) through the LSP through the dbt VS Code extension.
- To learn about the LSP features supported across the dbt platform, refer to [About dbt LSP](/docs/about-dbt-lsp).
- To stay up-to-date on the latest features and capabilities, check out the [Fusion diaries](https://github.com/dbt-labs/dbt-fusion/discussions).

dbt Core v1 (built on Python) supports SQL rendering but lacks SQL parsing and modern editor features powered by dbt Fusion engine and the LSP. dbt Core v2 (built on Rust, open source) adds static analysis and select Fusion engine capabilities.

dbt platform customers using Fusion can [develop across multiple development surfaces](/docs/fusion/fusion-availability), including  Studio IDE and VS Code with the dbt extension.

dbt platform [features](/docs/platform/about-platform/dbt-platform-features) (like [Advanced CI](/docs/deploy/advanced-ci), [dbt Mesh](/docs/mesh/about-mesh), and more) are available regardless of which surface you use, depending on your [dbt plan](https://www.getdbt.com/pricing).

If you're not sure what features are available in Fusion, the dbt VS Code extension, Fusion-CLI, or more, the following table focuses on Fusion-powered options.

In this table, self-hosted means it's open-source/source-available and runs on your own infrastructure; dbt platform is hosted by dbt Labs and includes platform-level features.

✅ = Available | 🟡 = Partial/at compile-time only | ❌ = Not available | Coming soon = Not yet available

| Loading table... | 

For a full reference of Snowflake functions supported in Fusion, refer to [Snowflake function support](/reference/resource-configs/snowflake-function-support).

1 Support for other dbt platform and LSP features, like Column-level lineage, is coming soon. See [About LSP](/docs/about-dbt-lsp) for a more detailed comparison of dbt development environments.

2 The [dbt VS Code extension](/docs/about-dbt-extension) is usable in VS Code, Cursor, Windsurf, and other VS Code–based editors.

#### Additional considerations

Here are some additional considerations if using the Fusion CLI without the VS Code extension or the VS Code extension without the Fusion CLI. Some dbt VS Code extension features require you to sign in to or register for a dbt platform account.

- **Fusion CLI**(- [binary](/blog/dbt-fusion-engine-components))- Free to use and runs on the dbt Fusion engine
- Benefits from Fusion engine's performance for `parse`,`compile`,`build`, and`run`, but*doesn't*include LSP[features](/docs/dbt-extension-features)like autocomplete, hover insights, lineage, and more.
- Requires `profiles.yml`only (no`dbt_cloud.yml`).
 
- **dbt VS Code extension**- Free to use and runs on the dbt Fusion engine.
- dbt VS Code extension features are available to all users for 14 days. After the 14-day period, sign in or register for a dbt platform account from the dbt VS Code extension to keep using advanced capabilities.
- Unregistered users can continue using core editing and build workflows without signing in.
- Existing registered dbt VS Code extension users keep access to registration-required features automatically.
- Benefits from Fusion engine's performance for `parse`,`compile`,`build`, and`run`, and includes LSP[features](/docs/dbt-extension-features)like autocomplete, hover insights, lineage, and more.
- Capped at 15 users per organization. See the [acceptable use policy](https://www.getdbt.com/dbt-assets/vscode-plugin-aup)for more information.
- If you already have a dbt platform user account (even if a trial expired), sign in with the same email. Unlock or reset it if locked. If you don't have an account, create one from the login page.
- Requires both `profiles.yml``dbt_cloud.yml`
 

## Limitations

If your project is using any of the features listed in the following table, you can use Fusion, but you won't be able to fully migrate all your workloads because you have:

- Models that leverage specific materialization features may be unable to run or may be missing some desirable configurations.
- Tooling that expects dbt Core's exact log output. Fusion's logging system is currently unstable and incomplete.
- Workflows built around complementary features of the dbt platform (like model-level notifications) that Fusion does not yet support.
- When using the dbt VS Code extension in Cursor, lineage visualization works best in Editor mode and doesn't render in Agent mode. If you're working in Agent mode and need to view lineage, switch to Editor mode to access the full lineage tab functionality.

We have been moving quickly to implement many of these features ahead of General Availability. Read more about [the path to GA](/blog/dbt-fusion-engine-path-to-ga), and track our progress in the [ dbt-fusion milestones](https://github.com/dbt-labs/dbt-fusion/milestones).

| Loading table... | 

## Package support

To determine if a package is compatible with the dbt Fusion engine, visit the [dbt package hub](https://hub.getdbt.com/) and look for the Fusion-compatible badge, or review the package's [ require-dbt-version configuration](/reference/project-configs/require-dbt-version#pin-to-a-range).

- 
Packages with a `require-dbt-version`that equals or contains`2.0.0`are compatible with Fusion. For example,`require-dbt-version: ">=1.10.0,<3.0.0"`.Even if a package doesn't reflect compatibility in the package hub, it may still work with Fusion. Work with package maintainers to track updates, and [thoroughly test packages](https://docs.getdbt.com/guides/fusion-package-compat?step=5)that aren't clearly compatible before deploying.
- 
Package maintainers who would like to make their package compatible with Fusion can refer to the [Fusion package upgrade guide](/guides/fusion-package-compat)for instructions.

Fivetran package considerations:

- The Fivetran `source`and`transformation`packages have been combined into a single package.
- If you manually installed source packages like `fivetran/github_source`, you need to ensure`fivetran/github`is installed and deactivate the transformation models.

#### Package compatibility messages

`dbt-autofix` logsFusion warnings and `dbt-autofix` logs may show different messages about package compatibility.

If you use [ dbt-autofix](https://github.com/dbt-labs/dbt-autofix) while upgrading to Fusion in the Studio IDE or dbt VS Code extension, you may see different messages about package compatibility between 

`dbt-autofix` and Fusion warnings.Here's why:

- Fusion warnings are emitted based on a package's `require-dbt-version`and whether`require-dbt-version`contains`2.0.0`.
- Some packages are already Fusion-compatible even though package maintainers haven't yet updated `require-dbt-version`.
- `dbt-autofix`knows about these compatible packages and will not try to upgrade a package that it knows is already compatible.

This means that even if you see a Fusion warning for a package that `dbt-autofix` identifies as compatible, you don't need to change the package.

The message discrepancy is temporary while we implement and roll out `dbt-autofix`'s enhanced compatibility detection to Fusion warnings.

Here's an example of a Fusion warning in the Studio IDE that says a package isn't compatible with Fusion but `dbt-autofix` indicates it is compatible:

```
dbt1065: Package 'dbt_utils' requires dbt version [>=1.30,<2.0.0], but current version is 2.0.0-preview.72. This package may not be compatible with your dbt version. dbt(1065) [Ln 1, Col 1]
```
## More information about Fusion

Fusion marks a significant update to dbt. While many of the workflows you've grown accustomed to remain unchanged, there are a lot of new ideas, and a lot of old ones going away. The following is a list of the full scope of our current release of the Fusion engine, including implementation, installation, deprecations, and limitations:

- [About the dbt Fusion engine](/docs/fusion/about-fusion)
- [About the dbt extension](/docs/about-dbt-extension)
- [New concepts in Fusion](/docs/fusion/new-concepts)
- [Supported features matrix](/docs/fusion/supported-features)
- [Installing Fusion CLI](/docs/local/install-dbt?version=2)
- [Installing VS Code extension](/docs/install-dbt-extension)
- [Fusion release track](/docs/dbt-versions/upgrade-dbt-platform-version#dbt-fusion-engine)
- [Quickstart for Fusion](/guides/fusion?step=1)
- [Upgrade guide](/docs/dbt-versions/core-upgrade/upgrading-to-v2)
- [Fusion license agreement](https://www.getdbt.com/dbt-fusion-engine-license-agreement)

## Was this page helpful?

This site is protected by reCAPTCHA and the Google [Privacy Policy](https://policies.google.com/privacy) and [Terms of Service](https://policies.google.com/terms) apply.

# Citations

1. Source page: https://docs.getdbt.com/docs/fusion/supported-features
