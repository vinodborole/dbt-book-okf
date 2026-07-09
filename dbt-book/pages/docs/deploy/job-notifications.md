---
type: Web Page
title: Job notifications | dbt Developer Hub
description: Set up notifications in dbt to receive email or Slack alerts about job
  run status.
resource: https://docs.getdbt.com/docs/deploy/job-notifications
timestamp: '2026-07-09T12:17:13.936187+00:00'
---

# Job notifications

Set up notifications in dbt platform to receive alerts about the outcome of a job run. You can choose to be notified by one or more of the following job run outcomes:

- **Succeeds**option — A job run completed successfully with no warnings or errors.
- **Warns**option — A job run encountered warnings from- [data tests](/docs/build/data-tests)or- [source freshness](/docs/deploy/source-freshness)checks.- This notification is triggered by warning-level log lines from those steps, not the job's overall run status. A job that shows "success" in the user interface can still trigger a warn notification if test or freshness steps logged warnings.
 
- **Fails**option — A job run failed to complete.
- **Is canceled**option — A job run is canceled.

### Notification options

dbt platform currently supports the following notification channels:

If you can’t use the native Microsoft Teams integration, you can still send job notifications to a Teams channel by using the channel’s email address as an external email, as explained in the next section.

## Email notifications

You can receive email alerts about jobs by configuring the dbt email notification settings.

### Prerequisites

- You must be a *developer user*,*account admin*, or have the**Notification Manager**[permission set](/docs/platform/manage-access/enterprise-permissions)to configure email notifications in dbt. For more details, refer to[Users and licenses](/docs/platform/manage-access/seats-and-users).- As a developer user, you can set up email notifications for yourself.
 

Once an account admin links the Slack app, licensed users can configure job notifications if they have one of the following:

- The **Account Admin**,**Owner**, or**Member**default[group](/docs/platform/manage-access/about-user-access#groups)
- The **Notification Manager**

### Configure email notifications

- 
Select your profile icon and then click **Notification settings**.
- 
By default, dbt sends notifications to the email address that's in your **User profile**page.If you're an account admin, you can choose a different email address to receive notifications: - Under Job notifications, click the **Notification email**dropdown.
- Select another address from the list.
The list includes **Internal Users**with access to the account and**External Emails**that have been added.
- To add an external email address, click the **Notification email**dropdown
- Click **Add external email**.
- Enter the email address, and click Add user.
After adding an external email, it becomes available for selection in the **Notification email**dropdown list. External emails can be addresses that are outside of your dbt account and also for third-party integrations like[channels in Microsoft Teams](https://support.microsoft.com/en-us/office/tip-send-email-to-a-channel-2c17dbae-acdf-4209-a761-b463bdaaa4ca)and[PagerDuty email integration](https://support.pagerduty.com/docs/email-integration-guide).noteExternal emails and their notification settings persist until edited or removed even if you remove the admin who added them from the account. 
 
- Under Job notifications, click the 
- 
Select the **Environment**for the jobs you want to receive notifications about from the dropdown.
- 
Click **Edit**to configure the email notification settings. Choose one or more of the run statuses for each job you want to receive notifications about.
- 
When you're done with the settings, click **Save**.As an account admin, you can add more email recipients by choosing another **Notification email**from the dropdown,**Edit**the job notification settings, and**Save**the changes.To set up alerts on jobs from a different environment, select another **Environment**from the dropdown,**Edit**those job notification settings, and**Save**the changes.

### Unsubscribe from email notifications

- Select your profile icon and click on **Notification settings**.
- On the **Email notifications**page, click**Unsubscribe from all email notifications**.

### Send job notifications to a Microsoft Teams channel (email)

You can send dbt job [notification emails](#configure-email-notifications) directly to a Microsoft Teams channel by using the channel’s email address.

- In Microsoft Teams, get the email address for the channel you want to send notifications to. See [Send an email to a channel](https://support.microsoft.com/en-us/office/tip-send-email-to-a-channel-2c17dbae-acdf-4209-a761-b463bdaaa4ca).
- In dbt platform, click on your profile in the left sidebar and then click **Notification settings**.
- Under **Job notifications**, click the**Notification email**dropdown.
- To add an external email address, click **Add external email**at the bottom of the dropdown.
- Enter the Teams channel email address, and click **Add user**.
- Make sure you select the Teams channel email from the **Notification email**dropdown (it might be selected already).
- Then choose the environment for the jobs you want to receive notifications from.
- Click **Edit**, select the job statuses you want. Then click**Save**to save.

## Slack notifications (user)

You can receive Slack alerts about jobs by setting up the Slack integration and then configuring the dbt Slack notification settings. dbt integrates with Slack via OAuth to ensure secure authentication.

This is the current Slack integration available for all users and set at the user level, not to be confused with the [Slack notifications at the account level](#slack-notifications-account) feature.

Virtual Private Cloud (VPC) admins must [contact support](mailto:support@getdbt.com) to complete the Slack integration.

If there has been a change in user roles or Slack permissions where you no longer have access to edit a configured Slack channel, please [contact support](mailto:support@getdbt.com) for assistance.

### Prerequisites

- You have a Slack workspace that you want to receive job notifications from.
- You must be a Slack Workspace Owner.
- You must be an account admin to configure Slack notifications in dbt. For more details, refer to [Users and licenses](/docs/platform/manage-access/seats-and-users).
- The integration only supports *public*channels in the Slack workspace.

Once an account admin links the Slack app, licensed users can configure job notifications if they have one of the following:

- The **Account Admin**,**Owner**, or**Member**default[group](/docs/platform/manage-access/about-user-access#groups)
- The **Notification Manager**

### Set up the Slack integration

- Select **Account settings**and then select**Integrations**from the left sidebar.
- Locate the **OAuth**section with the Slack application and click**Link**.

#### Logged in to Slack

If you're already logged in to Slack, the handshake only requires allowing the app access. If you're a member of multiple workspaces, you can select the appropriate workspace from the dropdown menu in the upper right corner.

#### Logged out

If you're logged out or the Slack app/website is closed, you must authenticate before completing the integration.

- Complete the field defining the Slack workspace you want to integrate with dbt.
- Sign in with an existing identity or use the email address and password.
- Once you have authenticated successfully, accept the permissions.

### Configure Slack notifications

- 
Select your profile icon and then click on **Notification settings**.
- 
Select **Slack notifications**in the left sidebar.
- 
Select the **Notification channel**you want to receive the job run notifications from the dropdown.
- 
Select the **Environment**for the jobs you want to receive notifications about from the dropdown.
- 
Click **Edit**to configure the Slack notification settings. Choose one or more of the run statuses for each job you want to receive notifications about.
- 
When you're done with the settings, click **Save**.To send alerts to another Slack channel, select another **Notification channel**from the dropdown,**Edit**those job notification settings, and**Save**the changes.To set up alerts on jobs from a different environment, select another **Environment**from the dropdown,**Edit**those job notification settings, and**Save**the changes.

### Disable the Slack integration

- Select **Account settings**and on the**Integrations**page, scroll to the**OAuth**section.
- Click the **X**icon (on the far right of the Slack integration) and click**Unlink**. Channels that you configured will no longer receive Slack notifications.*This is not an account-wide action.*Channels configured by other account admins will continue to receive Slack notifications if they still have active Slack integrations. To migrate ownership of a Slack channel notification configuration, have another account admin edit their configuration.

## Slack notifications (account)

Integrate Slack with dbt platform at the account level to receive job notifications in Slack. dbt integrates with Slack via OAuth to ensure secure authentication.

A single dbt platform account can integrate with one Slack workspace.

### Prerequisites

- You have a Slack workspace that you want to receive job notifications from.
- A dbt platform account admin must link the Slack app at the account level.
- Install the official dbt platform Slack app using the [steps outlined in the next section](#set-up-the-slack-integration-1).
- To install the Slack app to a workspace, your Slack org must permit app installations. In some orgs this requires a Slack admin approval.
- The integration only supports *public*channels in the Slack workspace.

Once an account admin links the Slack app, licensed users can configure job notifications if they have one of the following:

- The **Account Admin**,**Owner**, or**Member**default[group](/docs/platform/manage-access/about-user-access#groups)
- The **Notification Manager**

IT licenses can receive job notifications but can't [configure them](/docs/platform/manage-access/seats-and-users?version=1.12). Only **Account Admins** can connect or disconnect the Slack workspace.

### Set up the Slack integration

The account-level Slack integration uses the official dbt platform Slack app, which is separate from the [user-linked Slack integration](#slack-notifications).

To use Slack notifications, you must unlink the old Slack app and then connect the new official app:

- Go to **Account settings**>**Integrations**>**OAuth**.
- Click the **X**icon next to Slack and select**Unlink**.
- In the same OAuth section, click **Link**to connect the official Slack app.

Until you do this, the account-level Slack option will not appear.

### Logged in to Slack

If you're already logged in to Slack, the integration only requires allowing the app access. If you're a member of multiple workspaces, you can select the appropriate workspace from the dropdown menu in the upper right corner.

### Logged out

If you're logged out or the Slack app/website is closed, you must authenticate before completing the integration.

- 
Complete the field defining the Slack workspace you want to integrate with dbt. 
- 
Sign in with an existing identity or use the email address and password. 
- 
Once you have authenticated successfully, accept the permissions. 

### Configure Slack notifications

Configure the Slack channel you want to receive job notifications from.

- Select your profile icon and then click on **Notification settings**.
- Select **Slack notifications**in the left sidebar.
- From the first dropdown, select the **Notification channel**you want to receive the job run notifications.
- From the second dropdown, select the **Environment**for the jobs you want to receive notifications about.
- Click **Edit**to configure the Slack notification settings. Choose one or more of the run statuses for each job you want to receive notifications about.
- When you're done with the settings, click **Save**.- To send alerts to another Slack channel, select another **Notification channel**from the dropdown,**Edit**those job notification settings, and**Save**the changes.
- To set up alerts on jobs from a different environment, select another **Environment**from the dropdown,**Edit**those job notification settings, and**Save**the changes.
 
- To send alerts to another Slack channel, select another 

That's it! Your Slack channel is now set up to receive dbt job notifications at the account level. This integration is now available throughout the account for all licensed users.

### Migrating legacy Slack notification settings

If you previously configured Slack notifications with the legacy integration, you may see a migration banner on the **Slack notifications** page.

The banner appears when all of the following are true:

- You have notification settings from a previous Slack integration.
- Your account is connected to the dbt platform app.
- You have not yet configured Slack notifications with the dbt platform app.

Before migrating, you must unlink the legacy Slack integration and link the dbt platform app. Unlinking the legacy integration is a manual step, and only one Slack app can be linked at a time.

The dbt platform Slack app sends job notifications to *public* channels in your workspace. Private channels are different: notifications are not delivered there until you invite the dbt platform app to each private channel you use.

- 
Click **Migrate settings**to copy your existing settings to the dbt platform app, including:- Your selected **Notification channel**and**Environment**
- Your selected jobs
- Your notification toggles (for example, **Succeeds**,**Warns**,**Fails**, and**Is canceled**)
 
- Your selected 
- 
Click **Dismiss**to hide the banner for your current session — it reappears on reload until migration completes.
- 
After migration, if needed, dbt shows an informational message listing private Slack channels that still need setup. - If any of your channels are private, invite the dbt platform app to each one after migrating so notifications can be delivered.
 

When migration succeeds, dbt hides the banner and refreshes your Slack notification settings. If migration fails, the banner remains so you can try again.

### Disable the Slack integration

In this step, you'll disable the Slack integration and remove the account-level Slack credentials. You can always re-enable the integration by following the [Set up the Slack integration](#set-up-the-slack-integration-1) steps.

- Select **Account settings**and on the**Integrations**page, scroll to the**OAuth**section.
- Click the **X**icon (on the far right of the Slack integration) and click**Unlink**.- This removes the account-level Slack credentials. All Slack notifications that rely on the account-level integration will stop sending.
- If any legacy, user-linked Slack integrations still exist, those notifications may continue until the legacy link is removed. We recommend migrating to the new account-level app and removing legacy links.
 

## Microsoft Teams notifications

You can receive Microsoft Teams alerts for your dbt jobs by connecting your Teams account to the dbt platform, and configuring your notification preferences.

dbt integrates with Teams through Microsoft Entra to authenticate securely when you link Teams and configure notification settings.

### Prerequisites

Before you begin:

- You must have a dbt platform account
- You have a Microsoft Teams account that you want to receive job notifications from.
- Make sure you have permission to view the **Account integrations**and**Job notifications**pages in dbt platform.

Once an account admin links the Microsoft Teams app, licensed users can configure job notifications if they have one of the following:

- The **Account Admin**,**Owner**, or**Member**default[group](/docs/platform/manage-access/about-user-access#groups)
- The **Notification Manager**

### Set up Microsoft Teams

To enable Microsoft Teams job notifications, complete the following sections:

- [Link dbt platform account to Teams](#link-dbt-platform-account-to-teams)— A user-level connection that links an individual dbt platform account (or a dedicated service account) to a Microsoft Teams user profile within your tenant.
- [Configure Teams notifications](#configure-teams-notifications)— Configures which Teams channels receive job notifications.
- [Disable the Teams integration](#disable-the-teams-integration)(optional) — Remove or reset the connection between dbt platform and Microsoft Teams.

### Link dbt platform account to Teams

You can link any Teams user account from your tenant, but we recommend creating a dedicated account just for posting dbt notifications. During the OAuth process, you’ll need to sign in to a Microsoft account to complete the integration.

- If you’re logged into a single Microsoft account, the integration will complete automatically.
- If you’re logged into multiple accounts (or none), you’ll be prompted to select or log in to one.

To link your dbt platform account to Microsoft Teams:

- In dbt platform, go to the **Account settings**page by clicking on your account name and selecting**Account settings**.
- In the left sidebar, select **Integrations**.
- Scroll to the **OAuth**section.
- Next to **Teams**and click on the**Link**button.
- After doing this, you’ll either be prompted to choose your Microsoft account before completing the setup, or return directly to the dbt platform with your Teams profile linked.
- Your dbt platform account is now linked to Microsoft Teams!

dbt will now add the **dbt-cloud-integration app** to your Microsoft Entra tenant. This app manages authentication requests and permissions securely.

- The current Entra app permissions are:
- `profile`
- `openid`
- `offline_access`
- `Team.ReadBasic.All`
- `TeamsActivity.Send`
- `ChannelMessage.Send`
- `ChannelMessage.Read.All`
- `Channel.ReadBasic.All`
 

### Configure Teams notifications

Once you’ve connected dbt platform and Teams, you can configure which Teams channels receive job notifications. The **Teams notifications** menu requires that you have an active integration with Teams on the account.

Currently, dbt only sends notifications to Teams channels (standard, shared, or private) that you belong to.

- In the dbt platform, click your profile icon and select **Notification settings**.
- Select **Teams notifications**in the left sidebar.
- From the first dropdown, select the **Notification team**that you want to send notifications to.
- From the second dropdown, select the **Notification channel**you want to send notifications to.- dbt platform only sends notifications to Teams channels (standard, shared, or private) that *you*belong to.
 
- dbt platform only sends notifications to Teams channels (standard, shared, or private) that 
- In the dropdown, choose the environment for the jobs you want to receive notifications about.
- Click **Edit**on the top right to configure the Teams job notification settings and customize which job statuses trigger job notifications.
- When finished, click **Save**.

Your Teams channel is now set up to receive dbt job notifications!

### Disable the Teams integration

Disabling and unlinking the Teams integration in the dbt platform removes it for the entire account. To disable it:

- In the dbt platform, go to **Account settings**.
- Click on **Integrations**and scroll down to**OAuth**.
- On the far right of the **Teams**integration, click the**X**icon.
- Confirm the unlinking by selecting **Unlink**.

The Teams integration has been disabled. You can always re-enable the integration by following the [Set up Microsoft Teams](#set-up-microsoft-teams) steps.

## Was this page helpful?

This site is protected by reCAPTCHA and the Google [Privacy Policy](https://policies.google.com/privacy) and [Terms of Service](https://policies.google.com/terms) apply.

# Citations

1. Source page: https://docs.getdbt.com/docs/deploy/job-notifications
