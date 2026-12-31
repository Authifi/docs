---
title: Agent connections for administrators
---

<!-- Generated from idbroker: packages/auth/docs/agent-connections-admin-guide.md. Edit it there, not in Authifi/docs. -->

# Agent connections for administrators

An agent connection lets a user approve an AI agent, such as Cursor running `auth-cli mcp`, once for a fixed time. The agent then renews its own short-lived delegation tokens without asking the user again and without holding the user's token. This guide covers what a tenant administrator sets up, how to review and revoke connections, and what to check when an agent cannot connect.

What users see when they approve an agent is in [Agent connections](./agent-connections.md).

## How a connection works

1. The agent starts a device authorization in your tenant and asks for a connection.
2. The user approves the request on your tenant's device page or in the user portal, and the approval records how long the agent may act.
3. The agent receives a refresh token bound to a key that only the agent holds (DPoP). It exchanges that for delegation tokens that last at most 15 minutes.
4. Before each delegation token expires, the agent renews it through the connection. Every renewal checks the user, the agent, the client, the API, and the delegation policy again, so a change you make takes effect at the next renewal.
5. The connection ends when its lifetime elapses or when it is revoked. A revoked connection stays revoked; the user has to approve a new one.

A connection belongs to one tenant. A user who works in two tenants approves a separate connection in each, under each tenant's own settings.

Logging out of Authifi does not end a connection, and a connection does not keep a login session alive.

## Before you start

Agent connections build on NHE delegation for the tenant MCP endpoint. Set that up first:

- **NHE delegation for the tenant.** Turn on NHE delegation in the tenant settings, set **Accept delegation tokens** on the `LabShare Auth Management APIs` API (its access token format must be JWT), register the agent under **Non-Human Entities**, add a delegation policy for the users or groups who may approve it, and configure an exchange-only bootstrap client with an identity provider assigned.
- **The shortcuts.** These setups do most of that.
  - **Set up MCP access** on the Non-Human Entities page is the recommended path for the tenant MCP agent. A five-step wizard walks through each prerequisite with what setup will create, change, or reuse, including both agent connection settings: **Tenant & connections**, **Application & sign-in**, **Agent & policy**, **Group & role**, and **Review & apply**. The choices sit in their rows, filled in with defaults: the group that may connect agents (a new "MCP Access" group by default), the sign-in provider for approvals when the tenant has several, and whether to add you to the group. Rows for pieces setup will create also hold their settings: the agent connection lifetimes, step-up, per-user limit, and portal approval when connections are off; the application name; the agent name and token lifetime (60 to 900 seconds, 300 by default); the read-only role name, which can also name an existing role to reuse; and the delegation policy's token lifetime, which must not exceed the agent's. Agents always get the full read-only scope set. Rows for pieces that already exist are read-only, list their current names and settings, and link to where you edit that exact application, API, agent, group, or role. **Back to MCP access setup** on those pages returns to setup; a group edit returns once it is saved. Coming back resumes the group you were working on and the values you changed for this tenant in this tab, with the confirmation unchecked again; fields you left alone show their current values. Setup resumes the step you were on, except that a tenant that is already set up opens on the first step unless you came back through one of those links. Closing the tab, applying setup, or choosing **Change setup** starts over from the defaults. The page checks each change and updates the list; a value it can't accept stays in its field, and **Review & apply** names the step and field to fix. When there is nothing to apply, **Review & apply** says whether anything still needs you and shows the `auth-cli nhe connect` command instead of **Apply setup**. **Apply setup** asks for a recent multi-factor sign-in, then marks what it created or changed, shows the names and options each piece ended up with, lists anything still needed, such as adding people to the group or asking a system administrator to turn on MCP, and shows the `auth-cli nhe connect` command to share with the group.
  - `GET …/non-human-entities/mcp-access/readiness`, `POST …/mcp-access/preview`, and `POST …/mcp-access/apply` set up the tenant MCP agent end to end, including both agent connection settings, the sign-in provider link, and a read-only role for the group. They are the calls behind **Set up MCP access**. Preview and apply also take optional `connectionSettings`, `bootstrapClientName`, `agentName`, `agentTokenLifetime`, `roleName`, and `policyTokenLifetime`; each applies only to a piece setup creates or turns on, except that `roleName` can also select an existing role. A `null` `connectionSettings.maxActivePerUser` removes the limit. Readiness returns the proposed values and connection settings under `defaults`. Readiness and preview return the stored names, ids, token lifetimes, and connection settings under `current`.
  - `POST /auth/admin/tenants/{tenantId}/non-human-entities/mcp-access` with `{ "principalGroupName": "<group name>" }` creates the public client `authifi-mcp-bootstrap`, the `authifi-mcp` registration, and a delegation policy for the group. It does not turn on agent connections; do that with the steps below. Its response lists what is still needed.
  - **Set up agent** on the Non-Human Entities page registers an agent you name, with the API you choose, on the bootstrap client `nhe-agent-bootstrap`. It turns on NHE delegation for the tenant, and it sets the API to accept delegation tokens and issue JWT access tokens. It does not create a delegation policy.
