---
type: Web Page
title: Install dbt | dbt Developer Hub
description: Learn how to install the dbt CLI and other tools in your Windows, macOS,
  or Linux environment
resource: https://docs.getdbt.com/docs/local/install-dbt?version=1.0
timestamp: '2026-08-31T12:02:36.702022+00:00'
---

# Install dbt

Get dbt running on your machine in a few minutes. Installing dbt gives you Fusion by default: the current, free-to-use experience for v2. Choose your preferred installation method:

## Install dbt [Preview](https://docs.getdbt.com/docs/dbt-versions/product-lifecycles)

- pip
- Homebrew (macOS)
- curl (macOS/Linux)
- winget (Windows)
- Windows (PowerShell)

```
python -m pip install --pre dbt
```
To upgrade later, run `python -m pip install --upgrade --pre dbt`.

```
brew tap dbt-labs/dbt
brew install dbt-labs/dbt/dbt
```
To upgrade later, run `brew upgrade dbt`.

```
curl -fsSL https://public.cdn.getdbt.com/fs/install/install.sh | sh -s -- --update
```
This installs the dbt binary to `~/.local/bin/dbt` and adds that directory to your `$PATH`. See [uninstalling a curl install](#faqs) if you ever need to remove it.

Close and reopen your terminal (or run `exec $SHELL`) so the new `$PATH` is recognized.

To upgrade later, run `dbt system update`.

```
winget install --id dbtLabs.dbt --exact
```
To install a specific version, run `winget install --id dbtLabs.dbt --exact --version <version>`.

```
irm https://public.cdn.getdbt.com/fs/install/install.ps1 | iex
```
Close and reopen your shell (or run `Start-Process powershell`) so the new `Path` is recognized.

To upgrade later, run `dbt system update`.

- 
Verify your installation: ```
dbt --version
```
- 
With dbt v2, you can start using the Fusion experience right away. For the best v2 editor experience, install the dbt VS Code extension to use features like autocomplete, inline errors, and lineage. For full LSP features and other richer Fusion capabilities, run `dbt login` to sign in with a free dbt platform account:```
dbt login
```

Refer to the [dbt VS Code extension docs](/docs/about-dbt-extension) for more info.

If you or your org has a strict requirement to use the open-source runtime, install it [here](/docs/local/install-dbt-v2).

## Troubleshooting

Common issues and resolutions:

- **dbt command not found:** Add the installation location to your`$PATH` .
- **Version conflicts:** Check that no other dbt Core or dbt platform CLI versions are installed or active on your machine.
- **Installation permissions:** Make sure your user account can install software locally.

## FAQs

## More information about dbt v2

## Next steps

- Configure [environment variables](/docs/local/configure-environment-variables) to manage credentials.
- Configure your [profiles.yml](/docs/local/profiles.yml#location-of-profilesyml) file.
- Configure your [data platform connection](/docs/local/connect-data-platform/about-dbt-connections) .
- Create your first [dbt project](/docs/build/projects) using the[`dbt init`](/reference/commands/init) command.

## Was this page helpful?

This site is protected by reCAPTCHA and the Google [Privacy Policy](https://policies.google.com/privacy) and [Terms of Service](https://policies.google.com/terms) apply.

# Citations

1. Source page: https://docs.getdbt.com/docs/local/install-dbt?version=1.0
