---
type: Web Page
title: Install dbt CLI | dbt Developer Hub
description: Instructions for installing and configuring dbt platform's CLI tool.
resource: https://docs.getdbt.com/docs/platform/dbt-cli-installation
timestamp: '2026-07-20T08:36:39.138771+00:00'
---

# Install dbt CLI

The dbt platform natively supports developing using a command line interface (CLI), empowering team members to contribute with enhanced flexibility and collaboration. The dbt CLI allows you to run dbt commands against your dbt platform development environment from your local command line.

dbt commands run against the platform's infrastructure and benefit from:

- Secure credential storage in the dbt platform
- [Automatic deferral](/docs/platform/about-defer)of build artifacts to your project's production environment
- Speedier, lower-cost builds
- Support for dbt Mesh ([cross-project](/docs/mesh/govern/project-dependencies))`ref`

[Diagram of how the dbt CLI works with dbt's infrastructure to run dbt commands from your local command line.](#)

## Prerequisites

The dbt CLI is available in all [deployment regions](/docs/platform/about-platform/access-regions-ip-addresses) and for both multi-tenant and single-tenant accounts.

- For the best dbt CLI experience, install the platform CLI on a machine that doesn't already have the dbt Core or Fusion CLI installed.
- If you installed the dbt Core CLI in a virtual environment, deactivate that environment or create an alias for the platform CLI before you run platform CLI commands.
- If you installed the Fusion CLI locally, create an alias for the platform CLI before you run platform CLI commands.

Refer to the [FAQs](#faqs) for more information about managing multiple dbt CLI tools and creating an alias.

See the [Hybrid development with dbt platform  and Fusion](/guides/fusion-platform-local-workflow) guide to keep credentials, environment variables, and Fusion versions in sync across your local CLI and dbt platform.

## Install dbt CLI

You can install the dbt CLI via the command line by using one of the following methods:

- macOS (brew)
- Windows (native executable)
- Linux (native executable)
- Existing dbt Core users (pip)

Before you begin, make sure you have [Homebrew installed](http://brew.sh/) in your code editor or command line terminal. Refer to the [FAQs](#faqs) if your operating system runs into path conflicts.

- Verify that you don't already have dbt Core installed by running the following command:

```
which dbt
```
If the output is `dbt not found`, then that confirms you don't have it installed.

`pip uninstall dbt` to uninstall dbt CoreIf you've installed dbt Core globally in some other way, uninstall it first before proceeding:

```
pip uninstall dbt
```
- 
Install the dbt CLI with Homebrew: - First, remove the `dbt-labs`tap, the separate repository for packages, from Homebrew. This prevents Homebrew from installing packages from that repository:`brew untap dbt-labs/dbt`
- Then, add and install the dbt CLI as a package:
If you have multiple taps, use`brew tap dbt-labs/dbt-cli`
 brew install dbt`brew install dbt-labs/dbt-cli/dbt`.
 
- First, remove the 
- 
Verify your installation by running `dbt --help`in the command line. If you see the following output, you installed it correctly:`The dbt CLI - an ELT tool for running SQL transformations and data models in dbt...`If you don't see this output, check that you've deactivated pyenv or venv and don't have a global dbt version installed. - Note that you no longer need to run the `dbt deps`command when your environment starts. Previously, initialization required this step. However, you should still run`dbt deps`if you make any changes to your`packages.yml`file.
 
- Note that you no longer need to run the 
- 
Clone your repository to your local computer using `git clone`. For example, to clone a GitHub repo using HTTPS format, run`git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY`.
- 
After cloning your repo, [configure](/docs/platform/configure-dbt-cli)the dbt CLI for your dbt project. This lets you run dbt commands like`dbt environment show``dbt compile`to compile your project and validate models and tests. You can also add, edit, and synchronize files with your repo.

Refer to the [FAQs](#faqs) if your operating system runs into path conflicts.

- 
Download the latest Windows release for your platform from [GitHub](https://github.com/dbt-labs/dbt-cli/releases).
- 
Extract the `dbt.exe`executable into the same folder as your dbt project.

Advanced users can configure multiple projects to use the same dbt CLI by:

- Placing the executable file (`.exe`) in the "Program Files" folder
- [Adding it to their Windows PATH environment variable](https://medium.com/@kevinmarkvi/how-to-add-executables-to-your-path-in-windows-5ffa4ce61a53)
- Saving it where needed

Note that if you're using VS Code, you must restart it to pick up modified environment variables.

- 
Verify your installation by running `./dbt --help`in the command line. If you see the following output, you installed it correctly:`The dbt CLI - an ELT tool for running SQL transformations and data models in dbt...`If you don't see this output, check that you've deactivated pyenv or venv and don't have a global dbt version installed. - Note that you no longer need to run the `dbt deps`command when your environment starts. Previously, initialization required this step. However, you should still run`dbt deps`if you make any changes to your`packages.yml`file.
 
- Note that you no longer need to run the 
- 
Clone your repository to your local computer using `git clone`. For example, to clone a GitHub repo using HTTPS format, run`git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY`.
- 
After cloning your repo, [configure](/docs/platform/configure-dbt-cli)the dbt CLI for your dbt project. This lets you run dbt commands like`dbt environment show``dbt compile`to compile your project and validate models and tests. You can also add, edit, and synchronize files with your repo.

Refer to the [FAQs](#faqs) if your operating system runs into path conflicts.

- 
Download the latest Linux release for your platform from [GitHub](https://github.com/dbt-labs/dbt-cli/releases). (Pick the file based on your CPU architecture)
- 
Extract the `dbt-cli`binary to the same folder as your dbt project.

```
tar -xf dbt_0.29.9_linux_amd64.tar.gz
./dbt --version
```
Advanced users can configure multiple projects to use the same dbt CLI executable by adding it to their PATH environment variable in their shell profile.

- 
Verify your installation by running `./dbt --help`in the command line. If you see the following output, you installed it correctly:`The dbt CLI - an ELT tool for running SQL transformations and data models in dbt...`If you don't see this output, check that you've deactivated pyenv or venv and don't have a global dbt version installed. - Note that you no longer need to run the `dbt deps`command when your environment starts. Previously, initialization required this step. However, you should still run`dbt deps`if you make any changes to your`packages.yml`file.
 
- Note that you no longer need to run the 
- 
Clone your repository to your local computer using `git clone`. For example, to clone a GitHub repo using HTTPS format, run`git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY`.
- 
After cloning your repo, [configure](/docs/platform/configure-dbt-cli)the dbt CLI for your dbt project. This lets you run dbt commands like`dbt environment show``dbt compile`to compile your project and validate models and tests. You can also add, edit, and synchronize files with your repo.

If you already have dbt Core installed, the dbt CLI may conflict. Here are some considerations:

- **Prevent conflicts**
 Use both the dbt CLI and dbt Core with- `pip`and create a new virtual environment.
- **Use both dbt CLI and dbt Core with brew or native installs**
 If you use Homebrew, consider aliasing the dbt CLI as "dbt-cli" to avoid conflict. For more details, check the- [FAQs](#faqs)if your operating system experiences path conflicts.
- **Reverting to dbt Core from the dbt CLI**
 If you've already installed the dbt CLI and need to switch back to dbt Core:
 - Uninstall the dbt CLI using the command: `pip uninstall dbt`
- Reinstall dbt Core using the following command, replacing "adapter_name" with the appropriate adapter name:
For example, if you use Snowflake as an adapter, run:`python -m pip install dbt-adapter_name --force-reinstall``python -m pip install dbt-snowflake --force-reinstall`
 
- Uninstall the dbt CLI using the command: 

Before installing the dbt CLI, make sure you have Python installed and your virtual environment (venv or pyenv) configured. If you already have a Python environment configured, you can skip to the [pip installation step](#install-dbt-cloud-cli-in-pip).

### Install a virtual environment

We recommend using virtual environments (venv) to isolate the `dbt-cli` environment.

- 
Create a new virtual environment named "dbt-cli" with this command: `python3 -m venv dbt-cli`
- 
Activate the virtual environment each time you create a shell window or session, depending on your operating system: - For Mac and Linux, use: `source dbt-cli/bin/activate`
- For Windows, use: `dbt-cli\Scripts\activate`
 
- For Mac and Linux, use: 
- 
(Mac and Linux only) Create an alias to activate your dbt environment with every new shell window or session. You can add the following to your shell's configuration file (for example, `$HOME/.bashrc, $HOME/.zshrc`) while replacing`<PATH_TO_VIRTUAL_ENV_CONFIG>`with the path to your virtual environment configuration:`alias env_dbt='source <PATH_TO_VIRTUAL_ENV_CONFIG>/bin/activate'`

### Install dbt CLI in pip

- (Optional) If you already have dbt Core installed, this installation will override that package. Check your dbt Core version in case you need to reinstall it later by running the following command:

```
dbt --version
```
- Make sure you're in your virtual environment and run the following command to install the dbt CLI:

```
pip install dbt --no-cache-dir
```
If there are installation issues, running the command with the `--force-reinstall` argument might help:

```
pip install dbt --no-cache-dir --force-reinstall
```
- (Optional) To revert to dbt Core, first uninstall both the dbt CLI and dbt Core. Then reinstall dbt Core.

```
pip uninstall dbt-core dbt
pip install dbt-adapter_name --force-reinstall
```
- 
Clone your repository to your local computer using `git clone`. For example, to clone a GitHub repo using HTTPS format, run`git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY`.
- 
After cloning your repo, [configure](/docs/platform/configure-dbt-cli)the dbt CLI for your dbt project. This lets you run dbt commands like`dbt environment show``dbt compile`to compile your project and validate models and tests. You can also add, edit, and synchronize files with your repo.

## Update dbt CLI

The following instructions explain how to update the dbt CLI to the latest version depending on your operating system.

- macOS (brew)
- Windows (executable)
- Linux (executable)
- Existing dbt Core users (pip)

To update the dbt CLI, run `brew update` and then `brew upgrade dbt`.

To update, follow the [Windows installation instructions](/docs/platform/dbt-cli-installation?install=windows#install-dbt-cloud-cli) and replace the existing `dbt.exe` executable with the new one.

To update, follow the [Linux installation instructions](/docs/platform/dbt-cli-installation?install=linux#install-dbt-cloud-cli) and replace the existing `dbt` executable with the new one.

To update:

- Make sure you're in your virtual environment
- Run `python -m pip install --upgrade dbt`.

## Considerations

The dbt CLI doesn't currently support relative paths in the [ packages.yml file](/docs/build/packages). Instead, use the 

[Studio IDE](/docs/platform/studio-ide/develop-in-studio), which supports relative paths in this scenario.

Here's an example of a [local package](/docs/build/packages#local-packages) configuration in the `packages.yml` that won't work with the dbt CLI:

```
# repository_root/my_dbt_project_in_a_subdirectory/packages.yml
packages:
  - local: ../shared_macros
```
In this example, `../shared_macros` is a relative path that tells dbt to look for:

- `..`— Go one directory up (to- `repository_root`).
- `/shared_macros`— Find the- `shared_macros`folder in the root directory.

To work around this limitation, use the [Studio IDE](/docs/platform/studio-ide/develop-in-studio), which fully supports relative paths in `packages.yml`.

## dbt Wizard

[dbt Wizard](/docs/dbt-ai/wizard-quickstart) is an AI agent purpose-built for analytics engineering. It's grounded in your dbt project through a [native metadata engine](/docs/dbt-ai/wizard-how-it-works#native-metadata-engine) — a structured context index of your project's lineage, model health, test coverage, and semantic definitions. Before the agent writes a single line, it knows which models are healthy, what depends on what, and where gaps in tests or documentation exist.

- **Build and refactor from natural language**: Describe the change, get a reviewable diff before anything is written to disk.
- **Validate in a tight loop**: Every proposed change compiles and runs against your warehouse, catching issues before they reach production.
- **Navigate with full project context**: Traverse the- [DAG](/docs/explore/explore-projects), surface downstream impact, and flag affected models, tests, and metrics before acting.

For data practitioners working with a self-hosted installation, this means AI assistance grounded in your actual project state ‐ not a generic code assistant. Bring your own key to experience the full agentic analytics engineering loop. Refer to the [dbt Wizard quickstart](/docs/dbt-ai/wizard-quickstart) to get started.

## FAQs

## Was this page helpful?

This site is protected by reCAPTCHA and the Google [Privacy Policy](https://policies.google.com/privacy) and [Terms of Service](https://policies.google.com/terms) apply.

# Citations

1. Source page: https://docs.getdbt.com/docs/platform/dbt-cli-installation
