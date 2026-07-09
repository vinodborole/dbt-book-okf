---
type: Web Page
title: dbt Wizard in Studio IDE | dbt Developer Hub
description: Use dbt Wizard in the Studio IDE to write or refactor dbt models from
  natural language, validate with your dbt engine, and run against your warehouse
  with full project context.
resource: https://docs.getdbt.com/docs/dbt-ai/wizard-ide
timestamp: '2026-07-09T12:17:13.936187+00:00'
---

# dbt Wizard in Studio IDE [Preview](https://docs.getdbt.com/docs/dbt-versions/product-lifecycles)[Starter](https://www.getdbt.com/pricing)[Enterprise](https://www.getdbt.com/pricing)[Enterprise +](https://www.getdbt.com/pricing)

Use dbt Wizard in the Studio IDE to ship trusted dbt changes faster. It understands your project, answers context-grounded questions, generates models, tests, docs, and Semantic Layer definitions, and shows file diffs before changes are persisted.

dbt Wizard is in preview as of May 6, 2026 for Starter, Enterprise, and Enterprise+ plans. Enterprise and Enterprise+ customers can contact their account manager for access. Starter customers can contact [dbt Labs Support](mailto:support@getdbt.com).

dbt Wizard supports the dbt development lifecycle from investigation to review. Use it to:

- Ask project-aware questions using lineage, metadata, and catalog context.
- Build or refactor models from natural-language prompts.
- Generate and validate YAML for tests, documentation, semantic models, and metrics.
- Make scoped edits to logic, names, materializations, tests, and related YAML.
- Investigate job and run failures with dbt Agent Skills.

The agent comes with the following out of the box, meaning no configuration needed:

