---
type: Web Page
title: About dbt projects | dbt Developer Hub
description: A dbt project informs dbt about the context of your project and how to
  transform your data (build your data sets). By design, dbt enforces the top-level
  structure of a dbt project such as the dbt_project.yml file, the models directory,
  the snapshots directory, and so on. Within the directories of the top-level, you
  can organize your project in any way that meets the needs of your organization and
  data pipeline.
resource: https://docs.getdbt.com/docs/build/projects
timestamp: '2026-07-09T12:17:13.936187+00:00'
---

# About dbt projects

A dbt project informs dbt about the context of your project and how to transform your data (build your data sets). By design, dbt enforces the top-level structure of a dbt project such as the `dbt_project.yml` file, the `models` directory, the `snapshots` directory, and so on. Within the directories of the top-level, you can organize your project in any way that meets the needs of your organization and data pipeline.

At a minimum, all a project needs is the `dbt_project.yml` project configuration file. dbt supports a number of different resources, so a project may also include:

| Loading table... | 

When building out the structure of your project, you should consider these impacts on your organization's workflow:

- **How would people run dbt commands**— Selecting a path
- **How would people navigate within the project**— Whether as developers in the Studio IDE or stakeholders from the docs
- **How would people configure the models**— Some bulk configurations are easier done at the directory level so people don't have to remember to do everything in a config block with each new model

## Project configuration

Every dbt project includes a project configuration file called `dbt_project.yml`. It defines the directory of the dbt project and other project configurations.

Edit `dbt_project.yml` to set up common project configurations such as:

| Loading table... | 

For complete details on project configurations, see [dbt_project.yml](/reference/dbt_project.yml).

## Project subdirectories

You can use the Project subdirectory option in dbt to specify a subdirectory in your git repository that dbt should use as the root directory for your project. This is helpful when you have multiple dbt projects in one repository or when you want to organize your dbt project files into subdirectories for easier management.

To use the Project subdirectory option in dbt, follow these steps:

- 
Click your account name in the bottom left and select **Your profile**.
- 
Under **Projects**, select the project you want to configure as a project subdirectory.
- 
Select **Edit**on the lower right-hand corner of the page.
- 
In the **Project subdirectory**field, add the name of the subdirectory. For example, if your project YAML files are located in a subdirectory called`<repository>/finance`, you would enter`finance`as the subdirectory.- You can also reference nested subdirectories. For example, if your project YAML files are located in `<repository>/teams/finance`, you would enter`teams/finance`as the subdirectory.**Note**: You do not need a leading or trailing`/`in the Project subdirectory field.
 
- You can also reference nested subdirectories. For example, if your project YAML files are located in 
- 
Click **Save**when you've finished.

After configuring the Project subdirectory option, dbt will use it as the root directory for your dbt project. This means that dbt commands, such as `dbt run` or `dbt test`, will operate on files within the specified subdirectory. If there is no `dbt_project.yml` file in the Project subdirectory, you will be prompted to initialize the dbt project.

Some [plans](https://www.getdbt.com/pricing) support only one dbt project, while [Enterprise-tier plans](https://www.getdbt.com/contact) allow multiple projects and [cross-project references](/best-practices/how-we-mesh/mesh-1-intro) with Mesh.

## New projects

You can create new projects and [share them](/docs/platform/git/git-version-control) with other people by making them available on a hosted git repository like GitHub, GitLab, and BitBucket.

After you set up a connection with your data platform, you can [initialize your new project in dbt](/guides) and start developing. Or, run [dbt init from the command line](/reference/commands/init) to set up your new project.

During project initialization, dbt creates sample model files in your project directory to help you start developing quickly.

## Sample projects

If you want to explore dbt projects more in-depth, you can clone dbt Lab’s [Jaffle shop](https://github.com/dbt-labs/jaffle_shop) on GitHub. It's a runnable project that contains sample configurations and helpful notes.

If you want to see what a mature, production project looks like, check out the [GitLab Data Team public repo](https://gitlab.com/gitlab-data/analytics/-/tree/master/transform/snowflake-dbt).

## Related docs

## Was this page helpful?

This site is protected by reCAPTCHA and the Google [Privacy Policy](https://policies.google.com/privacy) and [Terms of Service](https://policies.google.com/terms) apply.

# Citations

1. Source page: https://docs.getdbt.com/docs/build/projects