- **MCP on the instance.** A system administrator turns on **MCP Server** in Super Admin, or an operator sets `MCP_ENABLED=true` (which locks the setting). While it is off, the MCP endpoints return `404` with `code: MCP_DISABLED`, even for connections people already approved. `MCP_HUMAN_MODE` controls only human tokens on MCP; agents that use delegation tokens work either way.

## Turn on agent connections

Two settings must both be on: one on the tenant and one on the bootstrap client. Both are off by default.

### In the console

- **Tenant.** Open **Settings** under **Tenant** and expand **NHE**. Turn on **Agent connections**, and set **Default connection lifetime (seconds)**, **Maximum connection lifetime (seconds)**, **Require step-up for approval**, **Maximum active connections per user**, and **Allow portal approval** as needed. Leave a number empty to use the default in the table below. Turning **Agent connections** off stops new approvals and renewals; it does not revoke existing connections.
- **Bootstrap client.** Open the exchange-only bootstrap client (for example `authifi-mcp-bootstrap` or `nhe-agent-bootstrap`) and turn on **Agent connections** in its NHE settings. The switch appears only while **Enable NHE delegation** and **Exchange-only bootstrap for NHE use through third party clients such as Claude** are both on. Turning it on adds the `refresh_token` grant and turns on **Force DPoP**. Turning it off removes the grant and leaves **Force DPoP** on. The agent signs DPoP proofs with its own key, so there is no key to download.

### With the Management API

For each object, read the current `settings` or `config` with `GET`, change only the fields below, and send the whole object back with `PATCH`.

#### Tenant settings

`PATCH /auth/admin/tenants/{tenantId}` with `settings.nhe.connections`:

```json
{
  "settings": {
    "nhe": {
      "enabled": true,
      "connections": {
        "enabled": true,
        "defaultLifetime": 28800,
        "maxLifetime": 604800,
        "requireStepUp": true,
        "maxActivePerUser": 5,
        "allowPortalApproval": true
      }
    }
  }
}
```

| Setting               | When omitted                                         | Meaning                                                                                                                                         |
| --------------------- | ---------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| `enabled`             | Off                                                  | Allows connections in this tenant. NHE delegation (`settings.nhe.enabled`) must also be on.                                                     |
| `defaultLifetime`     | 8 hours (28800), or `maxLifetime` if that is shorter | Seconds. The lifetime preselected on the device page, and the lifetime used when the approval does not choose one. Cannot exceed `maxLifetime`. |
| `maxLifetime`         | 7 days (604800)                                      | Seconds. The longest lifetime a user can choose. Cannot exceed 30 days (2592000).                                                               |
| `requireStepUp`       | On                                                   | Approval requires a recent multi-factor sign-in. Users who have not set up MFA are asked to enrol.                                              |
| `maxActivePerUser`    | No limit                                             | The most active connections one user can hold in this tenant. A positive integer.                                                               |
| `allowPortalApproval` | On                                                   | Lets users approve from the user portal as well as the device page. When off, users approve only on this tenant's device page.                  |

