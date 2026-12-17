---
title: HTTP Basic auth is rejected by pve-manager
description: PVE 9.2.20 returns 401 on API endpoints even with correct credentials, because Basic auth is refused outright.
visibility: public
tags: [proxmox, auth]
updated: 2026-10-09
status: published
authors: [neotales]
---

`pve-manager` 9.2.20 rejects HTTP Basic authentication on API endpoints. A request with a correct
username and password returns `401`, which reads as a wrong password rather than as an unsupported
method.

Use API tokens instead. Two non-obvious parts of the model:

- A token's rights are the **intersection** of the user's ACLs and the token's own ACLs. Both sides
  need granting, or the token authenticates successfully and is permitted nothing.
- Token ACLs use the `tokens=` key, not `users=`.

Check what a role actually grants before copying it. `PVEAdmin` does not include `Sys.Modify`, so it
produces a role that manages every VM and cannot touch the host.
