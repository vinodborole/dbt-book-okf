---
type: Web Page
title: Enable AI in dbt platform | dbt Developer Hub
description: Enable AI features in the dbt platform, including dbt Wizard and dbt
  Copilot, to speed up your development.
resource: https://docs.getdbt.com/docs/platform/enable-dbt-ai
timestamp: '2026-07-13T08:44:58.294552+00:00'
---

# Enable AI features in dbt platform [Starter](https://www.getdbt.com/pricing)[Enterprise](https://www.getdbt.com/pricing)[Enterprise +](https://www.getdbt.com/pricing)

Enable AI features in dbt platform to speed up your development and focus on delivering quality data.

You can control AI features in dbt platform for dbt Wizard and dbt Copilot in your **Account settings**.

- **dbt Wizard**: dbt's innovative and recommended agentic AI layer, available on the dbt platform and CLI.
- **dbt Copilot**: Inline AI assistance (code generation, docs, tests, metrics buttons) in Studio IDE, as well as Canvas and Insights.

Both experiences are controlled by a single AI toggle in **Account settings**.

## Prerequisites

- Must have a [on Starter, Enterprise, or Enterprise+ plans](https://www.getdbt.com/pricing).- Certain features like [natural prompts in Canvas](/docs/platform/build-canvas-copilot)are only available on Enterprise and Enterprise+ plans.
 
- Certain features like 
- Development environment is on a supported [release track](/docs/dbt-versions/dbt-release-tracks)to receive ongoing updates.
- Opt-in to AI features by following the steps in the next section in your **Account settings**.

## Enable AI features

To opt in to AI features, a dbt admin can follow these steps:

- Navigate to **Account settings**in the navigation menu.
- Under **Settings**, confirm the account you're enabling.
- Click **Edit**in the top right corner.
- Enable the **Enable account access to AI features**option.
- Click **Save**. You should now have AI features enabled for use.

Note: To disable (only after enabled), repeat steps 1 to 3, toggle off in step 4, and repeat step 5.

## Try your first prompt

After AI features are enabled, open dbt Wizard from the left sidebar in the dbt platform. You can use it from the home tab for an agent-native workflow, or from Studio IDE when you want to work alongside the file editor.

Try a prompt such as:

- `summarize what this project does`
- `which models in this project have no tests?`
- `add not_null and unique tests to the primary key of stg_customers`

Use the home tab to investigate, generate, review diffs, and run validations. Use Studio IDE when you want direct file control with the editor, console, and file explorer.

## Next steps

## Supported AI providers

#### dbt Wizard

dbt Wizard supports different AI providers depending on where you use it.

| Provider | dbt Wizard in dbt platform | dbt Wizard CLI | 
|---|---|---|
| [OpenAI](https://openai.com/policies/row-terms-of-use/) | ✓ (managed or BYOK) | ✓ (OpenAI subscription or BYOK) | 
| [Anthropic](https://www.anthropic.com/legal/consumer-terms)† | ✓ (BYOK) | ✓ (BYOK) | 
| [Azure AI Foundry](https://www.microsoft.com/licensing/terms)/ Azure OpenAI | ✓ (BYOK) | ✓ (BYOK) | 
| [AWS Bedrock](https://aws.amazon.com/service-terms/) | - | ✓ (BYOK) | 
| [Google Gemini](https://ai.google.dev/gemini-api/terms) | - | ✓ (BYOK) | 
| [Snowflake Cortex](https://www.snowflake.com/en/legal/terms-of-service/) | - | ✓ (BYOK) | 
| [Databricks Unity AI Gateway](https://www.databricks.com/legal/mcsa) | - | ✓ (BYOK) | 

† *Anthropic enterprise and subscription licenses (such as Claude Enterprise) aren't supported per Anthropic's  terms of service. BYOK requires an Anthropic API key.*

Refer to the following pages for more information:

- [Configure dbt platform](/docs/platform/enable-dbt-ai#enable-ai-features)integrations in account settings.
- [Configure BYOK for the CLI](/docs/dbt-ai/wizard-byok)by running- `wizard providers configure PROVIDER_NAME`and follow the prompts.

#### dbt Copilot

dbt Copilot supports different AI providers, including bring your own key (BYOK) for Enterprise and Enterprise+ plans:

- dbt Labs-managed OpenAI API key
- BYOK OpenAI API key
- BYOK Azure OpenAI API key

Snowflake Cortex, AWS Bedrock, Azure AI Foundry, and Anthropic aren't supported for dbt Copilot.

## Configure AI provider [Enterprise](https://www.getdbt.com/pricing)[Enterprise +](https://www.getdbt.com/pricing)

Once AI features have been [enabled](#enable-ai-features), Enterprise and Enterprise+ accounts can configure a custom AI provider. If you bring your own provider, you will incur API calls and associated charges from that provider.

* *Managed (or Managed by dbt Labs): dbt Labs manages the AI provider connection; no user provider key is required. Refer to  Billing for more information.*

### dbt Wizard

To configure your AI provider for dbt Wizard:

- Click on your account name and select **Account settings**in the side menu.
- Under **Settings**, click**AI features**.
- Under **AI providers**, click**Edit**to configure the AI integration.
- For each provider, select your **Key management**option from the dropdown.

- OpenAI
- Azure AI Foundry
- Anthropic

**Managed* by dbt Labs** (default, no setup required). Refer to [Billing](/docs/platform/billing?version=2.0&name=Fusion#temporary-dbt-copilot-actions-bridge-through-july-13-2026) for more information.*

- Select the toggle for **dbt Labs**to use dbt Labs' managed* OpenAI key.
- Click **Save**.

**Managed by you** (Enterprise or Enterprise+ plans)

- Select **OpenAI**from the options.
- Enter your OpenAI API key.
- Click **Save**.

OpenAI projects with [data residency controls](https://platform.openai.com/docs/guides/your-data#data-residency-controls) enabled and configured for the United States (project region set to US) don't currently support BYOK. These projects can only use the API key in the dbt platform configuration. Specifying custom endpoints required for data residency isn’t yet supported, and we’re evaluating a solution for this.

To use BYOK, ensure your OpenAI project doesn’t have data residency controls enabled. Projects without project region settings will use the standard OpenAI endpoint (`https://api.openai.com`) and support BYOK.

- For BYOK, enable the latest text generation models as well as the `text-embedding-3-small`model.
- Ensure your project doesn't have data residency controls enabled. Projects without project region settings use the standard OpenAI endpoint ([https://api.openai.com](https://api.openai.com)) and support BYOK.

**Managed by you only** (Enterprise or Enterprise+ plans)

To learn about deploying models on Azure, refer to [Deploy models on Azure OpenAI](https://learn.microsoft.com/en-us/azure/ai-studio/how-to/deploy-models-openai) and [Azure AI Foundry](https://learn.microsoft.com/en-us/azure/ai-foundry/). Configure credentials for your Azure AI Foundry deployment in dbt as follows:

- Locate your deployment details in the Azure portal (Azure AI Foundry or Azure OpenAI).
- Enter your Azure API key.
- Enter the **Endpoint**,**API Version**, and**Deployment / AI model name**.
- Click **Save**.

For the **Endpoint** field, enter the full Azure Target URI from Azure — not just the base endpoint. Entering only the base endpoint (for example, `https://<resource>.openai.azure.com`) prevents credential validation and blocks setup.

Supported formats include:

- `https://<resource>.openai.azure.com/openai/deployments/<deployment>/chat/completions?api-version=<version>`
- `https://<resource>.openai.azure.com/openai/responses?api-version=<version>`

**Managed* by dbt Labs** (default, no setup required). Refer to [Billing](/docs/platform/billing?version=2.0&name=Fusion#temporary-dbt-copilot-actions-bridge-through-july-13-2026) for more information.*

- Select **dbt Labs**from the list to use dbt Labs' managed* Anthropic key.
- Click **Save**.

**Managed by you** (Enterprise or Enterprise+ plans)

- Select **Anthropic**from the options.
- Enter your Anthropic API key.
- Click **Save**.

When using an Anthropic API key, dbt continues to use the dbt Labs-managed OpenAI key for embeddings in `text_to_sql` MCP tools, since Anthropic doesn't natively provide embeddings.

### dbt Copilot

To configure your AI provider for dbt Copilot:

- Click on your account name and select **Account settings**in the side menu.
- Under **Settings**, click**Copilot**.
- Under **AI providers**, click**Edit**to configure the AI integration.
- For each provider, select your **Key management**option from the dropdown.

- dbt Labs OpenAI
- OpenAI
- Azure OpenAI

- Select the toggle for **dbt Labs**to use dbt Labs' managed* OpenAI key.
- Click **Save**.

Bringing your own OpenAI key is available for Enterprise or Enterprise+ plans.

- Select the toggle for **OpenAI**to use your own OpenAI key.
- Enter the API key.
- Click **Save**.

OpenAI projects with [data residency controls](https://platform.openai.com/docs/guides/your-data#data-residency-controls) enabled and configured for the United States (project region set to US) don't currently support BYOK. These projects can only use the API key in the dbt platform configuration. Specifying custom endpoints required for data residency isn’t yet supported, and we’re evaluating a solution for this.

To use BYOK, ensure your OpenAI project doesn’t have data residency controls enabled. Projects without project region settings will use the standard OpenAI endpoint (`https://api.openai.com`) and support BYOK.

Bringing your own Azure OpenAI key is available for Enterprise or Enterprise+ plans.

To learn about deploying your own OpenAI model on Azure, refer to [Deploy models on Azure OpenAI](https://learn.microsoft.com/en-us/azure/ai-studio/how-to/deploy-models-openai). Configure credentials for your Azure OpenAI deployment in dbt as follows:

- Locate your Azure OpenAI configuration in your Azure Deployment details page.
- Enter your Azure OpenAI API key.
- Enter the **Endpoint**,**API Version**, and**Deployment / Model Name**.
- Click **Save**.

For the **Endpoint** field, enter the full Azure Target URI from Azure — not just the base endpoint. Entering only the base endpoint (for example, `https://<resource>.openai.azure.com`) prevents credential validation and blocks setup.

Supported formats include:

- `https://<resource>.openai.azure.com/openai/deployments/<deployment>/chat/completions?api-version=<version>`
- `https://<resource>.openai.azure.com/openai/responses?api-version=<version>`

- For BYOK, enable the latest text generation models as well as the `text-embedding-3-small`model.
- Ensure your project doesn't have data residency controls enabled.

*dbt Wizard is available in Studio IDE as a public preview feature, and as a standalone beta feature across the managed dbt platform. However, certain customers may have disabled experimental features, in which case, they can use Wizard CLI via terminal-access and will continue to have access to dbt Copilot until dbt Wizard is released as generally available to all customers.  Contact dbt Support with any questions.*

Please contact dbt Support with any questions

## Was this page helpful?

This site is protected by reCAPTCHA and the Google [Privacy Policy](https://policies.google.com/privacy) and [Terms of Service](https://policies.google.com/terms) apply.

# Citations

1. Source page: https://docs.getdbt.com/docs/platform/enable-dbt-ai
