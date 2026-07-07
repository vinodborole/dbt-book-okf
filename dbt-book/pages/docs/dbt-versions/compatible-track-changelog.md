---
type: Web Page
title: dbt platform compatible track - changelog | dbt Developer Hub
description: The Compatible release track updates once per month, and it includes
  up-to-date open source versions as of the monthly release.
resource: https://docs.getdbt.com/docs/dbt-versions/compatible-track-changelog
timestamp: '2026-07-07T12:26:22.375929+00:00'
---

# dbt platform compatible track - changelog

Select the **Compatible** and **Extended** release tracks if you need a less-frequent release cadence, the ability to test new dbt releases before they go live in production, and/or ongoing compatibility with the latest open source releases of dbt Core.

Each monthly **Compatible** release includes functionality matching up-to-date open source versions of dbt Core and adapters at the time of release.

For more information, see release tracks.

## June 2026

Release date: June 15, 2026

### dbt cloud-based platform

This compatible release includes functionality from the following versions of dbt Core OSS:

```
dbt-core==1.11.11
# shared interfaces
dbt-adapters==1.22.10
dbt-common==1.37.5
dbt-extractor==0.6.0
dbt-semantic-interfaces==0.9.0
dbt-sl-sdk[sync]==0.13.4
# adapters
dbt-athena==1.10.1
dbt-bigquery==1.11.1
dbt-databricks==1.12.1
dbt-fabric==1.9.4
dbt-postgres==1.10.0
dbt-redshift==1.10.1
dbt-snowflake==1.11.5
dbt-spark==1.10.1
dbt-synapse==1.8.5
dbt-teradata==1.10.2
dbt-trino==1.10.2
```
Changelogs:

- dbt-core 1.11.11
- dbt-adapters 1.22.10
- dbt-common 1.37.5
- dbt-athena 1.10.1
- dbt-bigquery 1.11.1
- dbt-databricks 1.12.1
- dbt-fabric 1.9.4
- dbt-postgres 1.10.0
- dbt-redshift 1.10.1
- dbt-snowflake 1.11.5
- dbt-spark 1.10.1
- dbt-synapse 1.8.5
- dbt-teradata 1.10.2
- dbt-trino 1.10.2

## May 2026

The compatible release scheduled for May 2026 will be skipped in order to stabilize `dbt-core 1.12.0` release across the dbt platform.

Compatible releases will resume in June 2026.

## April 2026

Release date: April 21, 2026

### dbt cloud-based platform

This compatible release includes functionality from the following versions of dbt Core OSS:

```
dbt-core==1.11.8
# shared interfaces
dbt-adapters==1.22.10
dbt-common==1.37.3
dbt-extractor==0.6.0
dbt-semantic-interfaces==0.9.0
dbt-sl-sdk[sync]==0.13.2
# adapters
dbt-athena==1.10.0
dbt-bigquery==1.11.1
dbt-databricks==1.11.7
dbt-fabric==1.9.4
dbt-postgres==1.10.0
dbt-redshift==1.10.1
dbt-snowflake==1.11.4
dbt-spark==1.10.1
dbt-synapse==1.8.4
dbt-teradata==1.10.2
dbt-trino==1.10.1
```
Changelogs:

- dbt-core 1.11.8
- dbt-adapters 1.22.10
- dbt-common 1.37.3
- dbt-athena 1.10.0
- dbt-bigquery 1.11.1
- dbt-databricks 1.11.7
- dbt-fabric 1.9.4
- dbt-postgres 1.10.0
- dbt-redshift 1.10.1
- dbt-snowflake 1.11.4
- dbt-spark 1.10.1
- dbt-synapse 1.8.4
- dbt-teradata 1.10.2
- dbt-trino 1.10.1

## March 2026

The compatible release scheduled for March 2026 will be skipped in order to further stabilize the minor upgrade of `dbt-core==1.11.6` across the dbt platform.

Compatible releases will resume in April 2026.

## February 2026

Release date: February 27, 2026

### dbt cloud-based platform

### Features

- Support partial success result status for Advanced CI

### Dependencies

- Update dbt-databricks upper bound to 1.12

