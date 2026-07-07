---
type: Web Page
title: About dbt Canvas | dbt Developer Hub
description: dbt Canvas enables you to quickly create and visualize dbt models through
  a visual, drag-and-drop experience inside of dbt.
resource: https://docs.getdbt.com/docs/platform/canvas
timestamp: '2026-07-07T12:26:22.375929+00:00'
---

# About Canvas EnterpriseEnterprise +

Canvas helps you quickly access and transform data through a visual, drag-and-drop experience and with a built-in AI for custom code generation.

Canvas allows organizations to enjoy the many benefits of code-driven development—such as increased precision, ease of debugging, and ease of validation — while retaining the flexibility to have different contributors develop wherever they are most comfortable. Users can also take advantage of built-in AI for custom code generation, making it an end-to-end frictionless experience.

These models compile directly to SQL and are indistinguishable from other dbt models in your projects:

- Visual models are version-controlled in your backing Git provider.
- All models are accessible across projects in Mesh.
- Models can be materialized into production through dbt orchestration, or be built directly into a user's development schema.
- Integrate with Catalog and the Studio IDE.

## Canvas prerequisites

Before using Canvas, you should:

- Have a dbt Enterprise or Enterprise+ account.
- Have a developer license with user credentials set up.
- Be using one of the following adapters:
- Bigquery
- Databricks
- Redshift
- Snowflake
- Trino
- You can access the Canvas with adapters not listed, but some features may be missing at this time.
 
- Use GitHub, GitLab, or Azure DevOps as your Git provider, connected to dbt via HTTPS.
- SSH connections aren't supported at this time.
- Self-hosted or on-premises deployments of any Git provider aren't supported for Canvas at this time.
 
- Have an existing dbt project already created with a Staging or Production run completed.
- Verify your Development environment is on a supported release track to receive ongoing updates.
- Have read-only access to the Staging environment with the data to be able to execute `run`in the Canvas. To customize the required access for the Canvas user group, refer to Set up environment-level permissions for more information.
- Have the AI-powered features toggle enabled for dbt Copilot.

dbt Wizard is the new and recommended AI agent for governed data development in dbt. It handles the full development lifecycle — investigation, building, validation, and shipping — grounded in your dbt project's lineage, tests, contracts, and metric definitions.

dbt Copilot is separate from dbt Wizard and is dbt's inline AI assistance experience, providing single-click generation of SQL, documentation, tests, and semantic models in Studio IDE, Canvas, and Insights.

Refer to dbt AI FAQs, Billing, and dbt's Terms of Use for more information.

## Feedback

Please note, always review AI-generated code and content as it may produce incorrect results.

To give feedback, please reach out to your dbt Labs account team. We appreciate your feedback and suggestions as we improve Canvas.

## Resources

Learn more about Canvas:

- How to use Canvas
- The Canvas quickstart guide
- Canvas fundamentals course on dbt Learn

## Was this page helpful?

This site is protected by reCAPTCHA and the Google Privacy Policy and Terms of Service apply.

# Citations

1. Source page: https://docs.getdbt.com/docs/platform/canvas
