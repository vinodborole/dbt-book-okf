---
type: Web Page
title: About Hybrid projects | dbt Developer Hub
description: Learn how to upload dbt v1 artifacts into the dbt platform to create
  and set up hybrid projects.
resource: https://docs.getdbt.com/docs/deploy/hybrid-projects
timestamp: '2026-09-14T11:09:00.655444+00:00'
---

# About Hybrid projects

With Hybrid projects, your organization can adopt complementary dbt v1 and dbt workflows (where some teams deploy projects in dbt v1 and others in dbt) and seamlessly integrate these workflows by automatically uploading dbt v1 [artifacts](/reference/artifacts/dbt-artifacts) into dbt.

Available in public preview

Hybrid projects is available in public preview to [dbt Enterprise accounts](https://www.getdbt.com/pricing).

dbt v1 users can seamlessly upload [artifacts](/reference/artifacts/dbt-artifacts) like [run results.json](/reference/artifacts/run-results-json), [manifest.json](/reference/artifacts/manifest-json), [catalog.json](/reference/artifacts/catalog-json), [sources.json](/reference/artifacts/sources-json), and so on — into dbt after executing a run in the dbt v1 command line interface (CLI), which helps:

- Collaborate with dbt + dbt v1 users by enabling them to visualize and perform [cross-project references](/docs/mesh/govern/project-dependencies#how-to-write-cross-project-ref) to dbt models that live in dbt v1 projects.
- (Coming soon) New users interested in the [Canvas](/docs/platform/canvas) can build off of dbt models already created by a central data team in dbt v1 rather than having to start from scratch.
- dbt v1 and dbt users can navigate to [Catalog](/docs/explore/explore-projects) and view their models and assets. To view Catalog, you must have a[read-only seat](/docs/platform/manage-access/seats-and-users) .

## Prerequisites

To upload artifacts, make sure you meet these prerequisites:

- Your organization is on a [dbt Enterprise+ plan](https://www.getdbt.com/pricing)
- You're on [dbt's release tracks](/docs/dbt-versions/dbt-release-tracks) and your dbt v1 project is on dbt v1.10 or higher
- [Configured](/docs/deploy/hybrid-setup#connect-project-in-dbt-cloud) a hybrid project in dbt.
- Updated your existing dbt v1 project with latest changes and [configured it with model access](/docs/deploy/hybrid-setup#make-dbt-models-public) :
  - Ensure models that you want to share with other dbt projects use `access: public` in their model configuration. This makes the models more discoverable and shareable
  - Learn more about [access modifier](/docs/mesh/govern/model-access#access-modifiers) and how to set the[`access` config](/reference/resource-configs/access)
- Ensure models that you want to share with other dbt projects use 
- Update [dbt permissions](/docs/platform/manage-access/enterprise-permissions) to create a new project in dbt

**Note:** Uploading artifacts doesn't count against dbt run slots.

## Was this page helpful?

This site is protected by reCAPTCHA and the Google [Privacy Policy](https://policies.google.com/privacy) and [Terms of Service](https://policies.google.com/terms) apply.

0

# Citations

1. Source page: https://docs.getdbt.com/docs/deploy/hybrid-projects
