---
title: API access-token claims scripts
---

<!-- Generated from idbroker: packages/ng-auth/src/assets/docs/quickjs-scripts/token-claims.md. Edit it there, not in Authifi/docs. -->

# API access-token claims scripts

An API custom-claims script runs when Auth issues an access token for that API and a tenant user exists. Returned fields are merged into the token.

To add Resource Scoped grants without a script, set `includeRsRolesInAccessToken` on the API. Auth then adds `org.authifi.rs.roles` (resource ID to sorted role names) and `org.authifi.rs.permissions` (resource ID to sorted linked RBAC permission names; a resource with none is omitted) to user and client-credentials access tokens. The custom script runs only for user tokens, and it cannot set or overwrite those claims.

## Function contract

```js
export default async function (ctx) {
    return {
        department: await ctx.getUserSecret('department'),
    };
}
```

Return an object of claim names to values. Existing token keys are not overwritten. You may instead declare two parameters and call `callback(null, claims)`.

The following fields are always ignored:

- `org.labshare.nhe.bootstrap_verified`
- `org.labshare.nhe.delegation_verified`
- `org.labshare.nhe.delegation_issuance_pending`
- `org.authifi.rs.roles`
- `org.authifi.rs.permissions`

For NHE delegation tokens, `scope` and `aud` are also ignored.

Access-token claims scripts have a three-second execution limit.

## Context

| Member                                       | Description                                                                                                                                                                                                                                        |
| -------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ctx.secrets.user`                           | `{ id, email, familyName, givenName, middleName }` for the token subject.                                                                                                                                                                          |
| `ctx.secrets.claims`                         | An empty object. User fields are under `ctx.secrets.user`.                                                                                                                                                                                         |
| `ctx.tenantId`                               | Numeric tenant ID.                                                                                                                                                                                                                                 |
| `ctx.namespaceId`                            | API namespace ID or `null`.                                                                                                                                                                                                                        |
| `ctx.resourceServerId`                       | Numeric ID of the resource server the token is being issued for.                                                                                                                                                                                   |
| `await ctx.getTenantVar(name, isSensitive?)` | Reads a tenant or namespace variable.                                                                                                                                                                                                              |
| `await ctx.getUserSecret(name)`              | Reads the current user's secret and returns its plaintext value.                                                                                                                                                                                   |
| `await ctx.getUmrsGrants()`                  | Active UMRS grants for the token user on this resource server. Each item is `{ roleName, resourceId, expiresAt (ISO or null), source }`. Expired grants, ended group memberships, other resource servers, and Auth-owned policy roles are omitted. |

Job fields and helpers such as `ctx.job`, `ctx.getSecret`, `saveReport`, and key-manager maintenance functions are not available.

## Globals

| Global                                              | Description                                                          |
| --------------------------------------------------- | -------------------------------------------------------------------- |
| `callback(error, result)`                           | Completes a two-parameter script.                                    |
| `log(message, ...args)`                             | Writes to the server log with a QuickJS prefix.                      |
| `logger.info\|warn\|error\|debug(message, ...args)` | Writes to the corresponding server log level.                        |
| `await jobLog(message)`                             | Writes to the server log; it does not create a job-log row.          |
| `await fetch(url, init?)`                           | HTTP client returning `{ status, statusText, data }`.                |
| `axios.get\|post\|put\|patch\|delete(...)`          | Deprecated compatibility HTTP API. Prefer `fetch`.                   |
| `await generateExcel(worksheets)`                   | Generates an xlsx workbook and returns its bytes as a base64 string. |
| `btoa(text)` / `atob(encoded)`                      | Base64 encoding and decoding.                                        |

## HTTP and runtime behavior

`fetch` and `axios` resolve to `{ status, statusText, data }`; use `response.data`, not `response.json()`. Non-2xx responses reject. Token scripts do not receive an automatic client-credentials token.

- **Imports and evaluation:** only `ipaddr.js` can be imported. `eval` and `Function` constructors are disabled.
- **Memory, stack, and source:** 8 MiB memory limit, 256 KiB stack limit, and 512 KiB script source limit.
- **HTTP calls:** 200 total `fetch` and `axios` requests per run. Up to 10 requests run concurrently; additional concurrent requests queue up to 20 MiB of queued request data, and requests past either cap reject.
- **Payload and result size:** each `ctx` property is limited to 2 MiB. Outgoing HTTP requests, HTTP responses, and the script result are each limited to 2 MiB.
- **Logging:** 200 entries or 64 KiB total per run across `log`, `logger`, and `jobLog`. Extra log output is truncated with one warning.
- **Context serialization:** data copied to `ctx` omits functions, converts dates to UTC strings, and encodes buffers as base64 strings.
