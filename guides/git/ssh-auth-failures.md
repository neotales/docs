---
title: Retries deadlock the SSH connection pool
description: A failed auth attempt trips MaxAuthTries and then PerSourcePenalties, which refuses the source IP before key exchange.
visibility: public
tags: [git, ssh]
updated: 2026-10-09
status: published
authors: [neotales]
---

Two separate limits interact badly during scripted retries.

`MaxAuthTries` counts attempts per connection. Without a `Host` stanza narrowing the key to offer,
ssh offers 10+ agent keys and exhausts the budget. Add a `HostName` pin and specify exactly one key.

`PerSourcePenalties` is the one that looks like an outage. Once retries trip it, the source IP is
refused _before key exchange_:

```text
Not allowed at this time
```

That message is not a transient failure and retrying cannot get past it, because the penalty applies
at the pre-auth stage. If a script is configured to retry auth failures, it will keep hitting its
own penalty and look like the server is down.

One diagnostic worth memorising: `Server accepts key` followed by `Permission denied` means the
**signing** failed, not authorization. The key was found and accepted; producing the signature is
what went wrong. That usually means an encrypted key with no TTY to prompt.
