---
type: Web Page
title: View documentation | dbt Developer Hub
description: Learn how robust documentation for your dbt models helps stakeholders
  discover and understand your datasets.
resource: https://docs.getdbt.com/docs/build/view-documentation
timestamp: '2026-08-03T08:59:59.887670+00:00'
---

# View documentation

dbt provides intuitive and scalable tools for viewing your dbt documentation. Detailed documentation is essential for your developers and other stakeholders to gain shared context for your dbt project.

You can view documentation in three complementary ways, depending on your needs:

| Loading table... |  |  |  |  | 

## Navigating your documentation

The following sections describe how to navigate your documentation in Catalog and dbt Docs.

### Catalog [Starter](https://www.getdbt.com/pricing)[Enterprise](https://www.getdbt.com/pricing)[Enterprise +](https://www.getdbt.com/pricing)

[Catalog](/docs/explore/explore-projects) offers a dynamic, interactive way to explore your models, sources, and lineage.
To access Catalog, navigate to the **Catalog** option in the dbt navigation menu.

Catalog offers users a comprehensive suite of features to enhance data project navigation and understanding, like:

- Interactive lineage visualization for your project's DAG to understand relationships between resources.
- Resource search bar with comprehensive filters to help find project resources efficiently and quickly.
- Model performance insights to access metadata on dbt runs for in-depth analysis of model performance and quality.
- Project recommendations with suggestions to improve test coverage and documentation across your data estate.
- Data health signals to monitor the health and performance of each resource through data health indicators.
- Model query history to track consumption queries on your models to gain deeper insights into data usage.
- Downstream exposures to automatically expose relevant data models from tools like Tableau to enhance visibility.

For additional details and instructions on how to explore your lineage, navigate your resources, view model query history and data health signals, feature availability, and more — refer to [Discover data with Catalog](/docs/explore/explore-projects).

### dbt Docs v2 alpha

dbt Docs v2 is the next-generation open-source catalog experience, available when using the dbt Fusion engine and dbt Core 2.0. It is designed for data consumers (analysts, BI users, data scientists, and stakeholders) who need to understand what data exists, how it was built, and whether they can trust it.

Key improvements over dbt Docs:

- **Performance:** Better handling for large dbt projects. The server reads from compact, pre-built index files rather than loading the full`manifest.json` in the browser.
- **Modernized UI:** Visually aligned with the dbt platform, with better navigation and resource discovery.
- **Semantic Layer metadata:** Surfaces compiled SQL logic, queryable dimensions, and metric definitions from your dbt Semantic Layer.
- **Column-level lineage:** Available when using the dbt Fusion engine.
- **REST API:** Exposes a`/api/v1/` interface so AI agents and external tooling can query metadata without a browser. This makes dbt Docs v2 a context source for MCP servers and coding agents.

