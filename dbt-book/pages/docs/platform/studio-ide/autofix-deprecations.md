---
type: Web Page
title: Fix deprecation warnings | dbt Developer Hub
description: Learn how you can use the autofix tool in the Studio IDE to update project
  code.
resource: https://docs.getdbt.com/docs/platform/studio-ide/autofix-deprecations
timestamp: '2026-07-09T12:17:13.936187+00:00'
---

# Fix deprecation warnings

You can address deprecation warnings in the dbt platform by finding and fixing them using the autofix tool in the Studio IDE. You can run the autofix tool on the [Compatible or Latest release track](/docs/dbt-versions/dbt-release-tracks) of dbt Core before you upgrade to Fusion!

To find and fix deprecations:

- 
Navigate to the Studio IDE by clicking **Studio**in the left menu.
- 
Make sure to save and commit your work before proceeding. The autofix tool may overwrite any unsaved changes. 
- 
Click the three-dot menu located at the bottom right corner of the Studio IDE. 
- 
Select **Check & fix deprecations**.The tool performs a `dbt parse —show-all-deprecations —no-partial-parse`to find the deprecations in your project.
- 
If you don't see the deprecations and the **Autofix warnings**button, click the command history in the bottom left:
- 
When the command history opens, click the **Autofix warnings**button:
- 
When the **Proceed with autofix**dialog opens, click**Continue**to begin resolving project deprecations and start a follow-up parse to show remaining deprecations.
- 
Once complete, a success message appears. 
- 
Click **Commit and sync**in the top left of Studio IDE to commit these changes to the project repository.
- 
You are now ready to enable Fusion if you [meet the requirements](/docs/fusion/supported-features#requirements)!

## Related docs

## Was this page helpful?

This site is protected by reCAPTCHA and the Google [Privacy Policy](https://policies.google.com/privacy) and [Terms of Service](https://policies.google.com/terms) apply.

# Citations

1. Source page: https://docs.getdbt.com/docs/platform/studio-ide/autofix-deprecations
