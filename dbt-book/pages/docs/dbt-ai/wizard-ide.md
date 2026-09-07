---
type: Web Page
title: dbt Wizard in Studio IDE | dbt Developer Hub
description: Use dbt Wizard in the Studio IDE to write or refactor dbt models from
  natural language, validate with your dbt engine, and run against your warehouse
  with full project context.
resource: https://docs.getdbt.com/docs/dbt-ai/wizard-ide
timestamp: '2026-09-07T10:56:44.013464+00:00'
---

# dbt Wizard in Studio IDE [Preview](https://docs.getdbt.com/docs/dbt-versions/product-lifecycles)

Use dbt Wizard in the Studio IDE to ship trusted dbt changes faster. It understands your project, answers context-grounded questions, generates models, tests, docs, and Semantic Layer definitions, and shows file diffs before changes are persisted.

dbt Wizard supports the dbt development lifecycle from investigation to review. Use it to:

- Ask project-aware questions using lineage, metadata, and catalog context.
- Build or refactor models from natural-language prompts.
- Generate and validate YAML for tests, documentation, semantic models, and metrics.
- Make scoped edits to logic, names, materializations, tests, and related YAML.
- Investigate job and run failures with dbt Agent Skills.

The agent comes with the following out of the box, meaning no configuration needed:

- [dbt Agent Skills](https://github.com/dbt-labs/dbt-agent-skills) : dbt-recommended guidance and instructions, managed by dbt Labs.
- [dbt MCP server Product docs toolset](/docs/dbt-ai/mcp-available-tools#product-docs) : Tools for searching and fetching content from dbt's official documentation.

AI features are being enabled by default. They're already on for new accounts and are rolling out soon to existing accounts. If your organization opted out, they'll remain off. Admins can [turn AI off or back on and configure providers](/docs/platform/manage-dbt-ai) anytime.

### Prerequisites

- A [dbt platform account](https://www.getdbt.com/signup) and[Developer seat license](/docs/platform/manage-access/seats-and-users) .
  - [Legacy Team plans](/docs/platform/billing/plans-and-billing#legacy-plans) don't have access to dbt Wizard. Move to a[Starter, Enterprise, or Enterprise+ plan](https://www.getdbt.com/pricing) to use it.
- A [development environment](/docs/platform/studio-ide/develop-in-studio#get-started-with-the-studio-ide) and credentials set up in the Studio IDE.
- Use a supported AI provider. Refer to [Supported AI providers](/docs/platform/wizard-platform#supported-ai-providers) , or the[Model Provider Rate Table](https://www.getdbt.com/legal/dbt-wizard-token-costs-by-model) for the full model list and rates.

If dbt Wizard stops responding, your account may have used up its usage credits. Refer to [Trial and billing](/docs/dbt-ai/pricing-billing/trial-and-billing).

### Using dbt Wizard

Use the dbt Wizard panel to generate resources with quick actions, or use the agent to build and refactor models end-to-end with natural language prompts.

To use the dbt Wizard, follow these steps:

1. Open your dbt project in the [Studio IDE](/docs/platform/studio-ide/develop-in-studio) , then click**dbt Wizard** in the command palette.
2. Start a prompt in several ways in the [dbt Wizard panel](/docs/dbt-ai/wizard-ide?version=2#panel-controls) :
  - **Quick actions** : Use[quick-action resource generation](/docs/dbt-ai/wizard-ide#quick-action-resource-generation) at the top of the panel for quick action prompts.
  - **Plain text** : Type directly into the text field to describe what you want to build or change.
  - **Model context** : Type`@` to select a model as context. This scopes the agent's changes to that resource.
3. Select the [**Agent mode** button](/docs/dbt-ai/wizard-ide#agent-modes) to specify the mode for the dbt Wizard. Available modes are**Explore only** ,**Ask for approval** (default), and**Edit files automatically** .
4. Select the dbt managed model you'd like to work with from the [model picker](/docs/dbt-ai/pricing-billing/overview#choose-a-model) next to the**Agent mode** button.
5. [Review the agent's suggestions](/docs/dbt-ai/wizard-ide#reviewing-agent-suggestions) and approve or reject the changes. You can also use the**Start new dbt Wizard chat** button to start a new chat session.
6. [Approve dbt commands](/docs/dbt-ai/wizard-ide#granting-command-permissions) when the dbt Wizard requests to run commands like`dbt compile` or`dbt build` .
7. Repeat the process to build or change more models.
8. Commit the changes to your dbt project and open a pull request.

The following images show how dbt Wizard displays its work and outcome:

For more details on the dbt Wizard and how it works, expand the following sections to open additional information.

### Bringing your own skills

You can extend dbt Wizard with custom skills to encode your team's SQL conventions, naming rules, and modeling workflows — so you don't repeat them in every prompt. See [Skills](/docs/dbt-ai/wizard-platform-skills) for the full reference, including how to create, structure, and invoke skills.

### Debug job failures

The dbt Wizard can investigate and troubleshoot dbt job and run failures directly from the Studio IDE. This capability is powered by the `troubleshooting-dbt-job-errors` [dbt Agent Skill](https://github.com/dbt-labs/dbt-agent-skills), which comes pre-configured with the agent — no setup required.

You can ask the agent questions and issue commands like:

- "What jobs have failed recently?"
- "What is the root cause of the job failure?"
- "How can I fix the recent job failure?"
- "Fix the job failure."

The agent notes when your local project state may differ from the job — for example, if you're on a different branch or have uncommitted changes — so you have full context before acting on any suggested fixes.

### Timeout handling

When a dbt command run by dbt Wizard runs for more than 5 minutes, the agent automatically attempts to stop the command on the server before returning control to you.

Instead of hanging or showing a generic error, the agent returns a clear message that explains the command timed out and was aborted. The message also tells you whether the cancellation request succeeded. If cancellation fails, it's possible the command may still be running on the server.

You can then choose whether to retry the command, narrow the request, or take another action.

### Fusion migration workflow

If you have access to [dbt Wizard](/docs/dbt-ai/wizard-ide) with [AI features](/docs/platform/manage-dbt-ai) enabled, you can use the [Fusion migration workflow](/docs/dbt-ai/wizard-ide#fusion-migration-workflow) skill. This skill can help you fix compatibility errors directly from the Studio IDE using dbt Wizard — no manual log investigation needed. It classifies every error, applies validated fixes automatically, and surfaces what's blocked.

The Fusion migration workflow is accessible through the dbt Wizard in the Studio IDE. If you're using VS Code or the dbt platform CLI, use the [autofix tool](https://docs.getdbt.com/guides/dbt-package-compat?step=4) instead.

1. From the job list, click the **Review job** button for a job with a successful run.
  - If you don't see the **Review job** button, enable the**Show Fusion eligibility** toggle in the job list.
2. If you don't see the 
3. In the **Fusion eligibility unknown for this job** pop-up, click**Debug in Studio with dbt Wizard** .
4. dbt redirects you to the Studio IDE and sets your personal development environment to Fusion.
5. dbt Wizard opens and automatically triggers the Fusion migration skill with this prompt:
```
I need help fixing Fusion compatibility issues in this project. Please investigate and resolve any deprecation warnings or incompatibilities. Please use the migrating-dbt-core-to-fusion skill to guide this.
```
6. Review and approve dbt Wizard's permission requests so it can run the commands it needs.
7. The dbt Wizard iteratively runs `dbt compile` , reads the results, and applies fixes until it reaches a successful compile or encounters an error it can't resolve. If it gets blocked, it exits cleanly, explains what it could not fix, and creates and links to a markdown file summarizing all changes made.
8. When the project compiles with no warnings or errors, commit and publish your changes.
9. After you merge the changes, wait for the job to run again or run it manually on Fusion.

[The Developer Agent's fusion migration workflow triaging and fixing Fusion compatibility errors in the Studio IDE.](#)

For more on how to prepare your project for Fusion and what to do when you hit compatibility errors, see the [dbt v2 readiness checklist](/docs/dbt/dbt-readiness) and the [Upgrade to Fusion guides](/guides/prepare-dbt-upgrade).

### Writing effective prompts

Good prompts include the *scope* (which models or area of the project), the *intent* (the transformation or business logic you want), and any *constraints* (naming conventions, materialization, tests). Here are a few examples:

| Task | Example prompt | 
|---|---|
| Build a new model | "Create a model called `fct_daily_revenue` that joins`stg_orders` and`stg_payments` , aggregates revenue by day, and materializes as a table." | 
| Refactor an existing model | "Refactor `fct_orders` to use incremental materialization. Keep existing tests and follow our naming conventions." | 
| Generate tests and docs | "Add `not_null` and`unique` tests to the primary key of`dim_customers` , and generate documentation for all columns." | 

For detailed guidance, patterns, and more examples across SQL, documentation, tests, and semantic models, see the [Prompt cookbook](/guides/prompt-cookbook).

For recommended workflows on real project tasks — understanding a project, validating changes, building Semantic Layer definitions, and more — refer to [How to use dbt Wizard in your dbt project](/best-practices/how-to-use-wizard/wizard-1-intro). Most of these prompts work the same in Studio IDE.

## Ask questions in Explore mode

Explore mode in Studio IDE lets you ask questions of your production data in plain language. dbt Wizard in Explore mode answers and explains but never changes your project. This option is great for exploratory data analysis and getting a quick understanding of your data.

Explore mode queries with your personal warehouse credentials.

1. Open dbt Wizard and set the mode picker (bottom-left) to **Explore only** if needed.
2. Type your question and press **Enter** . Make sure you're specific and include the time period, grouping, and filter you care about:
  - `what was total revenue in Q2 2026, by month?`
  - `how many new customers signed up in July?`
  - `which regions grew fastest this year?`
3. dbt Wizard gives a plain-language summary of what it did, then the result. Switch between **Chart** ,**Table** , and**SQL** to see the data your way.
4. Validate the data by using the **SQL** view to review the query or governed metric behind the answer. Note that you can't edit the SQL query but you can copy it.
5. Keep going by asking a follow-up in the same conversation. For example, `now break that out by region` works after your first question.

Explore mode uses dbt-managed inference, so questions draw from your account's dbt Wizard [consumption pool](/docs/dbt-ai/wizard-billing-faqs) like any other dbt Wizard usage.

In the Studio IDE, the answer and its visualization appear inline in the dbt Wizard panel alongside your project.

[Explore mode in the Studio IDE, showing a chart and Chart/Table/SQL toggles in the dbt Wizard panel.](#)

## Choose a model

With dbt managed inference, you can switch between the supported managed models at any using the model picker dropdown next to the **Agent mode** control (where you choose **Ask for approval** or **Edit files automatically**).

- In [Studio IDE](/docs/dbt-ai/wizard-ide) and the[dbt Wizard home tab](/docs/platform/wizard-home) , open the model picker dropdown next to the**Agent mode** control in the dbt Wizard panel, then select a model.
- The picker lists the managed models available to you. Refer to the [Model Provider Rate table](https://www.getdbt.com/legal/dbt-wizard-token-costs-by-model) for the available models and their token rates.
- If you [bring your own key (BYOK)](/docs/dbt-ai/wizard-byok) , dbt Wizard uses the provider and model you configured with your key rather than the managed model picker.

## Related docs

## Was this page helpful?

This site is protected by reCAPTCHA and the Google [Privacy Policy](https://policies.google.com/privacy) and [Terms of Service](https://policies.google.com/terms) apply.

# Citations

1. Source page: https://docs.getdbt.com/docs/dbt-ai/wizard-ide