A value outside these limits is rejected with `422`. The lifetime of a connection is fixed when it is created. Lowering `maxLifetime` later does not shorten connections that already exist, but it does cap every approval redeemed after the change.

#### Bootstrap client

`PATCH /auth/admin/tenants/{tenantId}/clients/{id}` on the exchange-only bootstrap client (for example `authifi-mcp-bootstrap`). Add the `refresh_token` grant, turn on `forceDPoP`, and set `nhe.connectionsEnabled`:

```json
{
  "config": {
    "grantTypes": [
      "urn:ietf:params:oauth:grant-type:device_code",
      "urn:ietf:params:oauth:grant-type:token-exchange",
      "refresh_token"
    ],
    "tokenEndpointAuthMethod": "none",
    "forceDPoP": true,
    "nhe": {
      "delegationEnabled": true,
      "exchangeOnlyBootstrap": true,
      "requireNheIdentifierOnDeviceAuth": true,
      "connectionsEnabled": true
    }
  }
}
```

The save is rejected with `422` if `connectionsEnabled` is on and the client is not exchange-only, does not list the `refresh_token` grant, or does not have `forceDPoP`. Without `connectionsEnabled`, an exchange-only client may not list `refresh_token`.

Turning **Exchange-only bootstrap** or **Enable NHE delegation** off in the console clears `connectionsEnabled`. Turning exchange-only back on resets the grants to device code and token exchange, so turn **Agent connections** on again.

Running **Set up agent** again keeps the `refresh_token` grant on `nhe-agent-bootstrap` when that client already has connections enabled. The one-step `mcp-access` call does not change an existing `authifi-mcp-bootstrap` client. `mcp-access/apply` adds only the `refresh_token` grant, `forceDPoP`, and `nhe.connectionsEnabled` to it and keeps its other settings.

## How users approve

### On the tenant's device page

The agent shows the user a code and a link to your tenant's device page. Unless the bootstrap client has `allowPrefilledDeviceCode`, the user types the code there. The page shows the agent (**NHE identifier**), the API (**Resource**), the scopes (**Maximum scopes**), the label the agent sent (marked as not verified), and the address and time of the agent's request. The user picks how long the agent may act, from preset choices up to `maxLifetime`, with `defaultLifetime` preselected, or selects **Abort** to refuse. When `requireStepUp` is on, the sign-in that follows asks for multi-factor authentication.

Every user who can sign in to your tenant can use the device page, so it is the fallback whenever portal approval is not possible. A user or group delegation policy must still cover the user and the agent. Authifi checks that, and `maxActivePerUser`, when the agent redeems the code, so an approval can succeed and the redemption still fail.

### In the user portal

When the portal is ready for approvals, the link the agent shows opens the portal's **Approve agent connection** page (`<portal URL>/agents/approve`) with the code and tenant filled in. Users can also open the page and type the code. The portal URL is the instance setting `auth.portal.baseUrl` (`AUTH_USER_PORTAL_URL`). Its default is `https://localhost:4201`, and `allowPortalApproval` is on by default.

Authifi treats the portal as ready only when `allowPortalApproval` is on and a client listed in `auth.nhe.connections.portalClients` (described below) is confidential, allows the `authorization_code` grant, and has a callback URL on the origin of `auth.portal.baseUrl`. Otherwise the link opens your device page, so an instance with no portal set up for approvals needs no extra setting. The device page link stays in the response either way, built from the tenant's issuer.

The portal page:

- approves requests in any tenant the user belongs to and is not blocked in, and shows the target tenant first. When a typed code matches open requests in more than one of the user's tenants, the user picks the tenant;
- shows the agent, the API, the scopes, the unverified agent label, and the request address and time;
- lets the user choose how long the connection lasts, from the same choices as the device page, with `defaultLifetime` preselected;
- approves only after the user has authorized the agent in that tenant. A group delegation policy is enough for token exchange but not for this page. The page tells the user whether they can authorize the agent themselves, must use the device page because the request is in another tenant, or must ask you because they have a disabled or narrower personal policy for the agent, or the agent's resource and scopes don't cover the request. Self-service authorization creates a personal policy from the agent's own resource and scopes and never approves the waiting request;
- links to your device page when the portal cannot approve the request.

