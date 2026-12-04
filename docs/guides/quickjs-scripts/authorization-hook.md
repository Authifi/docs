---
title: System authorization hook scripts
---

<!-- Generated from idbroker: packages/ng-auth/src/assets/docs/quickjs-scripts/authorization-hook.md. Edit it there, not in Authifi/docs. -->

# System authorization hook scripts

System authorization hook scripts run in an isolated QuickJS worker. They are
deny-only controls: return `{ decision: "allow" }` or
`{ decision: "deny", reasonCode: "A_CONFIGURED_REASON" }`. A deny result that
omits `reasonCode` uses the first configured deny reason. Stored scripts are
fail-closed, so a timeout, capacity failure, invalid result, or runtime failure
denies when the hook is in enforce mode.

## Runtime limits

- 25 ms of wall-clock execution time per script and 4 MiB of QuickJS memory.
- 500 ms wall-clock timeout per hook, including queue time, and 1,500 ms for
  the complete hook chain.
- The default enforcement pool has 2 workers and a bounded queue of 32.
  Dry-run testing uses a separate 1-worker queue of 4, so tests cannot consume
  enforcement capacity.
- Up to 10 `ctx.getTenantVar` calls. Variable values are capped at 4 KiB.
- `ctx.logger` is bounded to 20 entries, 1 KiB per entry, and 8 KiB total.
  Dry-run logs are withheld when a tenant variable was read.

## Context and helpers

The script receives a JSON-only `ctx` with the authorization context, a fixed
`ctx.now`, `ctx.logger.info|warn|error|debug(message, metadata?)`, and
`await ctx.getTenantVar(name)`. This helper reads tenant-wide variables owned
by the default tenant and refuses variables marked as sensitive.

The only supported module import is `ipaddr.js`.

## Network and host isolation

There is no external network API: no HTTP client, timers, process, filesystem,
environment, dynamic import, or other host capability is exposed. Queued
Promise jobs are discarded when the exported function settles. This worker
boundary and the limits above reduce impact; they do not replace careful
review and monitor-mode observation before enforcement.
