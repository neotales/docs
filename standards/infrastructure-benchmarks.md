---
title: Infrastructure and cloud security benchmarks
description: Verified 2026 CIS benchmarks, vendor hardening baselines, and agent-readable JSON/SARIF/OCSF/JUnit scanners across Cloudflare, AWS, Azure, Linux, Docker, Kubernetes/k3s, PostgreSQL, SQLite/D1, and Redis/Valkey.
visibility: public
tags: [standards, security, benchmarks, cis, cloudflare, aws, azure, linux, docker, kubernetes, postgres, redis]
updated: 2026-12-15
status: published
authors: [neotales]
---

# Infrastructure and cloud security benchmarks

Verified CIS benchmark versions, authoritative platform baselines (where no official CIS benchmark exists), and headless JSON/SARIF/OCSF/JUnit scanner invocations across cloud platforms, managed VMs, Cloudflare/Workers edge deployments, and self-hosted databases.

See [security-testing.md](security-testing.md) for application/protocol testing and [cryptography-and-compliance.md](cryptography-and-compliance.md) for PQC, FIPS 140-3, and regulatory compliance timelines.

---

## 1. Copyright and usage rule

**Never commit or redistribute proprietary CIS Benchmark PDFs or verbatim CIS control text.** Engineering repositories record only benchmark identifiers/versions, authored engineering baselines derived from vendor documentation, and automated scanner configurations/invocations. Where CIS publishes **no** official benchmark (`Cloudflare`, standalone `Redis`/`Valkey`, `SQLite`), this standard states that absence explicitly and enforces the primary vendor hardening baseline.

---

## 2. Cloud platforms (Cloudflare, AWS, Azure)

### Cloudflare _(no official CIS benchmark)_

- **CIS status:** CIS publishes **no** official CIS Benchmark for Cloudflare. Enforce the Cloudflare developer security baseline:
  - **Edge & origin TLS:** Set SSL/TLS mode to **`Full (strict)`**, enable **TLS 1.3** and **HSTS**, and enforce **Authenticated Origin Pulls (mTLS)** to block origin-IP bypass against origin reverse proxies and hosting VMs.
  - **DNS integrity:** Enable **DNSSEC** and publish **CAA** records restricting issuance to authorized CAs.
  - **WAF:** Enable Cloudflare Managed Ruleset + **OWASP Core Ruleset** (anomaly-scoring CRS `v3.3`) + custom rate-limiting rules.
  - **Credentials & Zero Trust:** Ban Global API Keys; use scoped, least-privilege, expiring **API Tokens** and protect internal/admin surfaces behind **Cloudflare Access** (IdP + MFA + posture).
  - **Workers / R2 / D1:** Store secrets via `wrangler secret put` (never commit plaintext secrets in `wrangler.jsonc`); bind D1/R2 through Workers `env.*` bindings; use parameterized D1 queries; keep R2 buckets private behind Workers or signed URLs.
- **Agent-readable scanners:**
  - `prowler cloudflare -M json-ocsf html` (with scoped read-only `CLOUDFLARE_API_TOKEN` & `CLOUDFLARE_ACCOUNT_ID`)
  - `checkov -d . -o sarif` (or `-o json`) on `cloudflare_*` Terraform / plan JSON
  - `trivy config --scanners misconfig -f sarif -o trivy-iac.sarif .`
  - `steampipe query --output json "select name, dnssec ->> 'status', settings ->> 'tls_1_3' from cloudflare_zone"` (note: Turbot ships `turbot/steampipe-plugin-cloudflare` and `turbot/steampipe-mod-cloudflare-insights` dashboards rather than a compliance benchmark mod)

### AWS

- **Official CIS Benchmarks (verified `2026-12-15`):**
  - **CIS AWS Foundations Benchmark:** **`v7.1.0`** (adds AWS Bedrock governance checks alongside IAM, CloudTrail, KMS, VPC, S3)
  - **CIS AWS Compute Services Benchmark:** **`v2.0.1`**
  - **CIS AWS Database Services Benchmark:** **`v2.1.1`**
  - **CIS AWS Storage Services Benchmark:** **`v1.0.1`**
  - **CIS AWS End User Compute Services Benchmark:** **`v1.2.0`**
  - **CIS Amazon EKS Benchmark:** **`v2.1.0`** (plus **EKS Auto Mode `v1.0.0` / `v1.1.0`**)
