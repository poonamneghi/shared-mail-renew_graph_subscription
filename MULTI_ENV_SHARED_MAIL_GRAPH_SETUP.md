# Multi-Environment Shared Mailbox Graph Setup

This document explains the current implementation for Dev, UAT/QAT, and Prod when all environments use the same shared mailbox.

## Correct Architecture

The current email ingestion flow uses Azure Function App and Microsoft Graph, not Event Hub.

```text
Shared Mailbox
→ Microsoft Graph Subscription
→ Azure Function App: GraphWebhook
→ Microsoft Graph API reads email + attachments
→ Environment-specific Logic App
→ Blob / DB / Invoice Extraction
```

Subscription lifecycle is handled separately:

```text
Azure Function App: renew_graph_subscription
→ Creates or renews Microsoft Graph subscription
```

## Functions In The Function App

```text
GraphWebhook
renew_graph_subscription
```

`GraphWebhook` receives Microsoft Graph notifications, reads the email and attachments from the shared mailbox, performs duplicate protection, and calls the environment-specific Logic App.

`renew_graph_subscription` creates or renews the Microsoft Graph subscription so Graph continues calling the correct `GraphWebhook` URL. It is required because Microsoft Graph subscriptions expire.

## Multi-Environment Requirement

We have:

```text
Dev Function App → Dev Logic App
UAT/QAT Function App → UAT/QAT Logic App
Prod Function App → Prod Logic App
```

All environments may use the same:

```text
Shared mailbox
App Registration
Graph Mail.Read permission
```

But each environment must have its own:

```text
GRAPH_WEBHOOK_URL
LOGIC_APP_CALLBACK_URL
APP_GRAPH_CLIENT_STATE
DEDUP_TABLE_NAME
```

## Why The Previous Issue Happened

Dev and UAT/QAT were using the same shared mailbox and same App Registration.

The old subscription renewal logic looked at only the mailbox resource:

```text
users/{shared-mailbox}/mailFolders('inbox')/messages
```

So if Dev and UAT both had subscriptions for the same mailbox, the code could treat one subscription as a duplicate and keep only one.

That caused this behavior:

```text
New email arrives
→ Graph calls Dev Function
→ Dev Logic App triggers
→ UAT/QAT Logic App does not trigger
```

Stopping Dev does not automatically make Graph call UAT/QAT. Graph only calls the `notificationUrl` saved in the active subscription.

## Current Fix

The renewal logic now identifies subscriptions using both:

```text
mailbox resource
notificationUrl
```

Correct behavior:

```text
Same mailbox + same webhook URL = same environment subscription
Same mailbox + different webhook URL = different environment, do not delete
```

So Dev, UAT/QAT, and Prod can all have active subscriptions for the same shared mailbox.

## Environment Variables

Set these in each Function App.

### Shared Across Environments

These can be the same if all environments use the same App Registration and shared mailbox:

```text
SHARED_MAILBOX=shared-mailbox@company.com
APP_GRAPH_TENANT_ID=<tenant-id>
APP_GRAPH_CLIENT_ID=<app-registration-client-id>
APP_GRAPH_CLIENT_SECRET=<app-registration-client-secret>
```

### Dev

```text
GRAPH_WEBHOOK_URL=<Dev GraphWebhook Function URL>
LOGIC_APP_CALLBACK_URL=<Dev Logic App HTTP trigger URL>
APP_GRAPH_CLIENT_STATE=<Dev unique random value>
DEDUP_TABLE_NAME=EmailProcessingReservationsDev
```

### UAT/QAT

```text
GRAPH_WEBHOOK_URL=<UAT/QAT GraphWebhook Function URL>
LOGIC_APP_CALLBACK_URL=<UAT/QAT Logic App HTTP trigger URL>
APP_GRAPH_CLIENT_STATE=<UAT/QAT unique random value>
DEDUP_TABLE_NAME=EmailProcessingReservationsUat
```

### Prod

```text
GRAPH_WEBHOOK_URL=<Prod GraphWebhook Function URL>
LOGIC_APP_CALLBACK_URL=<Prod Logic App HTTP trigger URL>
APP_GRAPH_CLIENT_STATE=<Prod unique random value>
DEDUP_TABLE_NAME=EmailProcessingReservationsProd
```

## Where To Get URLs

### GRAPH_WEBHOOK_URL

Get from the corresponding Function App:

```text
Function App
→ Functions
→ GraphWebhook
→ Get Function URL
```

Example:

```text
https://prod-function.azurewebsites.net/api/GraphWebhook?code=...
```

### LOGIC_APP_CALLBACK_URL

Get from the corresponding Logic App:

```text
Logic App
→ Designer
→ When an HTTP request is received
→ HTTP POST URL
```

Example:

```text
https://prod-xx.logic.azure.com/workflows/.../triggers/manual/paths/invoke?...&sig=...
```

## Duplicate Protection

Microsoft Graph notifications are at-least-once delivery, so duplicate notifications can happen.

This Function App uses Azure Table Storage for duplicate protection:

```text
AzureWebJobsStorage
→ Table: DEDUP_TABLE_NAME
→ Key: mailbox + message_id
```

Each environment should use a different table:

```text
Dev: EmailProcessingReservationsDev
UAT/QAT: EmailProcessingReservationsUat
Prod: EmailProcessingReservationsProd
```

This prevents Dev, UAT, and Prod from blocking each other.

## Deployment

Deploy the same code to each Function App:

```bash
func azure functionapp publish <FUNCTION_APP_NAME> --python
```

Example:

```bash
func azure functionapp publish spx-graph-api-shared-mail-dev --python
func azure functionapp publish spx-graph-api-shared-mail-uat --python
func azure functionapp publish spx-graph-api-shared-mail-prod --python
```

