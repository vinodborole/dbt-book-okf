---
type: Web Page
title: Discover data with Catalog | dbt Developer Hub
description: Learn about Catalog and how to interact with it to understand, improve,
  and leverage your dbt projects.
resource: https://docs.getdbt.com/docs/explore/explore-projects
timestamp: '2026-08-17T06:30:52.316868+00:00'
---

# Discover data with Catalog

With Catalog, you can view your project's [resources](/docs/build/projects) (such as models, tests, and metrics), their lineage, and [model consumption](/docs/explore/view-downstream-exposures) to gain a better understanding of its latest production state.

Use Catalog to navigate and manage your projects within dbt to help you and other data developers, analysts, and consumers discover and leverage your dbt resources. Catalog integrates with the [Studio IDE](/docs/platform/studio-ide/develop-in-studio), [dbt Insights](/docs/explore/dbt-insights), [Orchestrator](/docs/deploy/deployments), and [Canvas](/docs/platform/canvas) to help you develop or view your dbt resources.

## Prerequisites

- You have a dbt account on the [Starter, Enterprise, or Enterprise+ plan](https://www.getdbt.com/pricing/) .
- You have set up a [production](/docs/deploy/deploy-environments#set-as-production-environment) or[staging](/docs/deploy/deploy-environments#create-a-staging-environment) deployment environment for each project you want to explore.
- You have at least one successful job run in the deployment environment. Note that [CI jobs](/docs/deploy/ci-jobs) do not update Catalog.
- You are on the Catalog page. To do this, select **Catalog** from the top-level navigation in dbt.

## Generate metadata

Catalog uses the metadata provided by the [Discovery API](/docs/dbt-apis/discovery-api) to display the details about [the state of your dbt project](/docs/dbt-apis/project-state). The metadata that's available depends on the [deployment environment](/docs/deploy/deploy-environments) you've designated as *production* or *staging* in your dbt project.

Catalog also allows you to ingest metadata from your data warehouse, giving you visibility into external resources in Catalog. For information on supported warehouses, refer to [External metadata ingestion](/docs/explore/external-metadata-ingestion#prerequisites).

## dbt metadata

If you're using a [hybrid project setup](/docs/deploy/hybrid-setup) and uploading artifacts from dbt Core, make sure to follow the [setup instructions](/docs/deploy/hybrid-setup#connect-project-in-dbt-cloud) to connect your project in dbt. This enables Catalog to access and display your metadata correctly.

- To ensure all metadata is available in Catalog, run `dbt build` and`dbt docs generate` as part of your job in your production or staging environment. Running these two commands ensures all relevant metadata (like lineage, test results, documentation, and more) is available in Catalog.
- Catalog automatically retrieves the metadata updates after each job run in the production or staging deployment environment so it always has the latest results for your project. This includes deploy and merge jobs.
  - Note that CI jobs don't update Catalog. This is because they don't reflect the production state and don't provide the necessary metadata updates.
- To view a resource and its metadata, you must define the resource in your project and run a job in the production or staging environment.
- The resulting metadata depends on the [commands](/docs/deploy/job-commands) executed by the jobs.

### When dbt creates model metadata

dbt populates a model's metadata in Catalog when both of the following conditions are met:

- The model is defined in your dbt project (it exists in the manifest).
- The model appears in the `run_results` of a[`dbt build`](/reference/commands/build) ,[`dbt run`](/reference/commands/run) , or[`dbt clone`](/reference/commands/clone) command, regardless of the run's success or failure status. Note that`dbt docs generate` alone does not create model entries in Catalog. It provides supplementary metadata like column details and descriptions for models that already exist.

### When dbt removes model metadata

dbt removes a model's metadata from Catalog in these two cases:

- **Model removed from project** : If a model is deleted from your dbt project (and therefore no longer exists in the manifest), its metadata is removed after a subsequent job run in which the model is no longer included.
- **Environment inactivity** : If an environment has had no job runs in the past 3 months, all metadata for that environment is purged. To prevent this, schedule jobs to run at least once every 3 months.

| To view in Catalog | You must successfully run | 
|---|---|
| All metadata | [dbt build](/reference/commands/build) ,[dbt docs generate](/reference/commands/cmd-docs) , and[dbt source freshness](/reference/commands/source#dbt-source-freshness) together as part of the same job in the environment | 
| Model lineage, details, or results | [dbt run](/reference/commands/run) or[dbt build](/reference/commands/build) on a given model within a job in the environment | 
| Columns and statistics for models, sources, and snapshots | [dbt docs generate](/reference/commands/cmd-docs) within[a job](/docs/explore/build-and-view-your-docs) in the environment | 
| Data test results | [dbt test](/reference/commands/test) or[dbt build](/reference/commands/build) within a job in the environment | 
| Unit test results | [dbt test](/reference/commands/test) or[dbt build](/reference/commands/build) within a job in the environment. Unit tests are typically run in development or CI environments, so their results rarely appear in production Catalog. | 
| Source freshness results | [dbt source freshness](/reference/commands/source#dbt-source-freshness) within a job in the environment | 
| Snapshot details | [dbt snapshot](/reference/commands/snapshot) or[dbt build](/reference/commands/build) within a job in the environment | 
| Seed details | [dbt seed](/reference/commands/seed) or[dbt build](/reference/commands/build) within a job in the environment | 

If your organization works in both dbt Core and Cloud, you can unify these workflows by automatically uploading dbt Core artifacts into dbt Cloud and viewing them in Catalog for a more connected dbt experience. To learn more, visit [hybrid projects](/docs/deploy/hybrid-projects).

### External metadata ingestion [Preview](https://docs.getdbt.com/docs/dbt-versions/product-lifecycles)

Connect directly to your data warehouse with [external metadata ingestion](/docs/explore/external-metadata-ingestion), giving you visibility into tables, views, and other resources that aren't defined in dbt with Catalog.

We create dbt metadata and pull external metadata. Catalog uses the metadata provided by the [Discovery API](/docs/dbt-apis/discovery-api) to display details about the state of your project. The available metadata depends on which [deployment environment](/docs/deploy/deploy-environments) you’ve designated as production or staging in your dbt project.

## Catalog overview

Catalog introduces the ability to widen your search by including dbt resources (models, seeds, snapshots, sources, exposures, and more) across your entire account. This broadens the results returned and gives you greater insight into all the assets across your dbt projects. Learn more in [Global navigation](/docs/explore/global-navigation) or in our [video overview](https://www.loom.com/share/ae93b3d241cd439fbe5f98f5e6872113?).

Navigate the Catalog overview page to access your project's resources and metadata. The page includes the following sections:

- **Search bar** —[Search](#search-resources) for resources in your project by keyword. You can also use filters to refine your search results.
- **Sidebar** — Use the left sidebar to browse your project's[resources, file tree, and database](#browse-with-the-sidebar) in the lower section of the sidebar. You can also browse model[performance](/docs/explore/model-performance) and[project recommendations](/docs/explore/project-recommendations) depending on your plan. Refer to[Availability by plan](#availability-by-plan) for more info.
  - Find your project recommendations within your project's landing page.*
- **Lineage graph** — Explore your project's or account's[lineage graph](#project-lineage) to visualize the relationships between resources.
- **Latest updates** — View the latest changes or issues related to your project's resources, including the most recent job runs, changed properties, lineage, and issues.
- **Marts and public models** — View the[marts](/best-practices/how-we-structure/1-guide-overview#guide-structure-overview) and[public models](/docs/mesh/govern/model-access#access-modifiers) in your project. You can also navigate to all public models in your account through this view.
- **Model query history** — Use[model query history](/docs/explore/model-query-history) to track consumption queries on your models for deeper insights.
- **Visualize downstream exposures** —[Set up](/docs/platform-integrations/downstream-exposures-tableau) and[visualize downstream exposures](/docs/explore/view-downstream-exposures) to automatically expose relevant data models from Tableau to enhance visibility.
- **Data health signals** — View the[data-health-signals](/docs/explore/data-health-signals) for each resource to understand its health and performance.

### Catalog permissions

When using global navigation and searching across your projects, the following permissions apply.

- Your project access permissions determine which dbt projects appear in the left-hand menu of the global navigation.
- In Catalog searches, we use soft access controls, you'll see all matching resources in search results, with clear indicators for items you don't have access to.
- For external metadata, the global platform credential controls which resources metadata users can discover. See [External metadata ingestion](/docs/explore/external-metadata-ingestion) for more details.

### Availability by plan

Catalog is available on all Starter, Enterprise, and Enterprise+ plans. However, certain features are only available on Enterprise and Enterprise+ plans:

| Feature | Starter | Enterprise | Enterprise+ | 
|---|---|---|---|
| Core lineage & resource browsing | ✅ | ✅ | ✅ | 
| [Global navigation](/docs/explore/global-navigation) | ✅ | ✅ | ✅ | 
| [Data health signals](/docs/explore/data-health-signals) | ✅ | ✅ | ✅ | 
| [Model performance](/docs/explore/model-performance) | ❌ | ✅ | ✅ | 
| [Project recommendations](/docs/explore/project-recommendations) | ❌ | ✅ | ✅ | 
| [Column-level lineage](/docs/explore/column-level-lineage) | ❌ | ✅ | ✅ | 
| [Multi-project lineage](/docs/explore/explore-multiple-projects) | ❌ | ✅ | ✅ | 
| [Model query history](/docs/explore/model-query-history) | ❌ | ✅ | ✅ | 
| [Downstream exposures](/docs/explore/view-downstream-exposures) | ❌ | ✅ | ✅ | 
| [Data health tile](/docs/explore/data-tile) | ❌ | ✅ | ✅ | 
| [External metadata ingestion](/docs/explore/external-metadata-ingestion) | ❌ | ✅ | ✅ | 

If you enjoy video courses, check out our [dbt Catalog on-demand course](https://learn.getdbt.com/courses/dbt-catalog) and learn how to best explore your dbt project(s)!

## Explore your project's lineage graph

Catalog provides a visualization of your project's DAG that you can interact with. To access the project's full lineage graph, select **Overview** in the left sidebar and click the **Explore Lineage** button on the main (center) section of the page.

If you don't see the project lineage graph immediately, click **Render Lineage**. It can take some time for the graph to render depending on the size of your project and your computer's available memory. The graph of very large projects might not render so you can select a subset of nodes by using selectors, instead.

The nodes in the lineage graph represent the project's resources and the edges represent the relationships between the nodes. Nodes are color-coded and include iconography according to their resource type.

By default, Catalog shows the project's [applied state](/docs/dbt-apis/project-state#definition-logical-vs-applied-state-of-dbt-nodes) lineage. That is, it shows models that have been successfully built and are available to query, not just the models defined in the project.

To explore the lineage graphs of tests and macros, view [their resource details pages](#view-resource-details). By default, Catalog excludes these resources from the full lineage graph unless a search query returns them as results.

### Example of full lineage graph

To explore a model in your project's lineage graph in Catalog:

1. Select your project in the left sidebar.
2. Click the **View lineage** button.
3. Click a model to view the description.

## Lenses

The **Lenses** feature is available from your [project's lineage graph](#project-lineage) (lower right corner). Lenses are like map layers for your DAG. Lenses make it easier to understand your project's contextual metadata at scale, especially to distinguish a particular model or a subset of models.

When you apply a lens, tags become visible on the nodes in the lineage graph, indicating the layer value along with coloration based on that value. If you're significantly zoomed out, only the tags and their colors are visible in the graph.

Lenses are helpful to analyze a subset of the DAG if you're zoomed in, or to find models/issues from a larger vantage point.

### Example of lenses

Example of applying the **Materialization type** *lens* on a zoomed-out lineage graph. In the bottom-left corner, open **Lenses** and select **Materialization type**. Each node displays a colored badge for its related materialization type:

- Table
- View
- Incremental
- Ephemeral
- Materialized View.

Example of applying the **Test status** *lens* on a lineage graph filtered to models. In the bottom-left corner, open **Lenses** and select **Test status**. Each node displays a colored badge for its latest test status:

- Pass
- Error
- Fail
- Warn
- Skipped
- Reused.

## Keyword search

With Catalog, global navigation provides a search experience allowing you to find dbt resources across all your projects, as well as non-dbt resources in Snowflake.

You can locate resources in your project by performing a keyword search in the search bar. All resource names, column names, resource descriptions, warehouse relations, and code matching your search criteria will be displayed as a list on the main (center) section of the page. When searching for an exact column name, the results show all relational nodes containing that column in their schemas. If there's a match, a notice in the search result indicates the resource contains the specified column. Also, you can apply filters to further refine your search results.

### Example of keyword search

Example of results from searching on the keyword `customers` and applying the filters models, description, and code. [Data health signals](/docs/explore/data-health-signals) are visible to the right of the model name in the search results.

## Browse with the sidebar

From the sidebar, you can browse your project's resources, its file tree, and the database.

- **Resources** tab — All resources in the project organized by type. Select any resource type in the list and all those resources in the project will display as a table in the main section of the page. For a description on the different resource types (like models, metrics, and so on), refer to[About dbt projects](/docs/build/projects) .
  - [Data health signals](/docs/explore/data-health-signals) are visible to the right of the resource name under the**Health** column.
- **File Tree** tab — All resources in the project organized by the file in which they are defined. This mirrors the file tree in your dbt project repository.
- **Database** tab — All resources in the project organized by the database and schema in which they are built. This mirrors your data platform's structure that represents the[applied state](/docs/dbt-apis/project-state) of your project.

## Integrated tool access

Users with a [developer license](/docs/platform/manage-access/about-user-access#license-based-access-control) or an analyst seat* can open a resource directly from the Catalog in the Studio IDE to view its model files, in Insights to query it, or in Canvas for visual editing.

* The [Analyst license type](/docs/platform/manage-access/about-user-access?version=1.12#licenses) is not available for new purchase.

## View model versions

If models in the project are versioned, you can see which [version of the model](/docs/mesh/govern/model-versions) is being applied — `prerelease`, `latest`, and `old` — in the title of the model's details page and in the model list from the sidebar.

## View resource details

You can view the definition and latest run results of any resource in your project. To find a resource and view its details, you can interact with the lineage graph, use search, or browse the Catalog.

The details (metadata) available to you depends on the resource's type, its definition, and the [commands](/docs/deploy/job-commands) that run within jobs in the production environment.

In the upper right corner of the resource details page, you can:

- Click the [Open in Studio IDE](#open-in-ide) icon to examine the resource using the[Studio IDE](/docs/platform/studio-ide/develop-in-studio) .
- Click the Share icon to copy the page's link to your clipboard.

### Example of model details

To view a model's details page in Catalog:

1. Select your project in the sidebar.
2. Click **Models** .
3. Under **Models** , select a model (for example,`customers` ).

On the **General** tab, you can review the description, latest status, and lineage graph. Select **Full Lineage** to open the full graph view.

## Staging environment

Catalog supports views for [staging deployment environments](/docs/deploy/deploy-environments#staging-environment), in addition to the production environment. This gives you a unique view into your pre-production data workflows, with the same tools available in production, while providing an extra layer of scrutiny.

You can explore the metadata from your production or staging environment to inform your data development lifecycle. Just [set a single environment](/docs/deploy/deploy-environments) per dbt project as "production" or "staging," and ensure the proper metadata has been generated then you'll be able to view it in Catalog. Refer to [Generating metadata](/docs/explore/explore-projects#generate-metadata) for more details.

## Related content

## Was this page helpful?

This site is protected by reCAPTCHA and the Google [Privacy Policy](https://policies.google.com/privacy) and [Terms of Service](https://policies.google.com/terms) apply.

# Citations

1. Source page: https://docs.getdbt.com/docs/explore/explore-projects
