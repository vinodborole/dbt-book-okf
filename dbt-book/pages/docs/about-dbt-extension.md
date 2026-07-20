---
type: Web Page
title: About the dbt VS Code extension | dbt Developer Hub
description: Bring all the speed and power of the self-hosted dbt Fusion engine to
  your local dbt development workflow.
resource: https://docs.getdbt.com/docs/about-dbt-extension
timestamp: '2026-07-20T08:36:39.138771+00:00'
---

# About the dbt VS Code extension [Preview](https://docs.getdbt.com/docs/dbt-versions/product-lifecycles)

The dbt VS Code extension brings a hyper-fast, intelligent, and cost-efficient dbt development experience to VS Code. This is the only way to enjoy all the power of the dbt Fusion engine while developing with a self-hosted installation.

- *Save time and resources*with near-instant parsing, live error detection, powerful IntelliSense capabilities, and more.
- *Stay in flow*with a seamless, end-to-end dbt development experience designed from scratch for local dbt development.

The dbt VS Code extension is available in the [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=dbtLabsInc.dbt). *Note, this is a public preview release. Behavior may change ahead of the broader generally available (GA) release.*

The dbt VS Code extension is only compatible with the dbt Fusion engine, but not with dbt Core.

Check out the [Fusion quickstart guide](/guides/fusion?step=1) to try the dbt VS Code extension in action.

## Navigating the dbt extension

Once the dbt VS Code extension has been installed, several visual enhancements will be added to your IDE to help you navigate the features and functionality. To read more about the features and functionality, see the [dbt extension features](/docs/dbt-extension-features).

Check out the following video to see the features and functionality of the dbt VS Code extension:

### Sign in and feature access

After you install the dbt VS Code extension, all [features](/docs/dbt-extension-features) are available for 14 days with no registration! After that, [register](/docs/sign-in-dbt-extension) for a free dbt platform account to keep using advanced features. Previously only registered users had access to the dbt VS Code extension.

Without registration, the vast majority of features continue to work. Only advanced features prompt you to register or sign-in to an existing account after the trial period ends.

If your project uses `static_analysis: strict` in `dbt_project.yml` or you pass `--static-analysis strict` at runtime, registration for a dbt platform account is required regardless of the trial status.