An operator must also list the portal's confidential client in the instance setting `auth.nhe.connections.portalClients`, for example `[{ "tenantId": "<portal's tenant>", "clientId": "<portal BFF client id>" }]`. The list is empty by default and has no environment variable. Only the portal running behind the BFF as a confidential client belongs there; never list a public client. Until the portal client is listed, a portal approval of a connection request returns `403` with code `NHE_CONNECTION_PORTAL_CLIENT_NOT_ALLOWED`, and agents get a device page link instead of a portal link. The listed client needs a callback on the portal's origin, such as the BFF's `<portal URL>/bff/callback`, before agents get the portal link.

Authifi cannot see whether the deployed portal runs behind the BFF. The Playwright check `nhe-approval-link.spec.ts` (project `nhe-approval-link`) fails when the portal link points at a portal whose `config/config.json` does not set `services.auth.authMode` to `"bff"`.

Before it records a portal approval, Authifi checks the portal sign-in against your tenant's rules. It sends the user to your device page (`403`, code `NHE_CONNECTION_DEVICE_PAGE_REQUIRED`) when:

- `allowPortalApproval` is off;
- the user signed in to the portal through an identity provider your tenant does not have with the same name and issuer;
- the user is privileged in your tenant and the tenant requires MFA for admins;
- your tenant requires Authifi MFA that the portal sign-in cannot show.

When the portal sign-in only needs a fresh MFA, the portal asks the user to verify again and then retries (`401`, code `MFA_OR_AAL_2_REQUIRED`).

## Review and revoke connections

### In the console

Open **Agent Connections** under **Applications**. The page needs `auth.nhe.connections.list` (or a tenant administrator role); it does not need the NHE or user list scopes. The table shows each connection's agent label (marked unverified), agent, user, scopes, status, where it was approved (**Device page** or **Portal**), and when it was created and expires. The id, NHE id, user id, client, and last-used time are hidden columns.

The agent, user, and client names are the ones stored when the connection was created. For a user without a username, Authifi stores their email. The names are not updated afterwards, so a connection still shows an agent, user, or client under its old name after it is renamed or deleted, or after the user changes their email or leaves the tenant. When a connection has no stored user name, for example because it was created before Authifi stored these names, **User** shows the user's current email while they still belong to the tenant, and their user id otherwise. **Agent** and **Client** show ids when no name was stored.

Filter by **User ID**, **NHE ID**, **Status**, and **Approved on**, then select **Apply**. The page loads 50 connections at a time; select **Load more** for the next page.

To revoke, select **Revoke** on an active row. This needs `auth.nhe.connections.revoke`. The confirmation names the user and shows the agent label as plain text, and it accepts an optional one-line comment, which is recorded on the revocation's audit entry. If the connection had already expired or been revoked, the page says so instead.

Users can also review and revoke their own connections in the user portal, as described in [Agent connections](./agent-connections.md).

### With the Management API

| Method | Endpoint                                                                                       | Scope                         |
| ------ | ---------------------------------------------------------------------------------------------- | ----------------------------- |
| GET    | `/auth/admin/tenants/{tenantId}/non-human-entities/agent-connections`                          | `auth.nhe.connections.list`   |
| GET    | `/auth/admin/tenants/{tenantId}/non-human-entities/agent-connections/search`                   | `auth.nhe.connections.list`   |
| POST   | `/auth/admin/tenants/{tenantId}/non-human-entities/agent-connections/{id}/revoke`              | `auth.nhe.connections.revoke` |
| POST   | `/auth/admin/tenants/{tenantId}/non-human-entities/agent-connections/{id}/revoke-with-comment` | `auth.nhe.connections.revoke` |