- **Workload design:** Apply the **AWS Well-Architected Security Pillar** (78+ best practices covering secure build pipelines, cyber-resilient recovery, and automated Security Hub response).
- **Agent-readable scanners:**
  - `prowler aws -M json-ocsf json-asff csv` (`-M sarif` in IaC mode)
  - `powerpipe benchmark run aws_compliance.benchmark.cis_v<ver> --export=json --export=asff` (`turbot/powerpipe-mod-aws-compliance`)
  - `scout aws --no-browser --report-dir ./aws-report` (extract JSON via `tail -n +2 ./aws-report/scoutsuite-report/scoutsuite-results/scoutsuite_results_aws-*.js | jq '.'`)
  - `checkov -d . -o sarif` / `trivy config -f sarif -o aws-iac.sarif .`

### Microsoft Azure

- **Official CIS Benchmarks (verified `2026-12-15`):**
  - **CIS Microsoft Azure Foundations Benchmark:** **`v5.0.0`** (155 controls covering subscription, Entra ID/IAM, networking, storage, logging)
  - **CIS Azure Kubernetes Service (AKS) Benchmark:** **`v2.1.0`** (`v2.0.0` targets K8s `1.29–1.35`; plus **AKS Automatic `v1.0.0`**)
  - **CIS Microsoft Azure Database Services Benchmark:** **`v2.0.1`** (Azure SQL, PostgreSQL, MySQL, Cosmos DB, and Azure Cache for Redis; MariaDB removed in `v2.0.0`)
- **Cloud benchmark:** Align AI and Azure workloads with **Microsoft Cloud Security Benchmark (`MCSB v2` Public Preview)**, which adds a dedicated **AI Security** domain (AI Platform + AI Application monitoring) and expands policy mappings to 420+ definitions.
- **Agent-readable scanners:**
  - `prowler azure --az-cli-auth -M json-ocsf` (or `--sp-env-auth`)
  - `powerpipe benchmark run azure_compliance.benchmark.<name> --export=json` (`turbot/powerpipe-mod-azure-compliance`)
  - `checkov -d . -o sarif` / `trivy config -f sarif -o azure-iac.sarif .`

---

## 3. OS, containers, and Kubernetes / k3s

### Linux host baselines

- **Official CIS Benchmarks & DISA STIGs:**
  - **Debian:** **Debian 13 `v1.1.0`** (`trixie`) | **Debian 12 `v2.0.0`** | **Debian 11 `v2.0.0`**
  - **Ubuntu LTS:** **Ubuntu 24.04 LTS `v2.0.0`** | **Ubuntu 22.04 LTS `v3.0.0`** | **Ubuntu 20.04 LTS `v3.0.0`**
  - **RHEL:** **RHEL 10 `v1.0.1`** | **RHEL 9 `v3.0.0`** | **RHEL 8 `v4.0.0`**
  - **Fedora:** **CIS Fedora Family Linux `v2.0.0`** (legacy baseline derived from Fedora 28; pair **`Distribution Independent Linux v2.0.0`** with distro-native SCAP and `systemd` hardening on modern Fedora workstations)
  - **DISA STIG:** Active **RHEL 9 STIG** and **Ubuntu 22.04 / 24.04 LTS STIGs** (via `usg`); no official DISA STIG exists for Debian or Fedora.
- **Agent-readable scanners:**
  - **OpenSCAP:** `oscap xccdf eval --profile <PROFILE_ID> --results-arf results-arf.xml --report report.html /usr/share/xml/scap/ssg/content/ssg-<distro>-ds.xml`
  - **Cinc Auditor:** `cinc-auditor exec https://github.com/dev-sec/linux-baseline --reporter json:./linux-baseline.json`
  - **systemd service sandboxing:** `systemd-analyze --json=pretty security <unit>.service` (exposure score `0.0` hardened to `10.0` exposed)
  - **Lynis:** `lynis audit system --quiet` (writes structured key-value report to `/var/log/lynis-report.dat`; `--json` is commercial Enterprise-only)

### Docker and containers