This compatible release includes functionality from the following versions of dbt Core OSS:

```
dbt-core==1.11.6
# shared interfaces
dbt-adapters==1.22.6
dbt-common==1.37.2
dbt-extractor==0.6.0
dbt-semantic-interfaces==0.9.0
dbt-sl-sdk[sync]==0.13.1
# adapters
dbt-athena==1.10.0
dbt-bigquery==1.11.0
dbt-databricks==1.11.5
dbt-fabric==1.9.4
dbt-postgres==1.10.0
dbt-redshift==1.10.1
dbt-snowflake==1.11.2
dbt-spark==1.10.1
dbt-synapse==1.8.4
dbt-teradata==1.10.1
dbt-trino==1.10.1
```
Changelogs:

- dbt-core 1.11.6
- dbt-adapters 1.22.6
- dbt-common 1.37.2
- dbt-athena 1.10.0
- dbt-bigquery 1.11.0
- dbt-databricks 1.11.5
- dbt-fabric 1.9.4
- dbt-postgres 1.10.0
- dbt-redshift 1.10.1
- dbt-snowflake 1.11.2
- dbt-spark 1.10.1
- dbt-synapse 1.8.4
- dbt-teradata 1.10.1
- dbt-trino 1.10.1

## January 2026

Release date: January 22, 2026

### dbt cloud-based platform

### Under the Hood

- Add debug log for local md5 hash for fusion conformance
- Resolve Click CLI UserWarning regarding --target and --profile usage in Advanced CI

This compatible release includes functionality from the following versions of dbt Core OSS:

```
dbt-core==1.10.19
# shared interfaces
dbt-adapters==1.22.5
dbt-common==1.37.2
dbt-extractor==0.6.0
dbt-semantic-interfaces==0.9.0
dbt-sl-sdk[sync]==0.13.1
# adapters
dbt-athena==1.10.0
dbt-bigquery==1.11.0
dbt-databricks==1.10.19
dbt-fabric==1.9.4
dbt-postgres==1.10.0
dbt-redshift==1.10.0
dbt-snowflake==1.11.1
dbt-spark==1.9.3
dbt-synapse==1.8.4
dbt-teradata==1.10.1
dbt-trino==1.10.1
```
Changelogs:

- dbt-core 1.10.19
- dbt-adapters 1.22.5
- dbt-common 1.37.2
- dbt-athena 1.10.0
- dbt-bigquery 1.11.0
- dbt-databricks 1.10.19
- dbt-fabric 1.9.4
- dbt-postgres 1.10.0
- dbt-redshift 1.10.0
- dbt-snowflake 1.11.1
- dbt-spark 1.9.3
- dbt-synapse 1.8.4
- dbt-teradata 1.10.1
- dbt-trino 1.10.1

## December 2025

Release date: December 9, 2025

### dbt cloud-based platform

This compatible release includes functionality from the following versions of dbt Core OSS:

```
dbt-core==1.10.15
# shared interfaces
dbt-adapters==1.16.7
dbt-common==1.33.0
dbt-semantic-interfaces==0.9.0
# adapters
dbt-athena==1.9.5
dbt-bigquery==1.10.3
dbt-databricks==1.10.15
dbt-extractor==0.6.0
dbt-fabric==1.9.4
dbt-postgres==1.9.1
dbt-redshift==1.9.5
dbt-sl-sdk[sync]==0.13.0
dbt-snowflake==1.10.3
dbt-spark==1.9.3
dbt-synapse==1.8.4
dbt-teradata==1.10.0
dbt-trino==1.9.3
```
Changelogs:

- dbt-core 1.10.15
- dbt-adapters 1.16.7
- dbt-common 1.33.0
- dbt-athena 1.9.5
- dbt-bigquery 1.10.3
- dbt-databricks 1.10.15
- dbt-fabric 1.9.4
- dbt-postgres 1.9.1
- dbt-redshift 1.9.5
- dbt-snowflake 1.10.3
- dbt-spark 1.9.3
- dbt-synapse 1.8.4
- dbt-teradata 1.10.0
- dbt-trino 1.9.3

## November 2025

Release date: November 11, 2025

### dbt cloud-based platform

