---
type: Web Page
title: dbt-releases | dbt Developer Hub
description: Track current versions and release history for v2.
resource: https://docs.getdbt.com/docs/dbt/dbt-releases
timestamp: '2026-09-28T12:14:54.796065+00:00'
---

# Self-hosted dbt releases

This page shows release information for local builds of dbt v2 only. v2 releases on the dbt platform adhere to the [release tracks](/docs/dbt-versions/dbt-release-tracks) categories, giving you control over release cadence and stability.

Track current versions and full release history for v2. This data updates live from dbt release channels.

Each of the versions on this page links to the matching section in the [v2 changelog](https://github.com/dbt-labs/dbt/blob/main/CHANGELOG-dbt.md) on GitHub.

## Release channels

dbt v2 is distributed through three release channels:

| Channel | Description | Stability | 
|---|---|---|
| `latest` | The known `good` stable version | ✅ Recommended for production | 
| `canary` | The latest version to be officially released | ⚠️ Most recent stable version but still undergoing thorough testing | 
| `dev` | The latest development build | ❌ May be unstable; may not have passed all internal tests | 

## Known-bad releases

If a shipped v2 release is later found to contain a regression, dbt Labs flags it as a known-bad release. If you have a flagged version installed, the dbt VS Code extension shows a warning notification telling you which version to update to. To move off a flagged version, update it using your installation method (for example, pip or Homebrew). For details, including how air-gapped users receive these notifications, refer to [Known-bad releases](/docs/dbt-versions/dbt-version-compatibility#known-bad-releases).

## dbt platform release tracks

On dbt platform, each [environment](/docs/deploy/deploy-environments) uses the account default or your chosen **release track**. Release tracks control how often that environment receives new v2 builds. They're separate from the local CLI release channels in the previous section.

For cadence, plan availability, and API values (`nightly`, `stable`, and more), refer to [release tracks](/docs/dbt-versions/dbt-release-tracks#dbt-v2-release-tracks). To change the release track for an environment, follow [Upgrade dbt in dbt platform](/docs/dbt-versions/upgrade-dbt-platform-version).

The **Current versions** cards and full release list below pull the public v2 manifest used for *local* installs (`dev`, `canary`, `latest`). You should use [release tracks](/docs/dbt-versions/dbt-release-tracks) for dbt platform planning.

## Updating your self-hosted installation

The following commands apply only to *local* installations of dbt. They don't affect which v2 build your dbt platform environments use. Instead, you can set a [release track](https://github.com/docs/dbt-versions/dbt-release-tracks#dbt-v2-release-tracks) per environment in dbt platform.

Running the system update command without a version flag installs the `latest` stable release:

```
dbt system update
```
To install a specific channel or version, pass the `--version` flag:

```
dbt system update --version canary    # Install the canary release
dbt system update --version dev       # Install the dev release
dbt system update --version 2.0.0     # Install a specific version
```
### All releases

[v2.0.6](https://github.com/dbt-labs/dbt/blob/main/CHANGELOG-dbt.md#206)GoodDevnightlyCanaryLateststableST Mondayst-monday-stableST Wednesdayst-wednesday-stableST Thursdayst-thursday-stable

**johnchappelledbt**Sep 24, 2026, 09:05 PM

**xuliangs**Sep 17, 2026, 10:36 PM

**itsnamangoyal**Sep 14, 2026, 05:28 PM

[v2.0.0-preview.218](https://github.com/dbt-labs/dbt/blob/main/CHANGELOG-dbt.md#200-preview218)GoodDevnightlyCanaryLatestST MondayST WednesdaystableST Thursdayst-monday-stablest-wednesday-stablest-thursday-stable

**mishamsk**Sep 14, 2026, 04:22 PM

**github-merge-queue**Aug 26, 2026, 08:59 AM

**mishamsk**Aug 25, 2026, 11:15 PM

**mach-kernel**Aug 25, 2026, 03:50 PM

[v2.0.0-preview.212](https://github.com/dbt-labs/dbt/blob/main/CHANGELOG-dbt.md#200-preview212)GoodDevnightlyCanarystablest-monday-stableLatestst-wednesday-stableextendedst-thursday-stablest-monday-extendedst-wednesday-extendedst-thursday-extended

**johnchappelledbt**Sep 24, 2026, 09:05 PM

**jeremyhutt11**Aug 26, 2026, 11:46 PM

[v2.0.0-preview.209](https://github.com/dbt-labs/dbt/blob/main/CHANGELOG-dbt.md#200-preview209)GoodDevnightlyCanarystableLatestST Mondayst-monday-stableST Wednesdayst-wednesday-stableST Thursdayst-thursday-stable

**TimKlense**Aug 20, 2026, 09:09 PM

**github-merge-queue**Aug 8, 2026, 08:59 AM

[v2.0.0-preview.205](https://github.com/dbt-labs/dbt/blob/main/CHANGELOG-dbt.md#200-preview205)GoodDevnightlyCanarystableLatestST Mondayst-monday-stableST Wednesdayst-wednesday-stableST Thursdayst-thursday-stable

**akbog**Aug 14, 2026, 02:44 AM

**akbog**Aug 3, 2026, 08:18 PM

[v2.0.0-preview.203](https://github.com/dbt-labs/dbt/blob/main/CHANGELOG-dbt.md#200-preview203)GoodDevnightlyCanarystableLatestST Mondayst-monday-stableextendedst-wednesday-stableST Thursdayst-thursday-stablest-monday-extendedst-wednesday-extendedst-thursday-extendedfallbackst-monday-fallbackst-wednesday-fallbackst-thursday-fallback

**johnchappelledbt**Sep 24, 2026, 09:05 PM

[v2.0.0-preview.202](https://github.com/dbt-labs/dbt/blob/main/CHANGELOG-dbt.md#200-preview202)GoodDevnightlyCanarystableLatestST Mondayst-monday-stableST Wednesdayst-wednesday-stableST Thursdayst-thursday-stable

**TimKlense**Jul 30, 2026, 09:26 PM

[v2.0.0-preview.200](https://github.com/dbt-labs/dbt/blob/main/CHANGELOG-dbt.md#200-preview200)GoodDevnightlyCanaryLateststableST Mondayst-monday-stableST Wednesdayst-wednesday-stableST Thursdayst-thursday-stable

**TimKlense**Jul 23, 2026, 09:25 PM

[v2.0.0-preview.199](https://github.com/dbt-labs/dbt/blob/main/CHANGELOG-dbt.md#200-preview199)GoodDevCanarynightlystableLatestST Mondayst-monday-stableST Wednesdayst-wednesday-stableST Thursdayst-thursday-stable

**jeremyhutt11**Jul 16, 2026, 10:12 PM

[v2.0.0-preview.196](https://github.com/dbt-labs/dbt/blob/main/CHANGELOG-dbt.md#200-preview196)GoodDevCanaryLateststableST Mondayst-monday-stableST Wednesdayst-wednesday-stableST Thursdayst-thursday-stable

**TimKlense**Jul 9, 2026, 09:31 PM

[v2.0.0-preview.194](https://github.com/dbt-labs/dbt/blob/main/CHANGELOG-dbt.md#200-preview194)GoodDevCanarystableextendedst-monday-extendedst-wednesday-extendedst-thursday-extendedfallbackst-monday-fallbackst-wednesday-fallbackst-thursday-fallback

**TimKlense**Sep 3, 2026, 09:03 PM

[v2.0.0-preview.193](https://github.com/dbt-labs/dbt/blob/main/CHANGELOG-dbt.md#200-preview193)GoodDevCanaryLatestnightlystableST Mondayst-monday-stableST Wednesdayst-wednesday-stableST Thursdayst-thursday-stable

**TimKlense**Jul 2, 2026, 09:26 PM

**akbog**Jun 18, 2026, 06:22 PM

**akbog**Jun 12, 2026, 09:14 PM

[v2.0.0-preview.190](https://github.com/dbt-labs/dbt/blob/main/CHANGELOG-dbt.md#200-preview190)GoodDevCanarynightlystableLatestST Mondayst-monday-stableST Wednesdayst-wednesday-stableST Thursdayst-thursday-stable

**TimKlense**Jun 25, 2026, 09:33 PM

**akbog**Jun 11, 2026, 03:15 AM

**fa-assistant**Jun 8, 2026, 07:05 PM

[v2.0.0-preview.186](https://github.com/dbt-labs/dbt/blob/main/CHANGELOG-dbt.md#200-preview186)GoodDevnightlyCanarystableLatestST Mondayst-monday-stableextendedST Thursdayst-thursday-stablest-monday-extendedst-wednesday-extendedst-thursday-extendedfallbackst-monday-fallbackst-wednesday-fallbackst-thursday-fallback

**laconc**Aug 6, 2026, 10:00 PM

**fa-assistant**Jun 4, 2026, 09:34 PM

**fa-assistant**Jun 3, 2026, 10:03 PM

**fa-assistant**Jun 4, 2026, 09:32 PM

**akbog**Jun 1, 2026, 06:55 AM

**akbog**May 30, 2026, 06:35 AM

**fa-assistant**May 29, 2026, 01:12 PM

[v2.0.0-preview.177](https://github.com/dbt-labs/dbt/blob/main/CHANGELOG-dbt.md#200-preview177)GoodDevCanarystableLatestnightlyst-thursday-stableST Mondayst-monday-stableST WednesdayST Thursday

**fa-assistant**May 29, 2026, 01:10 PM

[v2.0.0-preview.176](https://github.com/dbt-labs/dbt/blob/main/CHANGELOG-dbt.md#200-preview176)GoodDevCanarynightlystableLatestst-wednesday-stablest-thursday-stableST MondayST WednesdayST Thursday

**fa-assistant**May 21, 2026, 09:31 PM

[v2.0.0-preview.175](https://github.com/dbt-labs/dbt/blob/main/CHANGELOG-dbt.md#200-preview175)GoodDevCanaryLateststablest-thursday-stablest-monday-stablest-wednesday-stableST MondayextendedfallbacknightlyST WednesdayST Thursdayst-monday-extendedst-monday-fallbackst-wednesday-extendedst-wednesday-fallbackst-thursday-extendedst-thursday-fallback

**TimKlense**Jul 9, 2026, 09:31 PM

**ayshukla**Apr 29, 2026, 03:25 PM

**TimKlense**Apr 30, 2026, 11:02 PM

**mikaylacrawford**Apr 15, 2026, 04:28 PM

**fa-assistant**Apr 16, 2026, 09:21 PM

[v2.0.0-preview.170](https://github.com/dbt-labs/dbt/blob/main/CHANGELOG-dbt.md#200-preview170)GoodDevCanaryLatestextendedfallbackst-thursday-extendedst-thursday-fallbackst-monday-extendedst-monday-fallbackst-wednesday-extendedst-wednesday-fallback

**agelber-dbt**May 1, 2026, 02:22 PM

**github-merge-queue**Apr 8, 2026, 12:06 PM

**peter-bertuglia**Apr 8, 2026, 08:04 PM

**github-merge-queue**Apr 7, 2026, 12:17 PM

**peter-bertuglia**Apr 7, 2026, 04:34 PM

**fa-assistant**Apr 9, 2026, 09:21 PM

**ayshukla**Mar 26, 2026, 03:46 PM

**james-durand-dbt**Mar 24, 2026, 04:22 PM

**github-merge-queue**Mar 20, 2026, 12:15 PM

**kylepeirce**Mar 20, 2026, 03:50 PM

**fa-assistant**Mar 26, 2026, 09:14 PM

**kylepeirce**Mar 12, 2026, 10:37 PM

**kylepeirce**Mar 12, 2026, 06:52 PM

**mikaylacrawford**Mar 10, 2026, 03:29 PM

**fa-assistant**Mar 12, 2026, 10:10 PM

**peter-bertuglia**Mar 4, 2026, 08:41 PM

**akbog**Mar 3, 2026, 03:43 PM

**github-merge-queue**Feb 20, 2026, 12:17 PM

**mikaylacrawford**Feb 20, 2026, 07:38 PM

**github-merge-queue[bot]**Feb 19, 2026, 06:05 PM

**fa-assistant**Mar 5, 2026, 10:13 PM

**github-merge-queue**Feb 13, 2026, 12:15 PM

**fa-assistant**Feb 26, 2026, 10:15 PM

**peter-bertuglia**Feb 5, 2026, 04:42 PM

**fa-assistant**Feb 12, 2026, 10:13 PM

**github-merge-queue**Jan 27, 2026, 01:09 PM

**ayshukla**Jan 27, 2026, 08:06 PM

**fa-assistant**Jan 29, 2026, 10:12 PM

**github-merge-queue**Jan 21, 2026, 01:42 PM

**github-merge-queue**Jan 19, 2026, 01:22 PM

**github-merge-queue**Jan 16, 2026, 01:14 PM

[2.0.0-preview.97](https://github.com/dbt-labs/dbt/blob/main/CHANGELOG-dbt.md#200-preview97)Known Bad

**fa-assistant**Jan 22, 2026, 10:10 PM

**mikaylacrawford**Jan 13, 2026, 07:26 PM

**github-merge-queue**Jan 9, 2026, 01:24 PM

**fa-assistant**Jan 15, 2026, 10:10 PM

**github-merge-queue**Dec 22, 2025, 01:09 PM

**github-merge-queue**Dec 19, 2025, 01:04 PM

**laconc**Dec 24, 2025, 12:06 AM

**ayshukla**Dec 18, 2025, 04:20 PM

**github-merge-queue[bot]**Dec 16, 2025, 01:54 PM

**fa-assistant**Dec 18, 2025, 10:10 PM

**james-durand-dbt**Dec 12, 2025, 06:04 PM

**mikaylacrawford**Dec 10, 2025, 04:19 PM

**venkaa28**Dec 4, 2025, 01:36 AM

**fa-assistant**Dec 11, 2025, 10:11 PM

**dbtlabs007**Nov 18, 2025, 12:44 AM

**laconc**Nov 20, 2025, 10:47 PM

**ayshukla**Nov 12, 2025, 10:00 PM

**ddk-dbt**Nov 13, 2025, 11:05 PM

**mikaylacrawford**Nov 5, 2025, 08:15 PM

**mikaylacrawford**Nov 5, 2025, 02:50 PM

**fa-assistant**Nov 6, 2025, 10:09 PM

**mikaylacrawford**Oct 31, 2025, 03:24 PM

**mikaylacrawford**Oct 30, 2025, 04:47 PM

**peter-bertuglia**Oct 28, 2025, 06:46 PM

**fa-assistant**Oct 27, 2025, 06:13 PM

**ayshukla**Oct 22, 2025, 09:27 PM

**johnchappelledbt**Oct 22, 2025, 10:16 PM

**dbtlabs007**Oct 9, 2025, 07:39 PM

**ayshukla**Oct 9, 2025, 03:56 PM

**github-merge-queue**Oct 8, 2025, 02:26 PM

**ddk-dbt**Oct 8, 2025, 09:45 PM

**github-merge-queue**Oct 7, 2025, 02:33 PM

**github-merge-queue[bot]**Oct 6, 2025, 02:40 PM

**github-merge-queue**Oct 3, 2025, 02:21 PM

**fa-assistant**Oct 6, 2025, 06:13 PM

**ayshukla**Oct 3, 2025, 03:58 PM

**ayshukla**Oct 2, 2025, 06:23 PM

**mikaylacrawford**Oct 1, 2025, 03:21 PM

**github-merge-queue[bot]**Sep 30, 2025, 02:44 PM

**mikaylacrawford**Sep 30, 2025, 04:01 PM

**ddk-dbt**Oct 3, 2025, 03:26 PM

[v2.0.0-preview.27](https://github.com/dbt-labs/dbt/blob/main/CHANGELOG-dbt.md#200-preview27)Known Bad

[v2.0.0-preview.23](https://github.com/dbt-labs/dbt/blob/main/CHANGELOG-dbt.md#200-preview23)Known Bad

**akbog**May 12, 2026, 08:21 PM

**itsnamangoyal**Sep 14, 2026, 12:48 PM

## Was this page helpful?

This site is protected by reCAPTCHA and the Google [Privacy Policy](https://policies.google.com/privacy) and [Terms of Service](https://policies.google.com/terms) apply.

# Citations

1. Source page: https://docs.getdbt.com/docs/dbt/dbt-releases
