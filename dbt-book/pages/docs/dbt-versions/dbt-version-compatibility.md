---
type: Web Page
title: Version compatibility | dbt Developer Hub
description: Understand how dbt v2, language server, and VS Code extension versions
  map together, and how to verify compatible binaries.
resource: https://docs.getdbt.com/docs/dbt-versions/dbt-version-compatibility
timestamp: '2026-09-14T11:09:00.655444+00:00'
---

# Version compatibility [Preview](https://docs.getdbt.com/docs/dbt-versions/product-lifecycles)

dbt v2, its language server (LSP), and the dbt VS Code extension work together to power local development. This page explains how their versions relate, which combinations are compatible, and how to verify you have matching binaries.

## How versioning works

dbt v2 ships as a single binary that provides both the command-line interface (CLI) and the language server (LSP). Because the CLI and LSP come from the *same* binary, they always share the same version and can't be mismatched.

The dbt VS Code extension keeps its own release version because it follows the VS Code Marketplace release lifecycle. To make compatibility explicit, each extension release declares the range of dbt v2 versions it supports. When the extension starts the LSP, it checks the installed dbt v2 version against that range and surfaces an [actionable error](#troubleshooting-version-issues) if they don't match.

| Component | Example versioning | 
|---|---|
| dbt v2 binary (CLI + LSP) | `2.0.0-preview.N` | 
| dbt VS Code extension | The extension version (for example, `0.36.0` ), with compatible dbt v2 version range | 

## Compatibility matrix

The following table maps each dbt VS Code extension version to the dbt versions it supports. If you let the extension download and manage dbt v2 for you, it always installs a compatible version automatically — you only need this table if you install or pin binaries manually.

| dbt VS Code extension | Min dbt v2 version | Max dbt v2 version | Checksums | Notes | 
|---|---|---|---|---|
| 0.36.x | 2.0.0-preview.90 | — | `checksums-0.36.txt` | Current | 
| 0.35.x | 2.0.0-preview.80 | 2.0.0-preview.89 | `checksums-0.35.txt` | - | 

A dash (-) in the **Max** column means there is no upper bound yet. Any dbt v2 release at or above the minimum is supported.

## Check your installed versions

To confirm your setup is within the supported range, check the version of dbt v2 you have installed:

```
dbt --version
```
For a machine-readable summary you can paste into a bug report or parse in tooling, add the `--format json` flag:

```
dbt --version --format json
```
For details on the full output, refer to [About dbt --version](/reference/commands/version).

## Verify binaries for manual and air-gapped installs

If you install dbt v2 manually in an air-gapped or firewall-restricted environment where the extension can't download binaries for you, use the [compatibility matrix](#compatibility-matrix) to pick a version that matches your dbt VS Code extension, then verify the download before you distribute it.

1. 
From the compatibility matrix, note the dbt v2 version range for your extension version.
2. 
Download the matching dbt v2 binary and its checksum file.
3. 
Verify the checksum before installing or distributing the binary: 
  - Mac / Linux
  - Windows (PowerShell)
 ```
shasum -a 256 -c checksums-0.36.txt
```
```
Get-FileHash .\dbt.exe -Algorithm SHA256
```
Compare the printed hash against the value in the checksum file.
4. 
Point the dbt VS Code extension at the verified binary using the `dbt.fusionPath` setting. Refer to[dbt extension settings](/docs/configure-dbt-extension#dbt-extension-settings) .

For network and proxy requirements, and how to pre-build an offline bundle, refer to [Networking requirements](/docs/local/dbt-networking-requirements#restricted-network-installation).

## Known-bad releases

If a shipped dbt v2 release is later found to contain a regression, dbt Labs flags it as a known-bad release. When you have a flagged version installed, the dbt VS Code extension shows a warning notification telling you which version to update to, even if that version is otherwise within the supported range.

Air-gapped users who don't have outbound network access can distribute the known-bad releases manifest alongside their binary bundle and point the extension at the local copy with the `dbt.badReleasesManifestPath` setting. Refer to [dbt extension settings](/docs/configure-dbt-extension#dbt-extension-settings).

## Troubleshooting version issues

If the extension can't find, start, or verify a compatible dbt v2 binary, it surfaces an actionable error with a link or button to resolve it. Refer to the [dbt VS Code extension troubleshooting](/docs/sign-in-dbt-extension#troubleshooting) section for the full list of messages and fixes.

## Was this page helpful?

This site is protected by reCAPTCHA and the Google [Privacy Policy](https://policies.google.com/privacy) and [Terms of Service](https://policies.google.com/terms) apply.

# Citations

1. Source page: https://docs.getdbt.com/docs/dbt-versions/dbt-version-compatibility