- [dbt Agent Skills](https://github.com/dbt-labs/dbt-agent-skills): dbt-recommended guidance and instructions, managed by dbt Labs.
- [dbt MCP server Product docs toolset](/docs/dbt-ai/mcp-available-tools#product-docs): Tools for searching and fetching content from dbt's official documentation.

### Prerequisites

- A Starter, Enterprise, or Enterprise+ plan
- A [dbt account](https://www.getdbt.com/signup)and[Developer seat license](/docs/platform/manage-access/seats-and-users).
- A [development environment](/docs/platform/studio-ide/develop-in-studio#get-started-with-the-studio-ide)and credentials set up in the Studio IDE.
- [Enabled AI features](/docs/platform/enable-dbt-ai#enable-ai-features)for your account.

#### Availability and considerations

- **Where it runs:**Supported in the- [Studio IDE](/docs/platform/studio-ide/develop-in-studio)only, all- [deployment types](/docs/platform/about-platform/tenancy?version=2.0). Not supported in VS Code or the dbt CLI.
- **Engines:**Works with dbt Fusion engine and dbt Core.
- **Conversations:**In the conversation list, open- **More actions**menu (three dots) of the conversation you want to delete, then click- **Delete**to remove one thread. Deleting the open thread clears the panel.
- **Sessions:**Refreshing the same browser tab keeps your active session. A new tab, or returning after closing the tab, starts empty.
- **Chat history:**Retained for 90 days only. Chat history isn't supported yet on single-tenant deployments, so save anything important before closing.
- **Plan mode:**Not supported yet. The agent doesn't show a separate plan before applying changes, however you can use the- **Ask for approval**mode to approve each file.
- **New chat:**Click- **Start new dbt Wizard chat**(top right of the dbt Wizard panel) to begin a new session.

### Using dbt Wizard

Use the dbt Wizard panel to generate resources with quick actions, or use the agent to build and refactor models end-to-end with natural language prompts.

To use the dbt Wizard, follow these steps:

- Open your dbt project in the [Studio IDE](/docs/platform/studio-ide/develop-in-studio), then click**dbt Wizard**in the command palette.
- Start a prompt in several ways in the [dbt Wizard panel](/docs/dbt-ai/wizard-ide):- **Quick actions**: Use- [quick-action resource generation](/docs/dbt-ai/wizard-ide#quick-action-resource-generation)at the top of the panel to generate documentation, tests, semantic models, and metrics.
- **Plain text**: Type directly into the text field to describe what you want to build or change.
- **Model context**: Type- `@`to select a model as context. This scopes the agent's changes to that resource.
 
- Select the **Agent mode**button**Ask for approval**(default) and**Edit files automatically**.
- [Review the agent's suggestions](/docs/dbt-ai/wizard-ide)and approve or reject the changes. You can also use the- **Start new dbt Wizard chat**button to start a new chat session.
- [Approve dbt commands](/docs/dbt-ai/wizard-ide)when the dbt Wizard requests to run commands like- `dbt compile`or- `dbt build`.
- Repeat the process to build or change more models.
- Commit the changes to your dbt project and open a pull request.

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

If you have access to [dbt Wizard](/docs/dbt-ai/wizard-ide) with [AI features](/docs/platform/enable-dbt-ai?version=2.0#enable-dbt-wizard) enabled, you can use the [Fusion migration workflow](/docs/dbt-ai/wizard-ide#fusion-migration-workflow) skill. This skill can help you fix compatibility errors directly from the Studio IDE using dbt Wizard — no manual log investigation needed. It classifies every error, applies validated fixes automatically, and surfaces what's blocked.

The Fusion migration workflow is accessible through the dbt Wizard in the Studio IDE. If you're using VS Code or the dbt CLI, use the [autofix tool](https://docs.getdbt.com/guides/fusion-package-compat?step=4) instead.

- From the job list, click the **Review job**button for a job with a successful run.- If you don't see the **Review job**button, enable the**Show Fusion eligibility**toggle in the job list.
 
- If you don't see the 
- In the **Fusion eligibility unknown for this job**pop-up, click**Debug in Studio with dbt Wizard**.
- dbt redirects you to the Studio IDE and sets your personal development environment to Fusion.
- dbt Wizard opens and automatically triggers the Fusion migration skill with this prompt:
`I need help fixing Fusion compatibility issues in this project. Please investigate and resolve any deprecation warnings or incompatibilities. Please use the migrating-dbt-core-to-fusion skill to guide this.`
- Review and approve dbt Wizard's permission requests so it can run the commands it needs.
- The dbt Wizard iteratively runs `dbt compile`, reads the results, and applies fixes until it reaches a successful compile or encounters an error it can't resolve. If it gets blocked, it exits cleanly, explains what it could not fix, and creates and links to a markdown file summarizing all changes made.
- When the project compiles with no warnings or errors, commit and publish your changes.
- After you merge the changes, wait for the job to run again or run it manually on Fusion.

[The Developer Agent's fusion migration workflow triaging and fixing Fusion compatibility errors in the Studio IDE.](#)

For more on how to prepare your project for Fusion and what to do when you hit compatibility errors, see the [Fusion readiness checklist](/docs/fusion/fusion-readiness) and the [Upgrade to Fusion guides](/guides/prepare-fusion-upgrade).

### Writing effective prompts

Good prompts include the *scope* (which models or area of the project), the *intent* (the transformation or business logic you want), and any *constraints* (naming conventions, materialization, tests). Here are a few examples:

| Task | Example prompt | 
|---|---|
| Build a new model | "Create a model called `fct_daily_revenue`that joins`stg_orders`and`stg_payments`, aggregates revenue by day, and materializes as a table." | 
| Refactor an existing model | "Refactor `fct_orders`to use incremental materialization. Keep existing tests and follow our naming conventions." | 
| Generate tests and docs | "Add `not_null`and`unique`tests to the primary key of`dim_customers`, and generate documentation for all columns." | 

For detailed guidance, patterns, and more examples across SQL, documentation, tests, and semantic models, see the [Prompt cookbook](/guides/prompt-cookbook).

## Related docs

- [About dbt Wizard in the dbt platform](/docs/platform/wizard-platform)
- [Fusion readiness checklist](/docs/fusion/fusion-readiness)
- [Develop with dbt Wizard](/docs/platform/studio-ide/develop-studio-ai)
- [Prompt cookbook](/guides/prompt-cookbook)
- [Semantic models](/docs/build/semantic-models)
- [About dbt AI and intelligence](/docs/dbt-ai/about-dbt-ai)

## Was this page helpful?

This site is protected by reCAPTCHA and the Google [Privacy Policy](https://policies.google.com/privacy) and [Terms of Service](https://policies.google.com/terms) apply.

# Citations

1. Source page: https://docs.getdbt.com/docs/dbt-ai/wizard-ide
