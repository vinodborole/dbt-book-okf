---
type: Web Page
title: Overview of dbt Wizard | dbt Developer Hub
description: dbt Wizard is an AI agent purpose-built for governed data development
  in dbt — available in the dbt platform and from your terminal.
resource: https://docs.getdbt.com/docs/platform/wizard-overview
timestamp: '2026-08-17T06:30:52.316868+00:00'
---

# About dbt Wizard

Your personal dbt agent — wherever you work.

dbt Wizard is an AI agent purpose-built for governed data development in dbt. Unlike general-purpose coding agents, it understands your dbt project through a [native metadata engine](/docs/dbt-ai/wizard-how-it-works#native-metadata-engine) — a structured index of lineage, model health, tests, contracts, run results, and semantic definitions.

Think of it like a map of your city: dbt Wizard knows how everything connects before it starts, rather than walking every street to figure out the layout.

dbt Wizard comes with the following capabilities:

- **Project understanding:** A native dbt metadata engine for lineage, contracts, tests, and runtime context
- **Impact awareness:** Checks upstream and downstream dependencies before you change code
- **Safe validation:** Compiles and builds changes before review
- **Complete workflow:** Investigate, change, validate, and review in one place
- **Setup and governance:** Works out of the box with dbt governance built in

For recommended workflows on real project tasks — understanding a project, validating changes, debugging a failed job, and more — refer to [How to use dbt Wizard in your dbt project](/best-practices/how-to-use-wizard/wizard-1-intro).

## Use dbt Wizard

dbt Wizard is for anyone doing dbt development — from analytics engineers working in a self-hosted setup in the terminal to teams building in the dbt platform. You can use it in the platform with managed or bring-your-own-key (BYOK) credentials, or in the terminal with your own key, with or without a dbt platform account.

dbt Wizard is data warehouse agnostic and works with both the [dbt Fusion engine](/docs/fusion/about-fusion) and [dbt Core](/docs/local/install-dbt) — no specific engine is required.

The following table shows where dbt Wizard is available, the AI keys each surface uses, and how usage is billed:

| Where | Status | AI provider keys | Availability and cost | 
|---|---|---|---|
| [dbt platform — Studio IDE](/docs/dbt-ai/wizard-ide) | Public preview | Managed keys, or BYOK | Managed usage is included with [dbt AI](/docs/platform/billing/dbt-ai-usage) by plan (not available on Developer). BYOK is available on Enterprise and Enterprise+. | 
| [dbt platform — dbt Wizard home tab](/docs/platform/wizard-home) | Public beta | Managed keys, or BYOK | Same as Studio IDE. | 
| [Terminal (CLI)](/docs/dbt-ai/wizard-cli) | Public beta | BYOK, or OpenAI subscription | You pay your AI provider directly. Works with or without a dbt platform account. | 

For included action limits by plan and how managed usage is metered, refer to the [Billing](/docs/platform/billing) page. To bring your own key, refer to [supported providers](#supported-ai-providers) on this page.

## Supported AI providers

#### dbt Wizard

dbt Wizard supports different AI providers depending on where you use it.

| Provider | dbt Wizard in dbt platform | dbt Wizard CLI | 
|---|---|---|
| [OpenAI](https://openai.com/policies/row-terms-of-use/) | ✓ (managed or BYOK) | ✓ (OpenAI subscription or BYOK) | 
| [Anthropic](https://www.anthropic.com/legal/consumer-terms)<sup>†</sup> | ✓ (BYOK) | ✓ (BYOK) | 
| [Azure AI Foundry](https://www.microsoft.com/licensing/terms) / Azure OpenAI | ✓ (BYOK) | ✓ (BYOK) | 
| [AWS Bedrock](https://aws.amazon.com/service-terms/) | - | ✓ (BYOK) | 
| [Google Gemini](https://ai.google.dev/gemini-api/terms) | - | ✓ (BYOK) | 
| [Snowflake Cortex](https://www.snowflake.com/en/legal/terms-of-service/) | - | ✓ (BYOK) | 
| [Databricks Unity AI Gateway](https://www.databricks.com/legal/mcsa) | - | ✓ (BYOK) | 

<sup>†</sup> *Anthropic enterprise and subscription licenses (such as Claude Enterprise) aren't supported per Anthropic's [terms of service](https://www.anthropic.com/legal/consumer-terms). BYOK requires an Anthropic API key.*

Refer to the following pages for more information:

- [Configure dbt platform](/docs/platform/wizard-byok-platform) integrations in account settings.
- [Configure BYOK for the CLI](/docs/dbt-ai/wizard-byok) by running`wizard providers configure PROVIDER_NAME` and follow the prompts.

## Choose a dbt Wizard experience

*Available in public beta.*

A terminal-based agent for governed data development in dbt, whether your team uses the dbt platform or self-hosts. Bring your own key to experience the full agentic analytics engineering loop.

If you've never used the terminal before, check out the [terminal guide](/guides/terminal-guide). Some tips include:

- Enter `/` to see the available commands or try out`/overview` to get a quick summary of your project.
- Press `Shift+Tab` to cycle through collaboration modes.

Install dbt Wizard as `wizard` on your `PATH` using the curl script for your operating system:

- macOS/Linux
- Windows

```
curl -fsSL https://public.cdn.getdbt.com/dbt-wizard/install/install-wizard.sh | sh
```
This installs dbt Wizard to `/usr/local/bin/wizard`, along with `dbt-index`, the [metadata engine](/docs/dbt-ai/wizard-how-it-works#native-metadata-engine) that powers dbt Wizard's project-aware answers. See [Uninstall](/docs/dbt-ai/wizard-cli#uninstall) if you ever need to remove them.

Run the following in PowerShell:

```
irm https://public.cdn.getdbt.com/dbt-wizard/install/install-wizard.ps1 | iex
```
Then verify the install and start a session:

```
wizard --version   # confirm the install
wizard             # start an interactive session
```
After running `wizard --version`, you should see something like `dbt-wizard VERSION`. Run `wizard --help` to see all available commands and flags. dbt Wizard installs default config files — refer to the [config reference](/docs/dbt-ai/wizard-config) for more details.

*Available in public preview.*

Leverage agentic capabilities in the home app or [Studio IDE](/docs/dbt-ai/wizard-ide) for governed data development in dbt.

To get started:

1. Make sure an admin has [enabled](/docs/platform/enable-dbt-ai) dbt Wizard.
2. Navigate to the dbt Wizard icon in the left sidebar of the dbt platform.
3. Open a project in [Studio IDE](/docs/dbt-ai/wizard-ide) or the home app.
4. Try a prompt, such as:
  - `summarize what this project does`
  - `list all models with no tests`
  - `add not_null and unique tests to the primary key of stg_customers`

Refer to [Use cases and examples](/docs/dbt-ai/wizard-use-cases) for more prompts.

(Be warned, the wizard has been known to

.)
## Next steps

Now that you know where to start, continue with **[Use self-hosted dbt Wizard](/docs/dbt-ai/wizard-quickstart)** for installation and onboarding, or **[Enable AI features in dbt platform](/docs/platform/enable-dbt-ai)** for the platform setup flow.

## Related docs

- [dbt Wizard in Studio IDE](/docs/dbt-ai/wizard-ide) — generate docs, tests, semantic models, SQL, and delegate end-to-end model work
- [Use skills in the dbt platform](/docs/dbt-ai/wizard-platform-skills) — give dbt Wizard reusable instructions for your project
- [Use MCP servers with dbt Wizard CLI](/docs/dbt-ai/wizard-mcp) — connect the dbt Wizard CLI to more tools and context
- [Migrate to dbt Wizard](/docs/dbt-ai/wizard-migrate) — switch from Claude Code, Cursor, or another AI agent to dbt Wizard
- [Data & Privacy in the dbt platform](/docs/dbt-ai/wizard-platform-privacy-data) — understand how dbt Wizard in the dbt platform handles privacy and data

Want to see dbt Wizard in action? Check out the [demo video](https://www.youtube.com/watch?v=-lIzh1xQWMA).

We'd love to hear how dbt Wizard is working for you. Share your feedback by either running the `/feedback` slash command in your interactive terminal session or by going to the [#dbt-wizard](https://getdbt.slack.com/archives/C0B6KLW6T26) channel in the [dbt Community Slack](https://docs.getdbt.com/community/join?version=2.0).

Thanks so much for your help in improving dbt Wizard and dbt data development!

*dbt Wizard is available in Studio IDE as a public preview feature, and as a standalone beta feature across the managed dbt platform. However, certain customers may have disabled experimental features, in which case, they can use Wizard CLI via terminal-access and will continue to have access to dbt Copilot until dbt Wizard is released as generally available to all customers. [Contact dbt Support](mailto:support@getdbt.com) with any questions.*

Please contact dbt Support with any questions

## Was this page helpful?

This site is protected by reCAPTCHA and the Google [Privacy Policy](https://policies.google.com/privacy) and [Terms of Service](https://policies.google.com/terms) apply.

# Citations

1. Source page: https://docs.getdbt.com/docs/platform/wizard-overview