- **Official CIS Benchmark:** **CIS Docker Benchmark `v1.8.0`** (118 controls covering Docker Engine up to v28 across host, daemon, files, images, build, runtime, and Swarm).
- **Mandatory daemon/stack controls:** Enforce `live-restore`, log size/rotation caps, BuildKit GC bounds, private overlay/loopback port binding (never `0.0.0.0` on internal proxies/DBs), non-root UIDs, and read-only `socket-proxy` isolation rather than raw `/var/run/docker.sock` mounts.
- **Agent-readable scanners:**
  - `./docker-bench-security.sh -l docker-bench-security.sh.log.json`
  - `dockle -f json -o dockle-results.json <image>`
  - `trivy image -f sarif -o trivy-image.sarif <image>` and `trivy config -f sarif -o trivy-dockerfile.sarif .`

### Kubernetes and k3s

- **Official CIS Benchmarks:** **CIS Kubernetes Benchmark `v2.1.0`** (plus **EKS `v2.1.0`**, **AKS `v2.1.0`**, **GKE `v2.1.0`**, **OKE `v2.0.0`**, **OpenShift `v2.0.0`**).
- **Agent-readable scanners:**
  - **`kube-bench` (node-level host/flag/file checks):**

    ```bash
    kube-bench run --json --outputfile kube-bench.json
    kube-bench run --junit --outputfile kube-bench.xml
    kube-bench run --benchmark k3s-cis --json --outputfile k3s-bench.json
    ```

    Use `--benchmark k3s-cis` (e.g., `k3s-cis-1.24` / current k3s target) when auditing `k3s` cluster nodes.

  - **`kubescape` (RBAC, API server, manifest & Helm posture):**

    ```bash
    kubescape scan framework nsa,mitre,cis --format sarif --output kubescape.sarif
    kubescape scan framework nsa,mitre,cis --format json --output kubescape.json
    ```

---

## 4. Databases and caches

### PostgreSQL

- **Official CIS Benchmarks:** **PostgreSQL 18 `v1.0.0`** (`May 2026`) | **PostgreSQL 17 `v1.1.0`** | **PostgreSQL 16 `v1.1.0`** | **PostgreSQL 15 `v1.2.0`**.
- **Mandatory hardening baseline:**
  - `password_encryption = scram-sha-256` in `postgresql.conf`; enforce `hostssl` with `scram-sha-256` (or `cert` mTLS) in `pg_hba.conf` and reject `trust`/`md5`/`password`.
  - `ssl = on` with TLS 1.3 minimum; run applications with `NOSUPERUSER NOCREATEDB NOCREATEROLE` accounts.
  - Verify `REVOKE CREATE ON SCHEMA public FROM PUBLIC;` on upgrades and legacy databases.
  - Enable `shared_preload_libraries = 'pgaudit'` (`pgaudit.log = 'ddl, role, write'`), `log_connections = on`, and `log_disconnections = on`.
- **Agent-readable audit:**

  ```bash
  cinc-auditor exec https://github.com/dev-sec/postgres-baseline \
    -t postgres://audit_user@127.0.0.1:5432/postgres --reporter json:./pg-baseline.json
  ```

  Pair with parameterized `psql -t -A` checks verifying `SHOW password_encryption`, `SHOW ssl`, and `SELECT rolname, rolsuper FROM pg_roles`.

### SQLite, Turso (libSQL), and Cloudflare D1 _(no official CIS benchmark)_

- **CIS status:** No CIS Benchmark exists; enforce **SQLite "Defense Against The Dark Arts"** alongside Turso/D1 isolation rules:
  - Store DB files with mode `0600` inside `0700` directories; enable `PRAGMA journal_mode = WAL;` and `PRAGMA foreign_keys = ON;`.
  - Explicitly execute **`PRAGMA trusted_schema = OFF;`** on **every** new connection (unless compiled with `-DSQLITE_TRUSTED_SCHEMA=0`, SQLite defaults to `ON`).
  - Enable **`PRAGMA cell_size_check = ON;`**, `SQLITE_DBCONFIG_DEFENSIVE`, and `PRAGMA integrity_check;` on untrusted/recovered databases.
  - Keep `sqlite3_enable_load_extension` disabled, enforce parameterized queries everywhere, and AEAD-encrypt sensitive columns/vault payloads at rest (domain-separated AAD).

### Redis and Valkey _(no standalone CIS benchmark; `CVE-2025-49844` critical)_

