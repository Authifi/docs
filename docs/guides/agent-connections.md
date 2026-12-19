---
title: Agent connections
---

<!-- Generated from idbroker: packages/auth/docs/agent-connections-user-guide.md. Edit it there, not in Authifi/docs. -->

# Agent connections

An agent connection lets an AI agent, such as Cursor or Claude using Authifi's tenant tools, act for you for a time you choose. You approve the agent once. Until the connection expires or is revoked, the agent renews its own short-lived access without asking you again, and it never receives your sign-in token.

Tenant administrators set up and manage connections as described in [Agent connections for administrators](./agent-connections-admin.md).

## What you are approving

A connection is tied to:

- one tenant;
- one agent (a registered non-human entity, for example `authifi-mcp`);
- the API and the scopes shown when you approve;
- a key that only the agent's copy holds, so a copied credential cannot act as the agent elsewhere (it can still be used to end the connection);
- a fixed end time that you choose.

The agent can only do what you could do yourself within those scopes. If your own access changes, the agent's access narrows at its next renewal, within 15 minutes. If you can no longer delegate any of the approved scopes, the connection is revoked instead.

A connection is separate from your Authifi sign-in. Signing out does not end it, and it does not keep you signed in.

## Before you approve

Approve only a request you started yourself, for example by running `auth-cli nhe connect` a moment ago. Before you continue, check:

- **The tenant.** Make sure it is the tenant you meant to connect. The portal shows it under **Requested for tenant**; on the device page, check the tenant in the page address.
- **The agent and scopes.** Make sure they match what you set up.
- **The agent label.** The agent writes this text itself, and Authifi does not verify it. Use it to recognize your own agent, not as proof of who sent the request. `auth-cli` does not send a label, so none is shown for it.
- **The request time and address.** They should match when and where you started the agent.

If anything does not match, deny the request (or select **Abort** on the device page). Someone may be trying to get you to approve their agent.

## Approve on the device page

The agent shows a code and a link to your tenant's device page.

1. Open the link. If the page asks for the code, type the code the agent shows. Otherwise, confirm that the code on the page matches it.
2. Review the agent (**NHE identifier**), the API (**Resource**), the scopes (**Maximum scopes**), the label, and the request address and time (**Requested from** and **Requested at (UTC)**).
3. Under **Allow the agent to act for**, choose how long the connection lasts. Your tenant's default is preselected, and the choices stop at your tenant's maximum.
4. Select **Continue** and sign in. Your tenant may ask for multi-factor authentication even if you signed in recently. If you have not set up multi-factor authentication, you are asked to set it up first.

To refuse the request, select **Abort** instead. The agent then gets no token and no connection.

Every user who can sign in to the tenant can use the device page. The connection is created only if a delegation policy in the tenant lets you delegate to the agent and you are under the tenant's limit on active connections. Otherwise the agent reports an error after you approve; ask your tenant administrator.

## Approve in the user portal

If your tenant allows it and the portal is set up for approvals, the link the agent shows opens **Approve agent connection** in the user portal with the code filled in. You can also open that page and type the code. One portal approves requests in any tenant you belong to. If the portal page does not open, or says it cannot approve agent connections, use the device page link instead and type the code there.

1. Sign in to the portal if you are not signed in. The page opens again after you sign in.
2. Check the tenant shown under **Requested for tenant**. If you typed a code that matches requests in more than one of your tenants, choose the tenant where you started the agent.
3. Confirm that the user code matches the code the agent shows, and review the agent, the API, the scopes, the label, and the request time and address.
4. Under **Connection lasts**, choose how long the connection lasts. Your tenant's default is preselected, and the choices stop at your tenant's maximum.
5. Select **Approve**, or **Deny** to refuse the request. After **Deny**, the agent gets no token and no connection.

Things to know about the portal page:

