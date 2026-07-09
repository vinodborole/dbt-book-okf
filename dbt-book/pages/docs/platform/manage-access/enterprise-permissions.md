---
type: Web Page
title: Enterprise permissions | dbt Developer Hub
description: Permission sets for Enterprise plans.
resource: https://docs.getdbt.com/docs/platform/manage-access/enterprise-permissions
timestamp: '2026-07-09T12:17:13.936187+00:00'
---

# Enterprise permissions [Enterprise](https://www.getdbt.com/pricing)[Enterprise +](https://www.getdbt.com/pricing)

This feature is available to the dbt Enterprise and Enterprise+ plans. If you're interested in learning more, contact us at [sales@getdbt.com](mailto:sales@getdbt.com).

The dbt Enterprise and Enterprise+ plans support a number of pre-built permission sets to help manage access controls within a dbt account. See the docs on [access control](/docs/platform/manage-access/about-user-access) for more information on Role-Based access control (RBAC).

## Permission sets

The following permission sets are available for assignment in all dbt Enterprise-tier accounts. They can be granted to dbt groups and then to users. A dbt group can be associated with more than one permission set. Permission assignments with more access take precedence.

Access to dbt features and functionality is split into `account-level` and `project-level` permission sets. Account-level permissions are primarily for account administration (inviting users, configuring SSO, and creating groups). Project-level permissions are for the configuration and maintenance of the projects themselves (configuring environments, accessing IDE, and running jobs). Account permission sets may have access to project features, and project permission sets may have access to account features. Check out the [permissions tables](/docs/platform/manage-access/enterprise-permissions#account-permissions) to compare sets and their access.

**User license types always override their assigned group permission sets.** For example, a user with a Read-Only license cannot perform administrative actions, even if they belong to an Account Admin group.

This ensures that license restrictions are always enforced, regardless of group membership.

Permissions:

- **Account-level permissions**— Permissions related to the management of the dbt account. For example, billing and account settings.
- **Project-level permissions**— Permissions related to the projects in dbt. For example, repos and access to the Studio IDE or dbt CLI.

Some permissions sets have read-only access to environment settings that can be overriden with more privileged access if the user is assigned to a group with [Environment write access](/docs/platform/manage-access/about-user-access#environment-write-access) configured.

### Account permissions

Account permission sets enable you to manage the dbt account and manage the account settings (for example, generating service tokens, inviting users, and configuring SSO). They also provide project-level permissions. The **Account Admin** permission set is the highest level of access you can assign.

Key:

- **(W)rite**— Create new or modify existing. Includes- `send`,- `create`,- `delete`,- `allocate`,- `modify`, and- `develop`.
- **(R)ead**— Can view but cannot create or change any fields.

#### Account access for account permissions

| Loading table... | 

| Loading table... | 

*Permission sets with write (**W**) access to Account settings can modify account-level settings. The **Notification Manager** permission set has dedicated write access to **Job notifications** (Slack, Microsoft Teams, and email) without requiring full Account settings access.

****Cost Insights Admin** can edit [platform metadata credentials](/docs/explore/set-up-cost-insights#configure-platform-metadata-credentials) and [Cost Insights](/docs/explore/set-up-cost-insights) settings in **Connection settings**, even though **Connections** is read-only (**R**) for this permission set.

Users can access the **Credentials** page under **Your profile** when they have `develop_access` or `user_credential_write` on at least one project.

An admin can grant `user_credential_write` to any group, regardless of which permission set the group is assigned. Users with only `user_credential_write` can configure warehouse and Git credentials on that page; environment variable and dbt version overrides still require `develop_access`.

#### Project access for account permissions

| Loading table... | 

| Loading table... |

# Citations

1. Source page: https://docs.getdbt.com/docs/platform/manage-access/enterprise-permissions