### Under the Hood

- Record source column schemas when `DBT_RECORDER_MODE`is set
- Issue additional column schema retrieval for hardcoded relation references in SQL
- Make source schema recording cache thread-safe
- Record column schemas for deferred relations and unselected dependencies

This compatible release includes functionality from the following versions of dbt Core OSS:

```
dbt-core==1.10.15
# shared interfaces
dbt-adapters==1.16.7
dbt-common==1.33.0
dbt-semantic-interfaces==0.9.0
# adapters
dbt-athena==1.9.5
dbt-bigquery==1.10.3
dbt-databricks==1.10.15
dbt-extractor==0.6.0
dbt-fabric==1.9.4
dbt-postgres==1.9.1
dbt-redshift==1.9.5
dbt-sl-sdk[sync]==0.13.0
dbt-snowflake==1.10.3
dbt-spark==1.9.3
dbt-synapse==1.8.4
dbt-teradata==1.10.0
dbt-trino==1.9.3
```
Changelogs:

- dbt-core 1.10.15
- dbt-adapters 1.16.7
- dbt-common 1.33.0
- dbt-athena 1.9.5
- dbt-bigquery 1.10.3
- dbt-databricks 1.10.15
- dbt-fabric 1.9.4
- dbt-postgres 1.9.1
- dbt-redshift 1.9.5
- dbt-snowflake 1.10.3
- dbt-spark 1.9.3
- dbt-synapse 1.8.4
- dbt-teradata 1.10.0
- dbt-trino 1.9.3

## October 2025

Release date: October 23, 2025

### dbt cloud-based platform

### Under the Hood

- Add instrumentation to adapter methods for reliable debugging traces at the adapter boundary

This compatible release includes functionality from the following versions of dbt Core OSS:

```
dbt-core==1.10.13
# shared interfaces
dbt-adapters==1.16.7
dbt-common==1.33.0
dbt-semantic-interfaces==0.9.0
# adapters
dbt-athena==1.9.5
dbt-bigquery==1.10.2
dbt-databricks==1.10.14
dbt-extractor==0.6.0
dbt-fabric==1.9.4
dbt-postgres==1.9.1
dbt-redshift==1.9.5
dbt-sl-sdk[sync]==0.13.0
dbt-snowflake==1.10.2
dbt-spark==1.9.3
dbt-synapse==1.8.4
dbt-teradata==1.10.0
dbt-trino==1.9.3
```
Changelogs:

- dbt-core 1.10.13
- dbt-adapters 1.16.7
- dbt-common 1.33.0
- dbt-athena 1.9.5
- dbt-bigquery 1.10.2
- dbt-databricks 1.10.14
- dbt-fabric 1.9.4
- dbt-postgres 1.9.1
- dbt-redshift 1.9.5
- dbt-snowflake 1.10.2
- dbt-spark 1.9.3
- dbt-synapse 1.8.4
- dbt-teradata 1.10.0
- dbt-trino 1.9.3

## September 2025

Release date: September 10, 2025

This compatible release includes functionality from the following versions of dbt Core OSS:

```
dbt-core==1.10.11
# shared interfaces
dbt-adapters==1.16.6
dbt-common==1.29.0
dbt-semantic-interfaces==0.9.0
# adapters
dbt-athena==1.9.5
dbt-bigquery==1.10.2
dbt-databricks==1.10.12
dbt-extractor==0.6.0
dbt-fabric==1.9.4
dbt-postgres==1.9.1
dbt-protos==1.0.348
dbt-redshift==1.9.5
dbt-sl-sdk[sync]==0.13.0
dbt-snowflake==1.10.2
dbt-spark==1.9.3
dbt-synapse==1.8.4
dbt-teradata==1.10.0
dbt-trino==1.9.3
```
Changelogs:

- dbt-core 1.10.11
- dbt-adapters 1.16.6
- dbt-common 1.29.0
- dbt-athena 1.9.4
- dbt-bigquery 1.10.2
- dbt-databricks 1.10.12
- dbt-fabric 1.9.4
- dbt-postgres 1.9.1
- dbt-redshift 1.9.5
- dbt-snowflake 1.10.2
- dbt-spark 1.9.3
- dbt-synapse 1.8.4
- dbt-teradata 1.10.0
- dbt-trino 1.9.3

