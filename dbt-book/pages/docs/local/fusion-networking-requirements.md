---
type: Web Page
title: Fusion networking requirements | dbt Developer Hub
description: Outbound network access requirements for the dbt Fusion engine, including
  adapter drivers, telemetry, and manifest downloads.
resource: https://docs.getdbt.com/docs/local/fusion-networking-requirements
timestamp: '2026-07-27T09:26:00.902932+00:00'
---

# Fusion networking requirements [Preview](https://docs.getdbt.com/docs/dbt-versions/product-lifecycles)

Fusion requires outbound HTTPS access to several endpoints depending on your usage. This page describes each requirement and provides guidance for enterprise environments that restrict outbound traffic.

The following table summarizes all endpoints. See each section below for details.

| Loading table... | 

## Adapter drivers

The Fusion binary does *not* bundle database drivers. Instead, Fusion automatically downloads the correct [ADBC](https://arrow.apache.org/adbc/) driver for your data platform the first time you run a dbt command (such as `dbt run`, `dbt debug`, or `dbt compile`). Fusion detects which driver you need based on your `profiles.yml` configuration and downloads it from the dbt Labs CDN. Fusion distributes all checksums with the binary itself to guarantee authenticity of the downloaded drivers.

Adapter driver downloads require outbound HTTPS access to the dbt CDN:

| Loading table... | 

Fusion handles driver download automatically on first use. The `dbt system install-drivers` command downloads **all** supported drivers (Snowflake, BigQuery, Postgres, Databricks, Redshift, DuckDB, and Salesforce) at once. This is useful if you work across multiple data platforms and want to pre-cache every driver before going offline or switching projects.

### Enterprise proxy considerations

Adapter drivers are native shared libraries (`.dylib` on macOS, `.so` on Linux, `.dll` on Windows). Some enterprise proxy filters and security tools classify these file types as executables and may block the download — even if you allowlist `public.cdn.getdbt.com` at the domain level.

If your organization's proxy blocks adapter driver downloads, work with your IT team to ensure both:

- You allowlist the domain `public.cdn.getdbt.com`.
- Content inspection rules permit downloading native library file types (`.dylib`,`.so`,`.dll`) from that domain.

If you cannot change your proxy configuration, see [Restricted network installation](#restricted-network-installation).

### Restricted network installation

If your environment cannot access `public.cdn.getdbt.com` for adapter driver downloads, you can pre-build a bundle of the Fusion binary and the adapter drivers into a single `.tar.gz` or Docker image and host it on an internally approved fileshare.

For supported adapters, refer to [Fusion requirements](/docs/fusion/supported-features#requirements).

## Telemetry

Fusion sends anonymous usage statistics to help improve the product. If the telemetry endpoint is unreachable (for example, blocked by a firewall or proxy), Fusion logs errors on each invocation.

| Loading table... | 

To suppress these errors without allowlisting the URL, disable telemetry using the options described in [Anonymous usage stats](/reference/global-configs/usage-stats).

## Manifest downloads (dbt platform only) enterprise

For [dbt platform](/docs/platform/about-platform/dbt-platform-features) customers using Fusion locally, Fusion downloads production manifests from dbt platform to enable features like [deferral](/reference/node-selection/defer) and [cross-project references](/docs/mesh/govern/project-dependencies). The [cloud storage provider](/docs/platform/about-platform/access-regions-ip-addresses) hosting your dbt platform cell serves these manifests via **pre-signed URLs**.

The specific hostnames depend on your dbt platform deployment region and the underlying cloud provider. To ensure Fusion can download manifests, allowlist the appropriate storage domain for your region:

| Loading table... | 

Because pre-signed URLs contain region and account-specific hostnames that may change over time, we recommend allowlisting the **base storage domain** for your cloud provider rather than individual URLs:

- **AWS**—- `s3.*.amazonaws.com`
- **Azure**—- `*.blob.core.windows.net`
- **GCP**—- `storage.googleapis.com`

## Was this page helpful?

This site is protected by reCAPTCHA and the Google [Privacy Policy](https://policies.google.com/privacy) and [Terms of Service](https://policies.google.com/terms) apply.

# Citations

1. Source page: https://docs.getdbt.com/docs/local/fusion-networking-requirements
