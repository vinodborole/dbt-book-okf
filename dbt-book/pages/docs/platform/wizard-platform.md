---
type: Web Page
title: About dbt Wizard in the dbt platform | dbt Developer Hub
description: dbt Wizard in the dbt platform helps teams investigate, change, validate,
  and ship trusted dbt work with warehouse-aware AI.
resource: https://docs.getdbt.com/docs/platform/wizard-platform
timestamp: '2026-09-14T11:09:00.655444+00:00'
---

# About dbt Wizard in the dbt platform [Preview](https://docs.getdbt.com/docs/dbt-versions/product-lifecycles)

dbt Wizard is dbt's AI agent in the dbt platform, helping teams investigate, change, validate, and ship trusted dbt work with warehouse-aware grounding.

dbt Wizard is more than a general coding agent with access to dbt. Built for governed data development in dbt, it understands lineage, documentation, tests, and semantic definitions, and accounts for dev builds, compute, run time, and post-build inspection. Its suggestions are grounded in your project's actual data *and* context.

AI features are being enabled by default. They're already on for new accounts and are rolling out soon to existing accounts. If your organization opted out, they'll remain off. Admins can [turn AI off or back on and configure providers](/docs/platform/manage-dbt-ai) anytime.

From September 1st, 2026, dbt Wizard usage is metered per token against your account's usage credits. All credit amounts are per account, not per user. Enterprise and Enterprise+ accounts get monthly credits. Developer and Starter plans start with a 30-day trial and $100 in credits, as do CLI users via a free dbt account.

Refer to [Trial and billing](/docs/dbt-ai/pricing-billing/trial-and-billing) for what each plan gets, spend limits, and paid access.

## Where you can use dbt Wizard

- **[dbt Wizard home tab](/docs/platform/wizard-home):** Ask questions about your project, generate changes, review the diff, and run validations — all in one place.
- **[Studio IDE](/docs/dbt-ai/wizard-ide):** Work with dbt Wizard alongside the code editor, console, and file explorer.
- **[Terminal (CLI)](/docs/dbt-ai/wizard-cli):** Use the same agent from your terminal, with or without a dbt platform account.

You can teach dbt Wizard your team's conventions with [skills](/docs/dbt-ai/wizard-platform-skills), hand off bigger jobs to [subagents](/docs/dbt-ai/wizard-platform-subagents), or connect your project to other AI tools with the [dbt platform MCP server](/docs/dbt-ai/wizard-platform-mcp).

## What you can do

- Ask project-aware questions and get answers grounded in your project's context
- Generate documentation, semantic models, tests, and metrics
- Build or refactor models from plain-language prompts
- Review file changes as diffs before you save them
- Run end-to-end tasks in [agent mode](/docs/dbt-ai/wizard-ide#agent-modes) , either approving each file change or letting dbt Wizard edit automatically
- Ask questions of production data in [Explore mode](/docs/dbt-ai/wizard-ide#agent-modes) , including[read-only users](/docs/platform/wizard-read-only-users) with no development access
- Follow along in the wayfinder bar, which shows your current project and branch and guides you through Git tasks like committing files or creating a branch
- Get consistent output from [dbt Agent Skills](https://github.com/dbt-labs/dbt-agent-skills) , which encode dbt best practices out of the box

For more examples, visit [Use cases and examples](/docs/dbt-ai/wizard-use-cases).

Most of the workflows in [How to use dbt Wizard in your dbt project](/best-practices/how-to-use-wizard/wizard-1-intro) apply here too — the prompts work the same in Studio IDE and the dbt Wizard home tab.

## Supported AI providers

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

## Open dbt Wizard

1. Sign in to dbt platform.
2. Select the dbt Wizard icon in the navigation menu, or open it in the Studio IDE.
3. Enter a prompt. Try one of these to get a feel for it:
  - `summarize what this project does`
  - `which models in this project have no tests?`
  - `add not_null and unique tests to the primary key of stg_customers`
4. ..and that's it 🎉!

For more prompt ideas, refer to the [prompt cookbook](/guides/prompt-cookbook).

If dbt Wizard isn't available, confirm that your plan is eligible and that an admin has [enabled account access to AI features](/docs/platform/manage-dbt-ai#manage-ai-features).

## Trial and usage credits

Every prompt you send to dbt Wizard uses AI model tokens. What you pay for those tokens depends on your plan and whether you use a dbt Labs-managed model or your own key. If you [bring your own key](/docs/platform/wizard-byok-platform), your AI provider bills you directly and your usage doesn't draw from your consumption pool.

[Legacy team plans](/docs/platform/billing/plans-and-billing#legacy-plans) don't have access to dbt Wizard. You can move to a [Starter, Enterprise, or Enterprise+ plan](https://www.getdbt.com/pricing) to use it.

For steps on how to start your trial and manage your spend, refer to [Start your trial](/docs/dbt-ai/pricing-billing/trial-and-billing#start-your-trial) and [Manage your spend limit](/docs/dbt-ai/pricing-billing/trial-and-billing#manage-your-spend-limit).

To choose a provider or bring your own key, refer to [Manage AI features](/docs/platform/manage-dbt-ai#configure-ai-provider).

## Other AI features in dbt platform

dbt platform also has AI features that work separately from dbt Wizard:

- [dbt Copilot](/docs/dbt-ai/copilot-overview) generates SQL, documentation, tests, and semantic models in one click in Studio IDE, Canvas, and Insights.
- The [dbt Support Assistant](/docs/dbt-support?version=2#ask-dbt-support-assistant) answers product questions and helps you open a ticket. Contact the[dbt Support team](mailto:support@getdbt.com) for more info.

## Related docs

- [dbt Wizard home tab](/docs/platform/wizard-home)
- [dbt Wizard in Studio IDE](/docs/dbt-ai/wizard-ide)
- [How dbt Wizard works](/docs/dbt-ai/wizard-how-it-works#in-the-dbt-platform) — architecture and data flow in the dbt platform
- [Manage AI features in dbt platform](/docs/platform/manage-dbt-ai) — admin setup for AI access and providers
- [Configure BYOK in dbt platform](/docs/platform/wizard-byok-platform)
- [Models and pricing](/docs/dbt-ai/pricing-billing/overview)
- [Data & Privacy in dbt platform](/docs/dbt-ai/dbt-ai-faqs#privacy-and-data)

## Was this page helpful?

This site is protected by reCAPTCHA and the Google [Privacy Policy](https://policies.google.com/privacy) and [Terms of Service](https://policies.google.com/terms) apply.

# Citations

1. Source page: https://docs.getdbt.com/docs/platform/wizard-platform