## August 2025

Release date: August 12, 2025

### Notable dbt Core OSS changes

This compatible upgrade brings in a minor update to `dbt-core`, from `dbt-core==1.9.8` to `dbt-core==1.10.8`. Some noteworthy changes from this minor version include:

- Introduction of several new deprecations that warn about project incompatibilities between dbt Core and Fusion engines.
- Support for defining `meta`and`tags`within`config`of columns and exposures, as well as defining`freshness`within`config`of sources. These changes lead to manifest.json minor schema evolutions which may cause an intermittent increase in false positives during`state:modified`comparisons.

### dbt cloud-based platform

### Fixes

- Update generate publications script to add project and env id in generated publication file
- Use JSON stream for publication artifact generation script
- Get environment variables correctly from environment for publication artifacts
- Adding `--resource-type`and`--exclude-resource-type`flags to Semantic Layer commands
- Azure DevOps Private Packages are now properly matched with Private Package Definition in packages.yml

### Under the Hood

- Prepare support for Private Package's URLs with multiple levels
- Disable telemetry client logger
- Update semantic layer SDK to 0.11

This release includes functionality from the following versions of dbt Core OSS:

```
dbt-core==1.10.8
# shared interfaces
dbt-adapters==1.16.3
dbt-common==1.27.1
dbt-semantic-interfaces==0.9.0
dbt-extractor==0.6.0
dbt-protos==1.0.348
# dbt-adapters
dbt-athena==1.9.4
dbt-bigquery==1.10.1
dbt-databricks==1.10.10
dbt-fabric==1.9.4
dbt-postgres==1.9.0
dbt-redshift==1.9.5
dbt-snowflake==1.10.0
dbt-spark==1.9.3
dbt-synapse==1.8.2
dbt-teradata==1.9.3
dbt-trino==1.9.3
```
Changelogs:

- dbt-core 1.10.8
- dbt-adapters 1.16.3
- dbt-common 1.25.0
- dbt-athena 1.9.4
- dbt-bigquery 1.10.1
- dbt-databricks 1.9.7
- dbt-fabric 1.9.4
- dbt-postgres 1.9.0
- dbt-redshift 1.9.5
- dbt-snowflake 1.10.0
- dbt-spark 1.9.3
- dbt-synapse 1.8.2
- dbt-teradata 1.9.3
- dbt-trino 1.9.3

## July 2025

The compatible release slated for July 2025 will be skipped in order to further stabilize the minor upgrade of `dbt-core==1.10.0` (released June 16, 2025) across the dbt platform.

Compatible releases will resume in August 2025.

## June 2025

Release date: June 12, 2025

This release includes functionality from the following versions of dbt Core OSS:

```
dbt-core==1.9.8
# shared interfaces
dbt-adapters==1.15.3
dbt-common==1.25.0
dbt-semantic-interfaces==0.7.4
# adapters
dbt-athena==1.9.4
dbt-bigquery==1.9.1
dbt-databricks==1.9.7
dbt-extractor==0.6.0
dbt-fabric==1.9.4
dbt-postgres==1.9.0
dbt-protos==1.0.317
dbt-redshift==1.9.5
dbt-sl-sdk-internal[sync]==0.7.0
dbt-sl-sdk[sync]==0.7.0
dbt-snowflake==1.9.4
dbt-spark==1.9.2
dbt-synapse==1.8.2
dbt-teradata==1.9.2
dbt-trino==1.9.2
```
Changelogs:

- dbt-core 1.9.8
- dbt-adapters 1.15.3
- dbt-common 1.25.0
- dbt-athena 1.9.4
- dbt-bigquery 1.9.1
- dbt-databricks 1.9.7
- dbt-fabric 1.9.4
- dbt-postgres 1.9.0
- dbt-redshift 1.9.5
- dbt-snowflake 1.9.4
- dbt-spark 1.9.2
- dbt-synapse 1.8.2
- dbt-teradata 1.9.2
- dbt-trino 1.9.1

## May 2025

Release date: May 19, 2025

