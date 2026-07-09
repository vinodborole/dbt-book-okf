---
type: Web Page
title: Install and configure the dbt VS Code extension | dbt Developer Hub
description: Installation instructions for the dbt extension.
resource: https://docs.getdbt.com/docs/install-dbt-extension?version=2.0
timestamp: '2026-07-09T12:17:13.936187+00:00'
---

# Install the dbt VS Code extension [Preview](https://docs.getdbt.com/docs/dbt-versions/product-lifecycles)

The dbt extension — available for [VS Code and Cursor](https://marketplace.visualstudio.com/items?itemName=dbtLabsInc.dbt&ssr=false#overview), and [Windsurf](https://open-vsx.org/extension/dbtLabsInc/dbt) — uses the dbt Fusion engine to make dbt development smoother and more efficient.

The dbt VS Code extension is compatible with the dbt Fusion engine. It isn't compatible with dbt Core.

This is the only official dbt Labs VS Code extension. Other extensions *can* work alongside the dbt VS Code extension, but they aren't tested or supported by dbt Labs. Read the [Fusion Diaries](https://github.com/dbt-labs/dbt-core/discussions/categories/announcements?discussions_q=is:open+diaries+category:Announcements) for the latest updates.

## Prerequisites

Before installing, review the [limitations](/docs/fusion/supported-features#limitations) page because some features don't support Fusion yet.

To use the extension, you need the following:

| Prerequisite | Details | 
|---|---|
| dbt Fusion engine | The dbt VS Code extension requires the dbt Fusion engine binary. The extension prompts you to install it, or you can [install it manually](#install-the-dbt-fusion-engine-from-the-command-line-if-you-havent-already). | 
| Project files | You need a `profiles.yml`file. You may also need afile for some dbt platform features or credential-based workflows. You don't need a dbt platform project to use the extension.`dbt_cloud.yml` | 
| Editor | [VS Code](https://code.visualstudio.com/),[Cursor](https://www.cursor.com/en), or[Windsurf](https://windsurf.com/editor). | 
| Operating system | macOS, Windows, or Linux. | 
| Local configuration(optional) | [Configure the extension](/docs/configure-dbt-extension)to mirror your dbt environment locally and set any environment variables required by your project. | 
| Project migration support(optional) | Use the Migrate dbt Core to Fusionagent skill or[run dbt-autofix](/guides/prepare-fusion-upgrade?step=5#what-the-autofix-tool-handles)to help resolve errors and deprecations before using Fusion. | 

## Install the extension

- 
In your editor, open the **Extensions**tab and search for`dbt`.
- 
Locate the extension from the publisher `dbtLabsInc`or`dbt Labs Inc`, then click**Install**.
- 
Open a dbt project in your editor. Make sure the project is added to your current workspace. 
- 
Confirm that the extension is active by checking for the **dbt Extension**label in the status bar. Hover over the label to view diagnostic information.
- 
After the extension activates, it automatically downloads the correct dbt Language Server (LSP) for your operating system. 
- 
If the dbt Fusion engine isn't installed, the extension prompts you to download and install it. Follow the notification steps, or [install it manually from the command line](#install-the-dbt-fusion-engine-from-the-command-line-if-you-havent-already).
- 
Run the VS Code extension [upgrade tool](/docs/upgrade-to-fusion-extension)to check whether your project is ready for Fusion and fix any errors or deprecations.
- 
Optional: [Configure your local environment](/docs/configure-dbt-extension)to mirror your dbt platform environment and[set environment variables](/docs/configure-dbt-extension#configure-environment-variables)required by your project.

You're ready to use the dbt extension. Next, you can:

- Follow the [getting started](#getting-started)workflow to finish setup.
- [Upgrade your project to Fusion](/docs/upgrade-to-fusion-extension)if you're migrating from dbt Core.
- [Sign in or register](/docs/sign-in-dbt-extension)for a dbt platform account to keep using advanced features after the 14-day trial.
- Review the [limitations and unsupported features](/docs/fusion/supported-features#limitations).

## Getting started

After the dbt Fusion engine and dbt VS Code extension are installed, the dbt logo appears in the sidebar. Click it to open the **Get started** panel.

The **Get started** panel is a persistent setup companion available in VS Code and Cursor. It monitors your environment and shows the most important next action. As new Fusion releases ship or your project changes, the panel resurfaces relevant steps automatically. For more details refer to [Upgrade to Fusion](/docs/upgrade-to-fusion-extension).

The panel guides you through:

- **Install or update dbt Fusion engine**: Detects whether the dbt Fusion engine binary is missing or outdated and installs or updates it with a single click.
- **Open project**: Checks for a- `dbt_project.yml`file in your workspace to confirm a valid dbt project is open before proceeding.
- **Check Fusion compatibility**: Guides you through upgrading your project to Fusion. You can choose between an agentic migration or manual CLI onboarding — refer to- [Upgrade to Fusion](/docs/upgrade-to-fusion-extension).
- **Register**: Confirms you've registered your email to use the extension beyond the 14-day trial period — refer to- [Sign in or register](/docs/sign-in-dbt-extension).

When all setup steps are complete, the panel shows a green **Extension setup complete** button.

## Next steps

Once you've installed the dbt VS Code extension, go to the next pages to get started:

- Review the [Upgrade to Fusion](/docs/upgrade-to-fusion-extension)page to ensure your dbt project is using the dbt Fusion engine.
- [Sign in or register](/docs/sign-in-dbt-extension)for a free dbt platform account to keep using advanced features after the 14-day trial.
- Review the [limitations and unsupported features](/docs/fusion/supported-features#limitations).

## Was this page helpful?

This site is protected by reCAPTCHA and the Google [Privacy Policy](https://policies.google.com/privacy) and [Terms of Service](https://policies.google.com/terms) apply.

# Citations

1. Source page: https://docs.getdbt.com/docs/install-dbt-extension?version=2.0