The list accepts optional `userId`, `nheId`, `status` (`active`, `expired`, `revoked`), `limit` (1 to 100, default 50), and `skip` (at most 10000) filters; other values return `422`. The search route takes the same filters and adds `approvedVia` (`device-page` or `portal`). An active connection past its expiry is listed as `expired`. `revoke` takes no body; `revoke-with-comment` accepts an optional one-line `comment` of up to 255 characters and returns `422` for a comment that is not valid display text. Tenant and system administrators can call these routes without holding the scopes directly.

A revoked connection carries `revokedAt`, `revokedBy` (`user`, `admin`, or `system`), and `revokeReason`, for example `admin_requested`, `policy_deleted`, `credentials_revoked`, or `replaced` (the user approved a replacement with more scopes). The console does not show these fields. The approval IP address and the agent's key thumbprint are never returned.

Each connection in the list and search results also carries the names stored when it was created: `tenantIdentifier`, `tenantTitle`, `ownerUsername`, `nheIdentifier`, `nheName`, `clientIdentifier`, `clientName`, `resourceServerIdentifier`, and `resourceServerName`. They are empty for connections created before Authifi stored them. `ownerUsername` is the username, or the email of a user without one. When `ownerUsername` is empty, the list and search add `ownerEmail`, the user's current email, but only while the user still belongs to the tenant. Anyone with `auth.nhe.connections.list` can therefore see each owner's username or email without `auth.users.list`. Erasing a user's account clears `ownerUsername` from their connections and keeps the rest of each row, and the audit log of connection changes does not record it.

Revoking a connection deletes its refresh token and every token issued from it. The agent's next renewal fails, and its next MCP call returns `401`.

### Statuses

| Status    | Meaning                                                                  |
| --------- | ------------------------------------------------------------------------ |
| `active`  | The approval is in force and has not reached its expiry.                 |
| `expired` | The fixed lifetime has elapsed.                                          |
| `revoked` | A user, an administrator, or Authifi ended the connection before expiry. |

## What revokes a connection automatically

Authifi revokes the affected connections as soon as one of these changes is saved:

- The user is blocked, deleted, or removed from the tenant.
- The tenant, the bootstrap client, or the API is deleted.
- The agent is disabled or deleted, its identifier or type changes, or its allowed scopes change so the connection no longer fits.
- A delegation policy is created, changed, disabled, or deleted, and the policy that now applies no longer covers the connection.
- The user leaves a group, or a group is deleted, and the connection is no longer covered.
- The client's groups or the user's external groups change so the user no longer qualifies for the client.
- NHE delegation is turned off for the tenant or the client, the API stops accepting delegation tokens, an allowlist or type list is narrowed, or the client is unlinked from the API.
- A refresh token that was already used is presented again. Authifi treats that as theft and revokes the connection.
- The agent revokes its own refresh token, or the user's grants for the bootstrap client are removed.

Some changes have no save to react to, such as a group membership whose expiry date passes. Authifi catches those at the agent's next renewal and revokes the connection then.

Turning a setting back on, widening a list, or adding the user back to a group does not restore a revoked connection.

A change to a user's own permissions takes effect at the agent's next renewal: the next delegation token carries only the scopes the user can still delegate, and the connection is revoked when none remain.

## Troubleshooting

