---
type: Web Page
title: Overview of dbt Wizard | dbt Developer Hub
description: dbt Wizard is an AI agent purpose-built for governed data development
  in dbt — available in dbt platform, Wizard Desktop, and from your terminal.
resource: https://docs.getdbt.com/docs/platform/wizard-overview
timestamp: '2026-09-21T11:19:27.783158+00:00'
---

# About dbt Wizard

Your personal dbt agent — wherever you work.

dbt Wizard is an AI agent purpose-built for governed data development in dbt. Unlike general-purpose coding agents, it understands your dbt project through a [native metadata engine](/docs/dbt-ai/wizard-how-it-works#native-metadata-engine) — a structured index of lineage, model health, tests, contracts, run results, and semantic definitions.

Think of it like a map of your city: dbt Wizard knows how everything connects before it starts, rather than walking every street to figure out the layout. dbt Wizard comes with:

- **Project understanding:** A native dbt metadata engine for lineage, contracts, tests, and runtime context
- **Impact awareness:** Checks upstream and downstream dependencies before you change code
- **Safe validation:** Compiles and builds changes before review
- **Complete workflow:** Investigate, change, validate, and review in one place
- **Setup and governance:** Works out of the box with dbt governance built in
- **Conversational analytics:** Answers questions about production data in plain language through[Explore mode](/docs/dbt-ai/wizard-ide#agent-modes) , grounded in governed metric definitions

From September 1st, 2026, dbt Wizard usage is metered per token against your account's usage credits. All credit amounts are per account, not per user. Enterprise and Enterprise+ accounts get monthly credits. Developer and Starter plans start with a 30-day trial and $100 in credits, as do CLI users via a free dbt account.

Refer to [Trial and billing](/docs/dbt-ai/pricing-billing/trial-and-billing) for what each plan gets, spend limits, and paid access.

## Use dbt Wizard

dbt Wizard is for anyone developing with or exploring dbt. You can use it in dbt platform, locally in your terminal or IDE, or through the [Wizard Desktop](/docs/dbt-ai/wizard-desktop) native app, where rich data visualizations, data diffs, and lineage render alongside the chat. dbt Wizard works with any data warehouse and [dbt version](/docs/introduction#dbt-versions).

dbt Wizard is also for people who don’t develop data models. In dbt platform, [Explore mode](/docs/dbt-ai/wizard-ide#agent-modes) lets [read-only users](/docs/platform/wizard-read-only-users) ask questions about production data in plain language with no developer license or setup.

The following table shows where dbt Wizard is available, the AI keys each surface uses, and how usage is billed:

| Where | Status | AI access options | 
|---|---|---|
| [dbt platform: Studio IDE](/docs/dbt-ai/wizard-ide)  | Public preview | dbt managed or BYOK | 
| [dbt platform: Wizard home tab](/docs/platform/wizard-home) | Public preview | dbt managed or BYOK | 
| [Locally: Wizard terminal (CLI)](/docs/dbt-ai/wizard-cli) | Public beta | dbt managed, BYOK, or OpenAI subscription | 
| [Locally: Wizard Desktop](/docs/dbt-ai/wizard-desktop) | Private beta | dbt managed or BYOK | 

## Supported providers

dbt Wizard supports [managed models](/docs/dbt-ai/pricing-billing/overview#dbt-managed-providers) (billed by dbt Labs, no key to manage) and [bring-your-own-key (BYOK)](/docs/dbt-ai/wizard-byok) models (billed directly by your provider).

Here are the following AI providers supported depending on where you work. Refer to [Model Provider Rate table](https://www.getdbt.com/legal/dbt-wizard-token-costs-by-model) for the full list of available models.

- dbt platform
- Locally (CLI)

| Provider | Access | 
|---|---|
| [OpenAI](https://openai.com/policies/row-terms-of-use/) (default) | dbt managed or BYOK | 
| [Anthropic](https://www.anthropic.com/legal/consumer-terms) † | dbt managed or BYOK | 
| Open weight models (like DeepSeek, Kimi, and so on). | dbt managed | 
| [Azure AI Foundry](https://www.microsoft.com/licensing/terms) / Azure OpenAI | BYOK | 

| Provider | Access | 
|---|---|
| [OpenAI](https://openai.com/policies/row-terms-of-use/) | dbt managed or BYOK | 
| [Anthropic](https://www.anthropic.com/legal/consumer-terms) † | dbt managed or BYOK | 
| Open weight models (like DeepSeek, Kimi, and so on). | dbt managed | 
| [Azure AI Foundry](https://www.microsoft.com/licensing/terms) / Azure OpenAI | BYOK | 
| [AWS Bedrock](https://aws.amazon.com/service-terms/) | BYOK | 
| [Google Gemini](https://ai.google.dev/gemini-api/terms) | BYOK | 
| [Snowflake Cortex](https://www.snowflake.com/en/legal/terms-of-service/) | BYOK | 
| [Databricks Unity AI Gateway](https://www.databricks.com/legal/mcsa) | BYOK | 

You can also connect a personal OpenAI ChatGPT subscription instead of a key.

†Anthropic enterprise and subscription licenses (such as Claude Enterprise) aren't supported per Anthropic's [terms of service](https://www.anthropic.com/legal/consumer-terms).

For pricing and how billing works, refer to [Models and pricing](/docs/dbt-ai/pricing-billing/overview).

## Get started

You can get started with Wizard wherever you work, whether it's the terminal or dbt platform:

(Be warned, the wizard has been known to

.)
### Wizard in the CLI [Beta](https://docs.getdbt.com/docs/dbt-versions/product-lifecycles)

A terminal-based agent for governed data development in dbt, whether your team uses dbt platform or self-hosts. Bring your own key to experience the full agentic analytics engineering loop.

Run the install script for your operating system:

macOS/Linux:

```
curl -fsSL https://public.cdn.getdbt.com/dbt-wizard/install/install-wizard.sh | sh
```
Windows (PowerShell):

```
irm https://public.cdn.getdbt.com/dbt-wizard/install/install-wizard.ps1 | iex
```
This installs dbt Wizard to `/usr/local/bin/wizard`, along with the dbt [metadata engine](/docs/dbt-ai/wizard-how-it-works#native-metadata-engine) that powers dbt Wizard's project-aware answers.

For first-run setup and billing, refer to [Use dbt Wizard locally](/docs/dbt-ai/wizard-quickstart).

If you've never used the terminal before, check out the [terminal guide](/guides/terminal-guide) for for some helpful tips to help you get started!

### Wizard Desktop [Private beta](https://docs.getdbt.com/docs/dbt-versions/product-lifecycles)

Wizard Desktop is Wizard as a native app. Wizard Desktop runs the same engine as the dbt Wizard CLI, but you get the full view: charts, tables, diffs, and lineage render right in the app, so you can see the work, steer it, and keep several chats moving at once, each on its own branch.

Wizard Desktop is in private beta. [Sign up to get an invite](https://www.getdbt.com/wizard-desktop-waitlist), and dbt Labs emails you the download page to get started!

To learn more, refer to [Get started with Wizard Desktop](/docs/dbt-ai/wizard-desktop).

### Wizard in dbt platform [Preview](https://docs.getdbt.com/docs/dbt-versions/product-lifecycles)

Leverage agentic capabilities in the home app or [Studio IDE](/docs/dbt-ai/wizard-ide) for governed data development in dbt.

AI features are on by default, so most accounts can jump straight in. If your account has them turned off, an admin can turn them back on in [Account settings](/docs/platform/manage-dbt-ai#manage-ai-features).

To get started:

1. Sign in to [dbt platform](https://www.getdbt.com/signup) , or create a free account if you don't have one yet.
2. Open dbt Wizard from the **home tab** in the left sidebar, or from[Studio IDE](/docs/dbt-ai/wizard-ide) to work alongside the file editor.
3. Start with your usage credits or a 30-day trial. Enterprise and Enterprise+ accounts get monthly usage credits; all other plans can start a trial. Refer to [Trial and billing](/docs/dbt-ai/pricing-billing/trial-and-billing) .
4. Try a prompt, such as:
  - `summarize what this project does`
  - `list all models with no tests`
  - `add not_null and unique tests to the primary key of stg_customers`

Refer to [Use cases and examples](/docs/dbt-ai/wizard-use-cases) for more prompts.

## Related docs

- [dbt Wizard in Studio IDE](/docs/dbt-ai/wizard-ide) — generate docs, tests, semantic models, SQL, and delegate end-to-end model work
- [Invite read-only users to dbt Wizard](/docs/platform/wizard-read-only-users) — let business users ask questions of production data in Explore mode, without development access
- [Use skills in dbt platform](/docs/dbt-ai/wizard-platform-skills) — give dbt Wizard reusable instructions for your project
- [Use MCP servers with dbt Wizard CLI](/docs/dbt-ai/wizard-mcp) — connect the dbt Wizard CLI to more tools and context
- [Migrate to dbt Wizard](/docs/dbt-ai/wizard-migrate) — switch from Claude Code, Cursor, or another AI agent to dbt Wizard
- [Privacy and data FAQs](/docs/dbt-ai/dbt-ai-faqs#privacy-and-data) — understand how dbt Wizard handles privacy and data

Want to see dbt Wizard in action? Check out the [demo video](https://www.youtube.com/watch?v=-lIzh1xQWMA).

We'd love to hear how dbt Wizard is working for you. Share your feedback by either running the `/feedback` slash command in your interactive terminal session or by going to the [#dbt-wizard](https://getdbt.slack.com/archives/C0B6KLW6T26) channel in the [dbt Community Slack](https://docs.getdbt.com/community/join?version=2.0).

Thanks so much for your help in improving dbt Wizard and dbt data development!

## Was this page helpful?

This site is protected by reCAPTCHA and the Google [Privacy Policy](https://policies.google.com/privacy) and [Terms of Service](https://policies.google.com/terms) apply.

# Citations

1. Source page: https://docs.getdbt.com/docs/platform/wizard-overview
