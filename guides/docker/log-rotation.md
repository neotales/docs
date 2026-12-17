---
title: Compose log rotation needs explicit limits
description: The default json-file log driver never rotates, so every service must set max-size and max-file itself.
visibility: public
tags: [docker, logging]
updated: 2026-10-09
status: published
authors: [neotales]
---

The `json-file` log driver does not rotate by default. A long-running service logs until it fills
the disk, and the failure surfaces somewhere unrelated, usually as the host disappearing.

Set limits per service:

```yaml
services:
  app:
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
```

A separate trap worth knowing: calling `docker` from a systemd unit ordered `Before=docker.service`
deadlocks. The socket accepts the connection, the CLI waits for the daemon, and the daemon cannot
start until the script exits.