| Symptom                                                                                           | Likely cause                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Device authorization returns `invalid_request`                                                    | The bootstrap client does not have `connectionsEnabled`, or the tenant has connections off. `NHE is unavailable` means the agent is unknown, disabled, or not allowed the requested scopes.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| The agent's code redemption returns `access_denied`: "agent connections are not enabled"          | `settings.nhe.connections.enabled` or the client's `connectionsEnabled` is off.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| Redemption returns `access_denied`: "require approval after a recent multi-factor authentication" | `requireStepUp` is on and the device-page approval did not include a recent MFA. The user approves again.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Redemption returns `access_denied`: "maximum number of active agent connections"                  | The user has reached `maxActivePerUser`. Revoke an old connection or raise the limit.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| Exchange returns `invalid_scope`: "no scopes available for this NHE delegation"                   | The user can no longer delegate any approved scope, and the connection is revoked. The same message, without a revocation, means the agent asked for scopes that leave nothing after narrowing.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| Renewal or exchange returns `invalid_grant`: "agent connection is not active"                     | The connection expired or was revoked, or no delegation policy covers it any more, in which case Authifi revokes it now. The user approves a new connection after you fix the policy.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| Exchange returns `access_denied`                                                                  | The agent sent a different `resource` or NHE than it was approved for, NHE delegation is off for the tenant or client, or the tenant or client no longer allows the agent.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| The agent's device request returns `access_denied`                                                | NHE delegation is off for the tenant, or the API does not accept delegation tokens. Turn on NHE delegation in the tenant settings, or **Accept delegation tokens** on the API, as the message says. An API that never had the setting saved counts as off.                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| The portal or device page shows **This replacement adds permissions you can't give yet**          | The agent is replacing the user's connection and asks for scopes the user's account doesn't have. Give the user those scopes through a group access role on the API; the user then approves on the device page. The current connection keeps working meanwhile.                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| After sign-in, the device page shows **This request can't be approved**                           | The request replaces a connection that has expired, was revoked, or belongs to another user, and the user can give some of the requested scopes. Check that the user signed in as the account that approved the original connection; otherwise the user selects **Deny** and connects the agent again.                                                                                                                                                                                                                                                                                                                                                                                                                          |
| Portal approval returns `403` `NHE_CONNECTION_PORTAL_CLIENT_NOT_ALLOWED`                          | The portal's client is not in `auth.nhe.connections.portalClients`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| The agent's link opens the device page, not the portal                                            | The portal is not ready: `allowPortalApproval` is off, or no client in `portalClients` is confidential with the `authorization_code` grant and a callback on the `auth.portal.baseUrl` origin.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| Portal approval returns `403` `NHE_CONNECTION_DEVICE_PAGE_REQUIRED`                               | Portal approval is off or the portal sign-in cannot meet the tenant's rules. Approve on the device page.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| Portal approval returns `403` `NHE_AGENT_NOT_AUTHORIZED`                                          | The user has no active personal delegation policy that matches the agent's bootstrap client and the requested resource. Group policies don't count on the portal. When the user has no personal policy for the agent, they authorize it in the portal, or approve on the device page. When they already have a disabled or narrower personal policy, self-service will not replace it, and the device page still needs a covering user or group policy, so a tenant administrator changes that policy.                                                                                                                                                                                                                          |
| Portal approval returns `403` `NHE_AGENT_SCOPES_NOT_AUTHORIZED`                                   | A matching personal policy, or the agent's allowed scopes, does not include every requested scope. Widen the personal policy or the agent's allowed scopes.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| Portal approval returns `403` `NHE_NO_ELIGIBLE_SCOPES`                                            | The user can give the agent none of the requested scopes. The request's `scopeEligibility` lists the reason for each scope; fix it as in the next row, then the user approves again.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| After sign-in, the device page shows **Check what this agent can do**                             | Some requested scopes are unavailable to the user. Each reason has a fix: "your account doesn't have this permission": give the user the scope through a group access role on the API; "the agent's delegation policy doesn't allow this": add the scope to the policy's allowed scopes; "this agent isn't allowed to use this": add it to the agent's allowed scopes, and check that the agent is active; "no active delegation policy covers you": add an active policy for the user or one of their groups; "this API doesn't accept tokens from this agent": turn on delegation tokens for the API and allow the agent's type there. The user then selects **Check again**, or approves with the scopes that are available. |
| The device page sign-in returns `400`: "has no identity providers assigned"                       | Assign an identity provider to the bootstrap client.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| MCP returns `404`                                                                                 | With `code: MCP_DISABLED`, MCP is off on the instance. Ask a system administrator to turn on **MCP Server** in Super Admin. If the switch is locked, a deployment value sets it: check `MCP_ENABLED` and `auth.mcp.enabled` in the config files.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| The agent's renewal fails with `invalid_grant`: "agent connections are not enabled"               | Agent connections are off for the tenant, or `connectionsEnabled` is off on the client. The connection is not revoked and works again once both settings are back on.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| The agent's renewal fails with any other `invalid_grant`                                          | The connection expired or was revoked. The user approves a new connection.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