- **CIS status:** CIS publishes **no** standalone open-source Redis or Valkey benchmark (managed Azure Cache for Redis is covered inside `CIS Azure Database Services v2.0.1`). Enforce the upstream Redis/Valkey hardening baseline:
  - **Patch `CVE-2025-49844` ("RediShell", CVSS 10.0, disclosed `2025-10-03`):** 13-year-old Lua GC use-after-free RCE via `EVAL`/`EVALSHA`. Mandate **`Redis >= 8.2.2`** (or vendor backports) or patched **Valkey `7.2` / `8.0` / `8.1` / `9.0`**.
  - **Bind & protected mode:** `bind 127.0.0.1 <private_vlan_ip>` (never `0.0.0.0`) plus `protected-mode yes`.
  - **TLS 1.3 + mTLS:** `port 0`, `tls-port 6379`, `tls-protocols "TLSv1.3"`, `tls-auth-clients yes`.
  - **ACLs (`ACL SETUSER`) over `requirepass`:**

    ```text
    ACL SETUSER default off
    ACL SETUSER app_user on >StrongPass ~app:* +@read +@write -@dangerous -eval -evalsha -fcall
    ```

  - **Memory bounds:** Set explicit `maxmemory` and deterministic eviction (`allkeys-lru` / `volatile-lru` / `noeviction`).
  - **Automated audit:** Verify `ss -tlnp` binds loopback/private VLAN only, and assert `CONFIG GET protected-mode`, `CONFIG GET tls-port`, `CONFIG GET maxmemory`, and `ACL LIST` (disabled `default`, no `+@dangerous` or Lua eval on app users).

### MySQL, MariaDB, and MongoDB _(reference versions)_

| Database Engine      | Latest Official CIS Benchmark / STIG                                  |
| -------------------- | --------------------------------------------------------------------- |
| **Oracle MySQL 8.0** | Enterprise Edition **`v1.5.0`** / Community Server **`v1.2.0`**       |
| **MariaDB**          | MariaDB 10.6 **`v1.1.0`** / MariaDB Enterprise 10.x STIG **`v1.1.0`** |
| **MongoDB**          | MongoDB 8 **`v1.0.0`**                                                |

---

## 5. Surface mapping and agent-readable output hygiene

### Surface-to-scanner mapping

Resolve target hostnames and private overlay IPs exclusively from an encrypted or external runtime config layer — **never** hardcode internal hosts or IPs in scripts, workflows, or benchmark configs.

| Infrastructure Surface                   | Applicable Baselines                                                                                            | Primary Automated Scanners                                                                                                                            |
| ---------------------------------------- | --------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Debian 13 Docker VMs**                 | CIS Debian 13 `v1.1.0`, CIS Docker `v1.8.0`, Redis/Valkey `>= 8.2.2` / patched + ACLs, PostgreSQL `17`/`18` CIS | `oscap`, `cinc-auditor` (`linux-baseline`, `postgres-baseline`), `systemd-analyze security --json=pretty`, `docker-bench-security`, `dockle`, `trivy` |
| **Debian 13 k3s VMs**                    | CIS Debian 13 `v1.1.0`, CIS Kubernetes `v2.1.0` (`k3s`), reverse-proxy TLS baseline                             | `kube-bench --benchmark k3s-cis --json`, `kubescape --format sarif`, `oscap`, `cinc-auditor`                                                          |
| **Cloudflare DNS, WAF, Workers, R2, D1** | Cloudflare Strict TLS / AOP mTLS / CRS v3.3 / Access / D1 & SQLite hardening                                    | `prowler cloudflare -M json-ocsf`, `checkov -o sarif`, `trivy config -f sarif`, `steampipe query --output json`                                       |
| **Application DB & cache stacks**        | PostgreSQL CIS, SQLite/D1/Turso hardening, Redis/Valkey `CVE-2025-49844` guardrails, Docker/OCI image hygiene   | `trivy`, `dockle`, `kubescape`, `prowler`, SQL/Redis CLI assertions                                                                                   |

### Agent-readable output ingestion rule

1. Write all scanner outputs (`SARIF 2.1.0`, `OCSF JSON`, `JUnit XML`, normalized `findings.jsonl`) exclusively inside an isolated temporary directory outside the repository (`0700` directory mode, `0600` file mode).
2. **Never commit raw scanner dumps** (`prowler`, `kube-bench`, `lynis`, `oscap`, `nmap`, `steampipe`) to git — they contain internal hostnames, private LAN/overlay IPs, DNS zones, and account metadata.
3. Convert raw outputs into the normalized `findings.jsonl` contract defined in [security-testing.md](security-testing.md) and verify each candidate finding deterministically before remediation.