### dbt cloud-based platform

These changes reflect capabilities that are only available in the dbt platform.

### Fixes

- Get environment variables correctly from the environment for publication artifacts

### Under the hood

- Create JSON schemas for PublicationArtifact and ResolvedProjectsArtifact

This release includes functionality from the following versions of dbt Core OSS:

```
dbt-core==1.9.4
# shared interfaces
dbt-adapters==1.14.8
dbt-common==1.24.0
dbt-semantic-interfaces==0.7.4
# adapters
dbt-athena==1.9.4
dbt-bigquery==1.9.1
dbt-databricks==1.9.7
dbt-fabric==1.9.4
dbt-postgres==1.9.0
dbt-redshift==1.9.5
dbt-snowflake==1.9.4
dbt-spark==1.9.2
dbt-synapse==1.8.2
dbt-teradata==1.9.2
dbt-trino==1.9.1
```
Changelogs:

- dbt-core 1.9.4
- dbt-adapters 1.14.8
- dbt-common 1.24.0
- dbt-athena 1.9.4
- dbt-bigquery 1.9.1
- dbt-databricks 1.9.7
- dbt-fabric 1.9.4
- dbt-postgres 1.9.0
- dbt-redshift 1.9.5
- dbt-snowflake 1.9.4
- dbt-spark 1.9.2
- dbt-synapse 1.8.2
- dbt-teradata 1.9.2
- dbt-trino 1.9.1

## April 2025

Release date: April 9, 2025

### dbt Cloud

These changes reflect capabilities that are only available in dbt Cloud.

### Under the Hood

- Add secondary profiles to profile.py

This release includes functionality from the following versions of dbt Core OSS:

```
dbt-core==1.9.4
# shared interfaces
dbt-adapters==1.14.5
dbt-common==1.17.0
dbt-semantic-interfaces==0.7.4
# adapters
dbt-athena==1.9.3
dbt-bigquery==1.9.1
dbt-databricks==1.9.7
dbt-fabric==1.9.4
dbt-postgres==1.9.0
dbt-redshift==1.9.3
dbt-snowflake==1.9.2
dbt-spark==1.9.2
dbt-synapse==1.8.2
dbt-teradata==1.9.2
dbt-trino==1.9.1
```
Changelogs:

- dbt-core 1.9.4
- dbt-adapters 1.14.5
- dbt-common 1.17.0
- dbt-athena 1.9.3
- dbt-bigquery 1.9.1
- dbt-databricks 1.9.7
- dbt-fabric 1.9.4
- dbt-postgres 1.9.0
- dbt-redshift 1.9.3
- dbt-snowflake 1.9.2
- dbt-spark 1.9.2
- dbt-synapse 1.8.2
- dbt-teradata 1.9.2
- dbt-trino 1.9.1

## March 2025

Release date: March 11, 2025

This release includes functionality from the following versions of dbt Core OSS:

```
dbt-core==1.9.3
# shared interfaces
dbt-adapters==1.14.1
dbt-common==1.15.0
dbt-semantic-interfaces==0.7.4
# adapters
dbt-athena==1.9.2
dbt-bigquery==1.9.1
dbt-databricks==1.9.7
dbt-fabric==1.9.2
dbt-postgres==1.9.0
dbt-redshift==1.9.1
dbt-snowflake==1.9.2
dbt-spark==1.9.2
dbt-synapse==1.8.2
dbt-teradata==1.9.1
dbt-trino==1.9.0
```
Changelogs:

- dbt Core 1.9.3
- dbt-adapters 1.14.1
- dbt-common 1.15.0
- dbt-bigquery 1.9.1
- dbt-databricks 1.9.7
- dbt-fabric 1.9.2
- dbt-postgres 1.9.0
- dbt-redshift 1.9.1
- dbt-snowflake 1.9.2
- dbt-spark 1.9.2
- dbt-synapse 1.8.2
- dbt-teradata 1.9.1
- dbt-trino 1.9.0

## February 2025

Release date: February 12, 2025

### dbt Cloud

These changes reflect capabilities that are only available in dbt.

### Features

- Add `event_time`to cross-project ref artifact.
- Include debug exception message in ObservabilityMetric.