To generate and serve dbt Docs v2, use the dbt Fusion engine or dbt Core 2.0 to build your project with `--write-index` (for example, `dbt compile --write-index`). Then, run `dbt docs serve`. Add [`--static-analysis strict`](https://docs.getdbt.com/docs/build/about-static-analysis?version=1.13) to also pull column lineage and richer column type metadata from your warehouse.

Refer to [dbt docs commands](/reference/commands/cmd-docs) for full usage.

#### Self-hosting dbt Docs v2

Because dbt Docs v2 ships as a single self-contained binary (the API and the embedded UI in one executable) that serves from the Parquet index files rather than a live warehouse connection, you can self-host it in a container. This is useful when you want a persistent, shared docs site instead of running `dbt docs serve` locally.

The server is read-only and stateless: it loads the Parquet artifacts from `target/index/` into an in-memory engine at boot. To refresh the docs, rebuild your project with `--write-index` and restart the server.

Before you start, generate the artifacts by building your project with `--write-index` (for example, `dbt compile --write-index`), which writes the Parquet files to `./target/index/`.

- Docker Compose
- Docker

Use the included `docker-compose.yml`, which wires up the build, the artifact mount, the port, and a persistent driver-cache volume. Point `DBT_TARGET_PATH` at your project's `target/` directory (use an absolute path) and start it:

```
DBT_TARGET_PATH=/abs/path/to/project/target docker compose up --build
```
Then, open `http://localhost:8580`.

Use the included `Dockerfile`, which installs the released dbt binary (it doesn't build from source), so the build is quick and needs no cargo toolchain:

```
docker build -f crates/dbt-docs-server/Dockerfile -t dbt-docs-server .
```
Run it, mounting a project `target/` directory that already contains `target/index/*.parquet`:

```
docker run --rm -p 8580:8580 \
  -v "$PWD/target:/data/target:ro" \
  dbt-docs-server
```
Then, open `http://localhost:8580`.

dbt Docs v2 queries the Parquet index through an ADBC DuckDB driver that isn't bundled in the image. On first boot, the server downloads the driver from `public.cdn.getdbt.com` into the cache directory (`/var/cache/dbt`), so the container needs outbound HTTPS access the first time it runs. To avoid re-downloading it on every run (and to run fully offline once warmed), persist the cache with a named volume:

```
docker run --rm -p 8580:8580 \
  -v "$PWD/target:/data/target:ro" \
  -v dbt-adbc-cache:/var/cache/dbt \
  dbt-docs-server
```
### dbt Docs (Legacy)

dbt Docs provides valuable insights into your dbt Core or dbt Developer plan projects. The interface enables you to navigate to the documentation for specific models. That might look something like this:

Here, you can see a representation of the project structure, a markdown description for a model, and a list of all of the columns (with documentation) in the model.

From the dbt Docs page, click the green button in the bottom-right corner of the webpage to expand a "mini-map" of your DAG. This pane displays the immediate parents and children of the model that you're exploring.

In this example, the `fct_subscription_transactions` model only has one direct parent. By clicking the "Expand" button in the top-right corner of the window, we can pivot the graph horizontally and view the full lineage for our model. This lineage is filterable using the `--select` and `--exclude` flags, which are consistent with the semantics of [model selection syntax](/reference/node-selection/syntax). Further, you can right-click to interact with the DAG, jump to documentation, or share links to your graph visualization with your coworkers.

## Deploy the documentation site

Effortlessly deploy documentation in Catalog or dbt Docs to make it available to your teams.

The `dbt docs serve` command is only intended for local/development hosting of the documentation site. Please use one of the methods listed in the next section (or similar) to ensure that your documentation site is hosted securely!

### Catalog [Starter](https://www.getdbt.com/pricing)[Enterprise](https://www.getdbt.com/pricing)[Enterprise +](https://www.getdbt.com/pricing)

Catalog automatically updates documentation after each production or staging job run using the metadata generated. This means it always has the latest results for your project with no manual deployment required. For details on how Catalog uses metadata to automatically update documentation, refer to [Generate metadata](/docs/explore/explore-projects#generate-metadata).

To learn how to deploy your documentation site, see [Build and view your docs with dbt](/docs/explore/build-and-view-your-docs).

### dbt Docs (Legacy)

dbt Docs was built to make it easy to host on the web. The site is "static," meaning you don't need any "dynamic" servers to serve the docs. You can host your documentation in several ways:

- Host on [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/dev/WebsiteHosting.html) (optionally[with IP access restrictions](https://docs.aws.amazon.com/AmazonS3/latest/dev/example-bucket-policies.html#example-bucket-policies-use-case-3) )
- Publish with [Netlify](https://discourse.getdbt.com/t/publishing-dbt-docs-to-netlify/121)
- Use your own web server like Apache/Nginx
- If you're on a dbt Developer plan, see [Build and view your docs with dbt](/docs/explore/build-and-view-your-docs#dbt-docs) to learn how to deploy your documentation site.

Interested in using Catalog for the complete dbt documentation experience, sign up for a free [dbt trial](https://www.getdbt.com/signup) or [contact us](https://www.getdbt.com/contact).

## Was this page helpful?

This site is protected by reCAPTCHA and the Google [Privacy Policy](https://policies.google.com/privacy) and [Terms of Service](https://policies.google.com/terms) apply.

# Citations

1. Source page: https://docs.getdbt.com/docs/build/view-documentation