- **Authorize the agent first.** The portal approves a connection only after you have authorized that agent yourself in that tenant; access through a group is not enough here, although it is on the device page. If you have not, the page says so. To authorize, open **My Agent Delegations** while the portal is signed in to that tenant, find the agent under **Unauthorized agents** on the **Agents** tab, and select **Authorize**. Then approve the request again, or deny it.
- **Extra verification.** If the tenant needs a fresh multi-factor sign-in, the portal asks you to verify. Then select **Retry approval**.
- **Device page required.** If the tenant does not allow portal approval, or your portal sign-in does not meet the tenant's rules, the page links to the tenant's device page and does not offer **Deny**. Approve there, or select **Abort** there to refuse.

## Connect Cursor or Claude with auth-cli

`auth-cli` (2.3.0 or later) runs the approval for you and keeps the connection in your operating system's keychain.

1. Point `auth-cli` at your Authifi environment first: create a CLI profile with `auth-cli config`, or set `SERVICES_AUTH_URL` and `DEFAULT_TENANT`. Without either, the command uses a built-in default environment, not yours.
2. Run `auth-cli nhe connect --nhe <agent identifier> --client-id <bootstrap client id>`. Your tenant administrator gives you both values. The command prints a code and opens the approval page. When it opens the user portal, it also prints your organization's sign-in page as a fallback. If the portal page does not work, open that sign-in page and type the code, or run the command again with `--native` to open the sign-in page directly. `--native` needs auth-cli 2.4.0 or later.
3. Approve the request as described above.
4. Add the tenant tools to your MCP host's configuration, passing the same agent identifier:

   ```json
   {
     "mcpServers": {
       "authifi": {
         "command": "auth-cli",
         "args": ["mcp", "--nhe", "<agent identifier>"],
         "env": {
           "SERVICES_AUTH_URL": "https://<your Authifi host>/_api",
           "DEFAULT_TENANT": "<tenant>"
         }
       }
     }
   }
   ```

Use the same CLI profile, Authifi URL, and tenant for both commands, because together with the agent identifier they name the stored connection. `auth-cli nhe connect` reads the URL and tenant from your CLI profile and uses `SERVICES_AUTH_URL` and `DEFAULT_TENANT` only when you have no profile, while `auth-cli mcp` lets those variables override the profile. If you have a profile, set the two variables to the profile's values or leave them out. The host keeps working for the whole connection lifetime without a restart.

Running `auth-cli nhe connect` again for the same profile, tenant, and agent replaces the stored connection and revokes the old one.

## Review and revoke your connections

In the user portal, open **My Agent Delegations** and select the **Connections** tab. It lists your agent connections in every tenant you belong to, with the tenant, the agent, its unverified label, the scopes, the status, and when each connection was created, expires, and was last used. Use **Tenant** to show one tenant. If the agent has since been deleted, the tab shows the name it had when the connection was created, and **Activity** does the same for a deleted API.

- **Activity** shows the tokens issued under a connection: when each was issued and expires, its scopes, the API, and the address it was requested from. Token values are never shown.
- **Revoke** ends one active connection.
- **Revoke all in tenant** ends every connection in the tenant selected under **Tenant**.
- **Revoke everywhere** ends every connection in every tenant you belong to.

After a connection is revoked, the agent's next renewal or tool call fails, and you approve a new connection if you want the agent back. A tenant administrator can also revoke your connections.

## When a connection stops working

An agent asks you to approve again when:

- the connection reached the end of the time you chose;
- you, an administrator, or Authifi revoked it, for example because your account, group membership, or the agent's delegation policy changed;
- the agent lost a renewal response, for example in a network failure. For safety, a renewal credential works only once, so the agent has to start over.

After a lost renewal response, the old connection is still active and counts toward your tenant's limit on active connections, if it has one. `auth-cli nhe connect` revokes the old connection only after you approve the new one, so if you are at the limit, revoke the old connection on the **Connections** tab first; otherwise approving the new connection fails.

With `auth-cli`, run `auth-cli nhe connect --nhe <agent identifier> --client-id <bootstrap client id>` again and approve the new request. A running MCP server picks up the new connection on its next request. If the server stopped when the host started because it found no connection, restart it from the host.