### Fixes

- Adding support for deferral against the new time spine definition.
- Fix error messages for SL query.
- Semantic Layer commands now respect `--favor-state`when running with`--defer`.

This release includes functionality from the following versions of dbt Core OSS:

```
dbt-core==1.9.2
# shared interfaces
dbt-adapters==1.14.0
dbt-common==1.14.0
dbt-semantic-interfaces==0.7.4
# adapters
dbt-athena==1.9.1
dbt-bigquery==1.9.1
dbt-databricks==1.9.4
dbt-fabric==1.9.0
dbt-postgres==1.9.0
dbt-redshift==1.9.0
dbt-snowflake==1.9.1
dbt-spark==1.9.1
dbt-synapse==1.8.2
dbt-teradata==1.9.1
dbt-trino==1.9.0
```
Changelogs:

- dbt Core 1.9.2
- dbt-adapters 1.14.0
- dbt-common 1.14.0
- dbt-bigquery 1.9.1
- dbt-databricks 1.9.4
- dbt-fabric 1.9.0
- dbt-postgres 1.9.0
- dbt-redshift 1.9.0
- dbt-snowflake 1.9.1
- dbt-spark 1.9.1
- dbt-synapse 1.8.2
- dbt-teradata 1.9.1
- dbt-trino 1.9.0

## January 2025

Release date: January 14, 2025

### dbt Cloud

These changes reflect capabilities that are only available in dbt.

### Features

- Filter out external exposures in dbt compare.

### Fixes

- Use `meta.dbt_cloud_id`to`build unique_id`for manually defined exposure for merging against a duplicated exposure.

This release includes functionality from the following versions of dbt Core OSS:

```
dbt-core==1.9.1
# shared interfaces
dbt-adapters==1.13.1
dbt-common==1.14.0
dbt-semantic-interfaces==0.7.4
# adapters
dbt-athena==1.9.0
dbt-bigquery==1.9.1
dbt-databricks==1.9.1
dbt-fabric==1.9.0
dbt-postgres==1.9.0
dbt-redshift==1.9.0
dbt-snowflake==1.9.0
dbt-spark==1.9.0
dbt-synapse==1.8.2
dbt-teradata==1.9.0
dbt-trino==1.9.0
```
Changelogs:

- dbt Core 1.9.1
- dbt-adapters 1.13.1
- dbt-common 1.14.0
- dbt-bigquery 1.9.1
- dbt-databricks 1.9.1
- dbt-fabric 1.9.0
- dbt-postgres 1.9.0
- dbt-redshift 1.9.0
- dbt-snowflake 1.9.0
- dbt-spark 1.9.0
- dbt-synapse 1.8.2
- dbt-teradata 1.9.0
- dbt-trino 1.9.0

## December 2024

Release date: December 12, 2024

This release includes functionality from the following versions of dbt Core OSS:

```
dbt-core==1.9.0
# shared interfaces
dbt-adapters==1.10.4
dbt-common==1.14.0
dbt-semantic-interfaces==0.7.4
# adapters
dbt-athena==1.9.0
dbt-bigquery==1.9.0
dbt-databricks==1.9.0
dbt-fabric==1.8.8
dbt-postgres==1.9.0
dbt-redshift==1.9.0
dbt-snowflake==1.9.0
dbt-spark==1.9.0
dbt-synapse==1.8.2
dbt-teradata==1.8.2
dbt-trino==1.8.5
```
Changelogs:

- dbt Core 1.9.0
- dbt-adapters 1.10.4
- dbt-common 1.14.0
- dbt-bigquery 1.9.0
- dbt-databricks 1.9.0
- dbt-fabric 1.8.8
- dbt-postgres 1.9.0
- dbt-redshift 1.9.0
- dbt-snowflake 1.9.0
- dbt-spark 1.9.0
- dbt-synapse 1.8.2
- dbt-teradata 1.8.2
- dbt-trino 1.8.5

## Was this page helpful?

This site is protected by reCAPTCHA and the Google Privacy Policy and Terms of Service apply.

# Citations

1. Source page: https://docs.getdbt.com/docs/dbt-versions/compatible-track-changelog