Refer to [VS Code extension features](/docs/fusion/fusion-availability?version=1.13#dbt-vs-code-extension-features) for the full list of features and their availability.

Authentication is handled by [ dbt login](/reference/commands/login), so your login state is shared across the CLI, dbt VS Code extension, dbt State (if you log in using dbt platform). Go through the 

[get started wizard](/docs/install-dbt-extension#getting-started)or run

`dbt login` from your terminal, then restart or reload VS Code. The extension detects your login automatically.### The dbt extension menu

The dbt logo on the sidebar (or the **dbt Extension** text on the bottom tray) launches the main menu for the extension. This menu contains helpful information and actions you can take:

- **Get started button:**Launches the- [Fusion upgrade](/docs/upgrade-to-fusion-extension)workflow.
- **Extension info:**Information about the extension, Fusion, and your dbt project. Includes configuration options and actions.
- **Help:**Quick links to support, bug submissions, and documentation.

### Caching

The dbt extension caches important schema information from your data warehouse to improve speed and performance. This will automatically update over time, but if recent changes have been made that aren't reflected in your project, you can manually update the schema information:

- Click the **dbt logo**on the sidebar to open the menu.
- Expand the **Extension info**section and location the**Actions**subsection.
- Click **Clear Cache**to update.

## Using the extension

Your dbt environment must be using the dbt Fusion engine in order to use this extension. See [the Fusion documentation](/docs/fusion) for more on eligibility and upgrading.

Once installed, the dbt extension automatically activates when you open any `.sql` or `.yml` file inside of a dbt project directory.

## Configuration

After installation, you may want to configure the extension to better fit your development workflow:

- Open the VS Code settings by pressing `Ctrl+,`(Windows/Linux) or`Cmd+,`(Mac).
- Search for `dbt`. On this page, you can adjust the extension’s configuration options to fit your needs.

## Known limitations

The following are currently known limitations of the dbt extension:

- 
**Remote development:**The dbt extension does not yet support remote development sessions over SSH. Support will be added in a future release. For more information on remote development, refer to[Supporting Remote Development and GitHub Codespaces](https://code.visualstudio.com/api/advanced-topics/remote-extensions)and[Visual Studio Code Server](https://code.visualstudio.com/docs/remote/vscode-server).
- 
**Working with YAML files:**Today, the dbt extension has the following limitations with operating on YAML files:- Go-to-definition is not supported for nodes defined in YAML files (like snapshots).
- Renaming models and columns will not update references in YAML files.
- Future releases of the dbt extension will address these limitations.
 
- 
**Renaming models:**When you rename a model file, the dbt extension applies edits to update all`ref()`calls that reference the renamed model. Due to limitations of VS Code's Language Server Client, the extension can't auto-save these edited files. As a result, renaming a model file may cause compiler errors in your project. To fix these errors, either manually save each file that the dbt extension edited, or click**File**-->**Save All**to save all edited files.
- 
**Using Cursor's Agent mode:**When using the dbt extension in Cursor, lineage visualization works best in Editor mode and doesn't render in Agent mode. If you're working in Agent mode and need to view lineage, switch to Editor mode to access the full lineage tab functionality.

### Extension conflicts

The extension may occasionally conflict with other VS Code extensions that provide similar services (such as code validation). You may need to disable these third-party extensions while working with the dbt extension.

**YAML by Red Hat:**

The YAML extension by Red Hat may erroneously flag some keys (such as `static_analysis`) in dbt YAML files as invalid in the IDE.

To solve this issue, do one of the following:

- (Recommended) Disable the Red Hat YAML extension while working with the dbt extension.
- Add the following configuration to your VS Code `settings.json`file:This could disable`"yaml.schemas": {`
 "Core/dbtschema.json": "data/dbt/models/**/schema.yml",
 "": "data/dbt/dbt_project.yml"
 },*all*use of the schema store, resulting in unintended consequences.

## dbt Wizard

The dbt VS Code extension and [dbt Wizard](/docs/dbt-ai/wizard-quickstart) are designed to work together. The extension, powered by the dbt Fusion engine, gives you fast parsing, inline error detection, and IntelliSense. [dbt Wizard](/docs/dbt-ai/wizard-quickstart) adds an AI layer on top — one that works with a live understanding of your project through dbt's [native metadata engine](/docs/dbt-ai/about-dbt-ai), a structured index of your [lineage](/docs/explore/explore-projects), model health, test coverage, and semantic definitions.

- **Build and refactor from natural language**: Describe what you want, review the diff, approve or redirect before anything is saved.
- **Validate changes before they land**: The agent compiles and runs against your warehouse in a tight loop — not just editor linting.
- **Work with your full project map**: Traverse the- [DAG](/docs/explore/explore-projects), understand downstream impact, and keep tests and YAML in sync as models change.

For data practitioners, combining the extension's Fusion-powered editor experience with dbt Wizard's project-aware agent means less manual YAML, fewer context switches, and faster iteration on complex modeling work. See [dbt Wizard quickstart](/docs/dbt-ai/wizard-quickstart) to get started.

## Support

dbt platform customers can contact dbt Labs support at [support@getdbt.com](mailto:support@getdbt.com). You can also get in touch with us by reaching out to your Account Manager directly.

For organizations that are not customers of the dbt platform, the best place for questions and discussion is the [dbt Community Slack](https://www.getdbt.com/community/join-the-community).

We welcome feedback as we work to continuously improve the extension, and would love to hear from you!

For more information regarding support and acceptable use of the dbt VS Code extension, refer to our [Acceptable Use Policy](https://www.getdbt.com/dbt-assets/vscode-plugin-aup).

See the [Hybrid development with dbt platform  and Fusion](/guides/fusion-platform-local-workflow) guide for how to keep credentials, environment variables, and Fusion versions in sync between your local extension and dbt platform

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

1. Source page: https://docs.getdbt.com/docs/about-dbt-extension