## Post-Deployment Steps

For each environment:

1. Confirm all environment variables are set.
2. Restart the Function App.
3. Run `renew_graph_subscription` once manually.
4. Confirm logs show:

```text
Graph subscription created
```

or:

```text
Graph subscription renewed
```

5. Send a new email to the shared mailbox.
6. Check each environment’s Function App logs.
7. Check each environment’s Logic App run history.

## Graph Subscription Curl Commands

Use these commands when you need to check, delete, or recreate the Microsoft Graph subscription manually.

### 1. Get Microsoft Graph Access Token

Replace the values with the same App Registration details used by the Function App:

```bash
TOKEN=$(curl -s -X POST "https://login.microsoftonline.com/<TENANT_ID>/oauth2/v2.0/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "client_id=<APP_GRAPH_CLIENT_ID>" \
  -d "client_secret=<APP_GRAPH_CLIENT_SECRET>" \
  -d "scope=https://graph.microsoft.com/.default" \
  -d "grant_type=client_credentials" | jq -r '.access_token')
```

### 2. Check Existing Subscriptions

```bash
curl -s "https://graph.microsoft.com/v1.0/subscriptions" \
  -H "Authorization: Bearer $TOKEN" | jq
```

Check these fields:

```text
id
resource
notificationUrl
clientState
expirationDateTime
```

Important:

```text
notificationUrl must match the current environment's GRAPH_WEBHOOK_URL.
clientState must match the current environment's APP_GRAPH_CLIENT_STATE.
```

### 3. Delete Wrong Subscription

Use the `id` returned from the check command:

```bash
curl -X DELETE "https://graph.microsoft.com/v1.0/subscriptions/<SUBSCRIPTION_ID>" \
  -H "Authorization: Bearer $TOKEN"
```

Then confirm it is deleted:

```bash
curl -s "https://graph.microsoft.com/v1.0/subscriptions" \
  -H "Authorization: Bearer $TOKEN" | jq
```

If the response shows:

```json
{
  "value": []
}
```

then no active subscription exists for that App Registration.

### 4. Create Subscription Manually

Use this only if you want to create the subscription directly from curl instead of running `renew_graph_subscription`.

```bash
curl -X POST "https://graph.microsoft.com/v1.0/subscriptions" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "changeType": "created",
    "notificationUrl": "<GRAPH_WEBHOOK_URL>",
    "resource": "users/<SHARED_MAILBOX>/mailFolders('\''inbox'\'')/messages",
    "expirationDateTime": "<EXPIRATION_UTC>",
    "clientState": "<APP_GRAPH_CLIENT_STATE>"
  }'
```

Example `expirationDateTime`:

```text
2026-07-26T13:50:00Z
```

### 5. Recommended Create Method

The safer recommended method is to let the Function App create the subscription:

```text
Function App
→ Functions
→ renew_graph_subscription
→ Code + Test
→ Test/Run
```

This uses the environment-specific values from Function App Configuration:

```text
GRAPH_WEBHOOK_URL
APP_GRAPH_CLIENT_STATE
SHARED_MAILBOX
```

### 6. Verify After Create

Run:

```bash
curl -s "https://graph.microsoft.com/v1.0/subscriptions" \
  -H "Authorization: Bearer $TOKEN" | jq
```

Expected:

```text
resource points to the shared mailbox Inbox
notificationUrl points to the correct environment Function App
clientState is valid for that environment
```

If Function logs show:

```text
Invalid clientState received
```

delete the subscription and recreate it after confirming `APP_GRAPH_CLIENT_STATE` is set correctly in Function App Configuration.

## Testing GraphWebhook

Use the Azure Portal:

```text
Function App
→ Functions
→ GraphWebhook
→ Code + Test
→ Test/Run
```

Use method:

```text
POST
```

Body:

```json
{
  "value": [
    {
      "subscriptionId": "manual-test",
      "clientState": "APP_GRAPH_CLIENT_STATE_VALUE",
      "changeType": "created",
      "resource": "Users/shared-mailbox@company.com/Messages/REAL_MESSAGE_ID"
    }
  ]
}
```

Expected response:

```text
Accepted
```

## Troubleshooting

### Function App Is Not Triggered

Check whether Graph is calling the environment:

```kusto
requests
| where timestamp > ago(2h)
| where name contains "graph_webhook"
| order by timestamp desc
```

If there are no rows, the Graph subscription is not pointing to that environment.

Run:

```text
renew_graph_subscription
```

### Function Is Triggered But Logic App Is Not

Check traces:

```kusto
traces
| where timestamp > ago(2h)
| where message contains "Message already reserved"
   or message contains "Message reserved"
   or message contains "Logic App triggered"
   or message contains "Logic App POST failed"
| order by timestamp desc
```

If you see:

```text
Message already reserved or processed
```

then duplicate protection skipped the message.

If you see:

```text
Logic App POST failed
```

check `LOGIC_APP_CALLBACK_URL`.

### One Environment Triggers But Another Does Not

Check:

```text
GRAPH_WEBHOOK_URL is environment-specific
LOGIC_APP_CALLBACK_URL is environment-specific
APP_GRAPH_CLIENT_STATE is environment-specific
DEDUP_TABLE_NAME is environment-specific
```

Then run `renew_graph_subscription` in the environment that is not triggering.

## Client-Friendly Summary

We use Microsoft Graph subscriptions to receive new-email events from the shared mailbox.

Each environment has its own Azure Function webhook URL and Logic App callback URL.

The renewal function now manages only its own environment subscription and does not delete subscriptions belonging to Dev, UAT/QAT, or Prod.

This allows Dev, UAT/QAT, and Prod to process the same shared mailbox independently.
