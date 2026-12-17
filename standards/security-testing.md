---
title: Security specifications and automated testing
description: Authoritative RFC, OWASP, NIST, C2SP, and FIDO security invariants plus machine-readable JSON/SARIF testing pipelines for Rust auth, proxy, and vault services.
visibility: public
tags: [standards, security, rfc, owasp, testing, rust]
updated: 2026-12-15
status: published
authors: [neotales]
---

# Security specifications and automated testing

Authoritative protocol specifications, implementation footguns, architectural checklists, and machine-readable automated testing rules for security-critical Rust services (OAuth/OIDC identity providers, reverse proxies/static servers, and secrets vaults/egress proxies).

**Hard boundary:** Automated security scanners and harnesses target local loopbacks (`127.0.0.1` / `localhost`) or explicitly opted-in isolated test labs only. Never run active scanners, fuzzers, or credential tests against production hosts, production domains, or live external services.

- **Related standard:** [Cryptography, PQC, AI, robotics, IoT, and compliance](cryptography-and-compliance.md) — post-quantum timelines, FIPS 140-3 Rust backends, SIMD/hardware offload, AI/agent standards, robotics/IoT regulations, and compliance deadlines.
- **Related standard:** [Infrastructure and cloud security benchmarks](infrastructure-benchmarks.md) — verified CIS benchmarks, Cloudflare/AWS/Azure/Linux/Docker/k3s/DB hardening baselines, and agent-readable infrastructure scanners.

---

## 1. Shared baseline (all Rust services and APIs)

### Baseline standards

- **OWASP Top 10:2025** (RC Nov 2025 -> final early 2026): folds SSRF into `A01:2025 Broken Access Control` and adds `A03:2025 Software Supply Chain Failures` and `A10:2025 Mishandling of Exceptional Conditions`.
- **OWASP API Security Top 10:2023**: enforce `API1` (BOLA), `API2` (Broken Authentication), `API3` (BOPLA — mass assignment and excessive property exposure), `API4` (Unrestricted Resource Consumption), `API5` (BFLA), and `API7` (SSRF).
- **OWASP ASVS 5.0.0** (May 30, 2025): 17 chapters with revised practical Level 1 baseline; target ASVS Level 2 for auth servers, reverse proxies, and APIs, and Level 3-grade custody/isolation for vault root keys and OIDC/proxy trust boundaries.

### Shared static, supply-chain, secret, and fuzzing tools

Every tool below emits structured JSON, JSONL, SARIF 2.1.0, or regression crash artifacts consumable directly by CI and agents without screen-scraping:

| Concern              | Tool                                       | License           | Machine-readable invocation                                                       | Notes / caveats                                                                         |
| -------------------- | ------------------------------------------ | ----------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| License & dep policy | `cargo-deny`                               | MIT OR Apache-2.0 | `cargo deny check --format json` / `--format sarif` / `--audit-compatible-output` | Run across every workspace lockfile (`Cargo.lock`, `ui/`, `e2e/`, `examples/`, `wasm/`) |
| Advisory DB audit    | `cargo-audit`                              | MIT OR Apache-2.0 | `cargo audit --json --deny yanked`                                                | No native SARIF flag; convert JSON in CI tooling if needed                              |
| `unsafe` surface map | `cargo-geiger`                             | MIT OR Apache-2.0 | `cargo geiger --output-format Json`                                               | Scope `--features` on proc-macro-heavy workspaces                                       |
| Custom SAST rules    | `opengrep`                                 | LGPL-2.1          | `opengrep scan --json --output=out.json` / `--sarif --output=out.sarif`           | Use custom Rust/TS rules for Axum/Hyper/Serde/FS footguns                               |
| Secret scanning      | `gitleaks`                                 | MIT               | `gitleaks detect --report-format json --report-path out.json` (or `sarif`)        | Pass `--no-git` when scanning runtime logs or scratch dirs                              |
| Deep secret audit    | `trufflehog`                               | AGPL-3.0          | `trufflehog git file://. --json` / `--sarif`                                      | Keep `--only-verified` **off** in offline CI so scanners never probe external APIs      |
| Container & FS SCA   | `trivy`                                    | Apache-2.0        | `trivy fs . -f json -o out.json` / `-f sarif`                                     | Covers Rust `Cargo.lock`, npm lockfiles, and Docker/OCI images                          |
| Fuzzing & properties | `cargo-fuzz` / `cargo-bolero` / `proptest` | MIT / Apache-2.0  | Exit codes + `fuzz/artifacts/<target>/crash-*` + `proptest-regressions/*.txt`     | `cargo-bolero` drives `libfuzzer`/`afl`/`honggfuzz`/`kani`; no native SARIF             |

---

## 2. Auth and identity (OAuth 2.1, OIDC, SAML, Passkeys)

### Authoritative RFCs and specifications

- **OAuth 2.0 / 2.1 & extensions:**
  - `RFC 6749` (Oct 2012) — OAuth 2.0 core framework.
  - `RFC 7636` (Sep 2015) — PKCE; `S256` is mandatory (reject `plain` or allow downgrade only if explicitly opted in by legacy enterprise config).
  - `RFC 9700` / `BCP 240` (Jan 2025) — OAuth 2.0 Security Best Current Practice; deprecates Implicit (`response_type=token`) and Resource Owner Password Credentials (ROPC).
  - `OAuth 2.1` (`draft-ietf-oauth-v2-1-18`, Dec 2026) — consolidates PKCE, exact redirect URI matching, sender-constrained tokens, and removal of Implicit/ROPC.
  - `RFC 8252` (Oct 2017) — OAuth 2.0 for Native Apps (loopback/system browser, no embedded webviews).
  - `RFC 8628` (Aug 2019) — Device Authorization Grant (enforce rate limits and user-code entropy).
  - `RFC 8693` (Jan 15, 2020) — OAuth 2.0 Token Exchange (`act` delegation chain; bound delegation depth, e.g., `MAX_DELEGATION_DEPTH = 5`).
  - `RFC 8705` (Feb 2020) — Mutual-TLS Client Authentication and Certificate-Bound Access Tokens (`cnf.x5t#S256`).
  - `RFC 9068` (Oct 21, 2021) — JWT Profile for OAuth 2.0 Access Tokens (`typ: at+jwt`).
  - `RFC 9101` (Aug 21, 2021) — JWT-Secured Authorization Request (JAR).
  - `RFC 9126` (Sep 15, 2021) — Pushed Authorization Requests (PAR).
  - `RFC 9207` (Mar 18, 2022) — OAuth 2.0 Authorization Server Issuer Identification (`iss` in auth response prevents mix-up attacks).
  - `RFC 9449` (Sep 7, 2023) — Demonstrating Proof of Possession (DPoP); verify `ath`, `htm`, `htu`, `jti` replay, and clock skew.
  - `RFC 9728` (Apr 2025) — OAuth 2.0 Protected Resource Metadata (`/.well-known/oauth-protected-resource` + `WWW-Authenticate: Bearer resource_metadata="..."`).
- **OpenID Connect & Financial-grade APIs:**
  - OpenID Connect Core 1.0 & Discovery 1.0 (Feb 25, 2014; Errata Set 2 Dec 15, 2023).
  - OIDC Back-Channel Logout 1.0 & Front-Channel Logout 1.0 (Sep 12, 2022).
  - **FAPI 2.0 Security Profile (Final, Feb 19, 2025)** — high-assurance baseline: PAR + PKCE `S256` + DPoP or mTLS + `iss` (`RFC 9207`) + `private_key_jwt` / mTLS.
- **SAML 2.0 & XML security:** OASIS SAML 2.0 Core/Bindings/Profiles (2005) + Exclusive XML Canonicalization (`Exc-C14N`); strict protection against XML Signature Wrapping (`XSW 1–8`), XML External Entity (`XXE`) resolution, DTD expansion, and comment-splitting (`roxmltree` / canonical parser alignment).
- **Passkeys, MFA & NIST digital identity:**
  - **W3C WebAuthn Level 3 (W3C Recommendation, Aug 25, 2026)** (superseding Level 2 Apr 8, 2021; Level 4 FPWD Sep 15, 2026) + **FIDO2 CTAP 2.2 (Jul 14, 2025)**.
  - `RFC 4226` (Dec 2005, HOTP) & `RFC 6238` (May 2011, TOTP — single-use replay window tracking required).
  - **NIST SP 800-63-4 / 63A-4 / 63B-4 / 63C-4 (Final, Jul 31, 2025)** — password length/breach checks without arbitrary composition rules, phishing-resistant MFA guidance, federation session invariants.
- **Tokens, provisioning, cookies, hashing & workload auth:**
  - `RFC 7515–7519` (May 2015, JWS/JWE/JWK/JWA/JWT) + `RFC 8725` (Feb 2020, JWT Best Current Practices: explicit `alg` allowlist, reject `alg=none`, forbid `typ`/`kid`/`jku`/`x5u` trust without allowlist).
  - `RFC 7643` & `RFC 7644` (Sep 2015, SCIM 2.0 core schema & protocol — enforce filter parser depth/injection limits and tenant scoping).
  - `RFC 6265` (Apr 2011) & `draft-ietf-httpbis-rfc6265bis-22` (IESG-approved / RFC Editor Queue 2025–2026: `__Host-` prefix, `SameSite`, `Partitioned`).
  - `RFC 9106` (Sep 7, 2021, Argon2id), `RFC 9421` (Feb 14, 2024, HTTP Message Signatures), SPIFFE workload identity.

### Common auth service invariants checklist

1. **CSRF & origin enforcement on credential endpoints:** Never grant blanket CSRF exemptions on login/LDAP/federation POST handlers without strict `Origin` / `Sec-Fetch-Site` validation and rate limiting so cross-origin login-CSRF and credential stuffing fail closed.
2. **Multi-replica replay & rate-limit state:** Replay caches (`jti`, SAML assertion IDs, pending SSO state) and rate limiters must use shared durable atomic storage (PostgreSQL / distributed KV) in multi-replica deployments—never silent per-process `HashMap` state when replica count > 1.
3. **Uniform `RFC 9728` metadata headers:** Emit `WWW-Authenticate: Bearer resource_metadata="..."` consistently across all `401` protected-resource responses (both DPoP and plain Bearer failure paths).
4. **Loopback / local companion boundaries:** Enforce strict `Host` header allowlists, zero wildcard CORS, and loopback token binding on local companion HTTP listeners to block DNS rebinding and cross-tab CSRF.
5. **Tenant selection & destructive action safety:** Never silently fall back to an implicit default tenant on blank UI selectors, and gate role changes or destructive actions behind explicit confirmation.

### Agent-readable auth testing tools

| Tool / suite                    | Coverage                                                     | Machine-readable invocation                                                                           | Honest limits & caveats                                                 |
| ------------------------------- | ------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| **OIDF Conformance Suite**      | OIDC Core, FAPI 2.0, PKCE, `iss`, logout, token security     | `python3 scripts/run-test-plan.py --export-dir ./results-json ...`                                    | Authoritative conformance oracle; REST API exports structured JSON      |
| **Schemathesis v4**             | OpenAPI fuzzing, BOLA/BFLA, schema/status invariants         | `schemathesis run http://127.0.0.1:PORT/openapi.json --report json --report junit --report ndjson`    | Requires complete, accurate OpenAPI spec                                |
| **Nuclei**                      | Auth/header/OIDC/misconfig templates (custom + community)    | `nuclei -u http://127.0.0.1:PORT -jsonl -o out.jsonl` (or `-je out.json` / `-sarif-export out.sarif`) | Disable update checks (`NUCLEI_DISABLE_UPDATE_CHECK=true`)              |
| **OWASP ZAP Automation**        | Active + passive web/API DAST, CSRF/XSS/session scans        | `zap.sh -cmd -autorun /zap/wrk/plan.yaml` (`template: sarif-json` or `traditional-json-plus`)         | Set `ZAP_TELEMETRY=false`; scope strictly to local/lab hosts            |
| **`ffuf`**                      | Endpoint discovery, hidden routes, parameter brute force     | `ffuf -u http://127.0.0.1:PORT/FUZZ -w wordlist.txt -of json -o out.json`                             | Noise-prone if uncalibrated; filter baseline status/lengths             |
| **Custom SAML / JWT harnesses** | XSW 1–8, comment splitting, XXE, `alg`/DPoP/delegation depth | Native Rust `cargo test` / Python `pytest --junitxml=out.xml`                                         | Essential because off-the-shelf SAML/JWT tools lack full CLI automation |

_Honest gaps:_ `jwt_tool` (GPL-3.0) writes console logs with no native JSON/SARIF output; `sqlmap` (`--batch --dump-format=CSV`) has low ROI against parameterized SQL APIs; `SAMLRaider` is Burp GUI-only with no headless CLI JSON output.

---

## 3. Reverse proxy, web server, and static content

### Authoritative RFCs and specifications

- **HTTP & framing:** `RFC 9110` (HTTP Semantics), `RFC 9111` (Caching), `RFC 9112` (HTTP/1.1), `RFC 9113` (HTTP/2), `RFC 9114` (HTTP/3) — all Jun 2022; `RFC 9000` (QUIC, May 2021), `RFC 9204` (QPACK, Jun 2022), `RFC 7838` (`Alt-Svc`, Apr 2016).
- **TLS, post-quantum & ACME:**
  - `RFC 8446` (TLS 1.3, Aug 2018); `RFC 6066` (SNI, Jan 2011); `RFC 7301` (ALPN); `RFC 6797` (HSTS, Nov 2012).
  - **`RFC 10024` (Aug 2026)** — Post-Quantum / Traditional Hybrid TLS key exchange (`X25519MLKEM768`, `SecP384r1MLKEM1024`). Note: `ring`-only Rustls builds omit `X25519MLKEM768`; use `aws-lc-rs` where PQ hybrid TLS is required.
  - `RFC 8555` (Mar 2019, ACME) & `RFC 8737` (Feb 29, 2020, TLS-ALPN-01).
  - **Let's Encrypt 2025 OCSP shutdown:** Let's Encrypt dropped OCSP responder URLs on **May 7, 2025** and shut down OCSP responders on **Aug 6, 2025**. Proxies and verifiers must **never** treat missing OCSP URLs/stapling as fatal; support CRL checks, ACME Renewal Information (ARI), and short-lived certificates (`~6d` `shortlived` profile).
- **Forwarding, tunnels, compression & static semantics:**
  - `RFC 7239` (`Forwarded`, Jun 2014) & HAProxy PROXY protocol v1/v2.
  - `RFC 6455` (WebSocket, Dec 2011) & `RFC 8441` (Bootstrapping WebSockets with HTTP/2, Sep 2018).
  - `RFC 8878` (Zstandard, Feb 2021) & `RFC 7932` (Brotli, Jul 2016).
  - `WHATWG` MIME Sniffing (`X-Content-Type-Options: nosniff`), `RFC 6266` (`Content-Disposition`, Jun 2011), CSP, COOP, COEP, CORP, and `Referrer-Policy`.

### Common reverse proxy mistakes checklist

1. **`Connection:` hop-by-hop header stripping:** An attacker listing `Connection: X-Auth-User` or `Connection: X-Forwarded-For` can cause a proxy to strip trusted auth/identity headers added _earlier_ — or conversely forward attacker-supplied headers if hop-by-hop stripping runs _after_ auth injection. Strip untrusted client `Connection`-nominated headers _before_ injecting proxy auth/forwarding headers.
2. **`X-Forwarded-*` and `X_*` underscore spoofing:** Reject or overwrite client-supplied `X-Forwarded-For`, `X-Forwarded-Proto`, `X-Forwarded-Host`, `X-Real-IP`, and `Forwarded` unless the immediate TCP peer is an explicit trusted proxy CIDR/PROXY-protocol peer. Normalize or reject headers containing underscores (`X_Auth_User`) so CGI/WSGI/backend normalization cannot collide with hyphenated headers (`X-Auth-User`).
3. **SNI vs `Host` vs `:authority` mismatch:** Enforce exact normalized authority agreement between TLS SNI, HTTP/1.1 `Host`, and HTTP/2/3 `:authority`; reject duplicates or mismatches with `421 Misdirected Request` or `400 Bad Request` so domain fronting and virtual-host routing bypasses fail closed.
4. **HTTP request smuggling (`CL.TE`, `TE.CL`, `H2.CL`, `H2.TE`, `H2C`) & `0-RTT`:** Reject ambiguous framing (`Transfer-Encoding` + `Content-Length`, multiple `Content-Length` headers, obs-fold, invalid chunk extensions, `TE` in HTTP/2 other than `trailers`), disable cleartext `h2c` upgrade forwarding unless explicitly isolated, and forbid non-idempotent requests on TLS 1.3 `0-RTT` early data.
5. **Upstream keep-alive connection pool poisoning:** Never reuse a pooled upstream TCP socket after a client-aborted body, timeout, partial response, or connection-scoped state (`NTLM`/WebSocket/upgrade failure); isolate per-tenant or auth-bound upstream pools where credentials are injected.
6. **Proxy-vs-backend path normalization discrepancies:** Reject or canonically normalize `/%61dmin`, `/admin;foo=bar` path parameters, backslashes `\`, dot-segments (`/a/../admin`), and overlong/invalid UTF-8 _before_ route ACL matching, and forward the exact normalized path the ACL evaluated.
7. **Web Cache Poisoning & Web Cache Deception:** Never key shared caches on unkeyed inputs (`X-Forwarded-Host`, `X-Original-URL`, `X-Rewrite-URL`, arbitrary query params); never cache authenticated or dynamic `/api/me/x.css`-style responses solely by file extension — require explicit `Cache-Control` semantics plus content-type consistency.
8. **Dynamic upstream & Docker-label SSRF:** Validate operator/label-configured upstream targets against DNS rebinding and block link-local (`169.254.0.0/16`, `fe80::/10`), loopback, and private RFC1918/ULA ranges unless explicitly permitted for local container networks; re-resolve or pin validated `SocketAddr` at connect time.
9. **HTTP/2/3 DoS (`CVE-2023-44487`, `CVE-2024-27316`, Slowloris):** Bound `SETTINGS_MAX_CONCURRENT_STREAMS`, rate-limit stream resets (`RST_STREAM` — HTTP/2 Rapid Reset, Oct 2023), cap header list size and `CONTINUATION` frame count/bytes (`CVE-2024-27316`, Apr 2024), and enforce strict header/body read timeouts and minimum throughput against Slowloris.
10. **Admin config API & `exec` hooks:** Avoid live hot-reloadable shell `exec` hooks or unguarded `${VAR}` env expansion in admin routes, and disallow partial `PUT` deserialization with `#[serde(default)]` that silently resets omitted auth/TLS/rate-limit settings to permissive defaults.

### Common static web server mistakes checklist

1. **Path traversal, off-by-slash, symlink TOCTOU, dotfiles & Windows prefixes:** Beware `alias /var/www` off-by-slash (`/static../secret`), `strip_prefix` pitfalls, `.ENV` case-insensitive bypasses, compressed sidecars (`.env.zst`, `.env.br`, `.env.gz`) leaking unserved files, Windows `\\?\` / ADS (`::$DATA`), and TOCTOU races between `canonicalize` and `open` — use directory-FD-relative traversal with `openat2(RESOLVE_BENEATH)` on Linux (or `O_NOFOLLOW` component traversal).
2. **Directory slash open redirect (`//evil.com/`):** Canonicalizing missing trailing slashes on directories must emit relative paths or validated origin URLs so requests like `GET //evil.com` never redirect to `Location: //evil.com/`.
3. **Inline SVG & MIME-sniffing XSS:** Serve `X-Content-Type-Options: nosniff` on every static response; treat untrusted `.svg` uploads/assets as active HTML/script (`Content-Security-Policy: sandbox` or `Content-Disposition: attachment` outside trusted app bundles).
4. **Range header DoS & `If-Range` correctness (`RFC 9110 §14`):** Limit range count per request (e.g. max 8–16 non-overlapping ranges), reject or coalesce overlapping/out-of-order ranges (multipart range amplification DoS), use checked `u64` arithmetic (never `usize` on 32-bit `armv7`), and reject weak ETags (`If-Range: W/"..."`) per spec.
5. **Caching, conditional requests & BREACH (`RFC 9110 §13`, `§8.8.3.3`):** Compute distinct `ETag` values per content encoding (`foo` vs `foo.br` vs `foo.zst`), emit `Vary: Accept-Encoding`, preserve conditional precedence (`If-Match` -> `If-Unmodified-Since` -> `If-None-Match` -> `If-Modified-Since` -> `If-Range`), and never compress attacker-controlled inputs alongside secret tokens on the same response (BREACH).
6. **Uniform `security_headers` across error/redirect/static paths:** Attach HSTS, `nosniff`, `Referrer-Policy`, and frame/CSP headers to `304`, `30x` redirects, `404`, and `4xx/5xx` error pages, not only `200 OK` files.

### Agent-readable proxy, TLS, and load tools

| Tool                                         | Target surface                                                   | Machine-readable invocation                                                                          | Notes / caveats                                            |
| -------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| **`http-garden`**                            | Request smuggling, parser differentials (`CL.TE`, `TE.CL`, `H2`) | Differential JSON matrix output across proxy vs backend servers                                      | Ideal differential oracle for reverse proxies vs Hyper     |
| **`h2spec`**                                 | `RFC 9113` HTTP/2 compliance                                     | `h2spec -t -p 443 --junit-report h2spec.xml`                                                         | Fast pass/fail per RFC clause                              |
| **`h3spec` / `quic-interop-runner`**         | `RFC 9000` / `RFC 9114` HTTP/3 & QUIC                            | Structured JSON / test-result logs                                                                   | Run against local UDP loopback listeners                   |
| **`testssl.sh`**                             | TLS ciphers, curves, certs, `RFC 8446` checks                    | `./testssl.sh --jsonfile-pretty out.json --quiet https://127.0.0.1:PORT`                             | Pass `--ocsp` caveats honestly after LE 2025 OCSP shutdown |
| **`tlsx`**                                   | Fast TLS handshake / SAN / CN / PQ probe                         | `tlsx -u 127.0.0.1:PORT -json -san -cn -o out.jsonl`                                                 | Lightweight JSONL emitter                                  |
| **`TLS-Scanner` / `tlsfuzzer`**              | Bleichenbacher, padding oracle, state-machine TLS flaws          | JSON report / JUnit exit status                                                                      | Deeper protocol fuzzing for TLS terminators                |
| **Let's Encrypt `pebble`**                   | Local ACME (`RFC 8555`, `8737`, ARI, `shortlived`)               | `pebble` + `pebble-challtestsrv` local HTTP API + logs                                               | Never hit production LE endpoints in CI                    |
| **`oha` / `vegeta` / `k6` / `slowhttptest`** | Rate limiting, H2 DoS, Slowloris, body/header limits             | `oha -j ...`, `vegeta report -type=json`, `k6 --summary-export sum.json`, `slowhttptest -g -o stats` | Assert graceful `429`/`408`/`413` bounds and bounded RSS   |

---

## 4. Secrets vaults, large file crypto, autofill, and agent egress proxies

### Domain 1 — Password managers and portability

- **Specs:**
  - **FIDO Credential Exchange Format (`CXF v1.0`, Aug 14, 2025)** & **Credential Exchange Protocol (`CXP v1.0`, Working Draft)** with HPKE transport for cross-manager export/import.
  - **KDBX 4 / 4.1** (KeePassXC format — enforce bounded XML/inner-header sizes, Argon2 memory/time caps, and `Zeroizing` on protected field values).
  - **OS secret stores:** `org.freedesktop.secrets` (D-Bus Secret Service — unencrypted bus unless session-encrypted, prefer `xdg-desktop-portal` Secret portal in sandboxes), macOS Keychain (`SecItem` ACLs), Windows DPAPI (`CRYPTPROTECT_UI_FORBIDDEN` + `FILE_FLAG_OPEN_REPARSE_POINT` against reparse-point swaps).
  - **Passkeys & OTP:** W3C WebAuthn Level 3 (`/.well-known/webauthn` Related Origin Requests capped at `<= 5` eTLD+1 labels, PRF extension with domain-separated HKDF before deriving vault keys, Signal API); `RFC 6238` TOTP replay prevention; `RFC 4226` HOTP atomic compare-and-swap counter; `NIST SP 800-63B-4`; HIBP range queries with `Add-Padding: true`.

### Domain 2 — Cryptography and key custody

- **Specs:**
  - Symmetric AEAD: `NIST SP 800-38D` (Nov 2007, AES-GCM), `RFC 8439` (Jun 2018, ChaCha20-Poly1305), `XChaCha20-Poly1305`, `RFC 8452` (Apr 2019, AES-GCM-SIV for nonce-misuse resistance).
  - **AEAD key-commitment (`CTX` / `CMT-4`, 2022):** Standard AES-GCM and ChaCha20-Poly1305 are _not_ key-committing (Invisible Salamanders / multi-key collisions). Where ciphertext integrity must bind the exact key (multi-recipient vaults, password-verified envelopes, key-rotation checks), include key commitment (`CTX` or `CMT-4`).
  - KDF & KEM: `RFC 9106` (Argon2id), `RFC 5869` (May 2010) & `NIST SP 800-108r1` (Aug 2022, updated Feb 2024) HKDF, `RFC 9180` (Feb 24, 2022, HPKE), `FIPS 203` (ML-KEM) / `FIPS 204` (ML-DSA) / `FIPS 205` (SLH-DSA, Aug 13, 2024), `CNSA 2.0` (2025–2035), and **`X-Wing` (`draft-connolly-cfrg-xwing-kem-11`, Sep 2026)** hybrid KEM.
  - Lifecycle & custody: `NIST SP 800-57 Part 1 Rev 5` (May 2020), `OASIS KMIP 2.1 / 3.0`, Shamir `(k, n)` quorum splitting over wrapped root keys, and OS memory hygiene (`zeroize` / `Zeroizing<T>`, `mlock`, `PR_SET_DUMPABLE=0`, `RLIMIT_CORE=0`).
- **Compiler caveat:** `zeroize` overwrites heap/stack buffers via volatile writes, **not** spilled copies left in CPU registers or compiler-cloned stack frames. Minimize secret lifetimes, avoid cloning secret structs, keep plaintext keys in locked pages (`mlock`), and disable core dumps (`PR_SET_DUMPABLE=0`, `RLIMIT_CORE=0`).

### Domain 3 — Large, fast streaming file encryption

- **Specs:** HRRV (2015) `STREAM` construction, **`c2sp.org/age` v1** (`64 KiB` ChaCha20-Poly1305 chunks + `mlkem768x25519`), Google Tink / AWS Encryption SDK Streaming AEAD.
- **Invariants:**
  - Bound memory with streaming chunks (never buffer whole multi-GiB files).
  - Enforce the **`2^39 - 256` bit (`~64 GiB`) per-invocation limit on AES-GCM** (rotate data keys or use `XChaCha20-Poly1305` / per-chunk derived keys for huge payloads).
  - Bind `(chunk_index, is_final)` into every chunk nonce and AAD, and bind header `total_chunks` / `plaintext_len` (or authenticated `STREAM` last-chunk flag) so truncation, chunk reordering, cross-file splicing, and multi-thread nonce reuse are cryptographically impossible.

### Domain 4 — Browser and OS autofill

- **Specs & controls:** `WHATWG` `autocomplete` tokens, `/.well-known/change-password`, **Mozilla Public Suffix List (PSL)** with private-section checks (`*.workers.dev`, `*.github.io`, `*.pages.dev` must never share credentials across subdomains), exact `url_origin` matching blocking `http://` downgrade and `https://user@evil.com` userinfo traps, Apple `apple-app-site-association` (`webcredentials`) & Android `assetlinks.json`, Manifest V3 (MV3) isolated worlds.
- **UI trap defense:** Block autofill on `display: none`, `visibility: hidden`, `opacity: 0`, offscreen/tiny-clipped inputs, cross-origin iframes without explicit policy, clickjacking overlays, non-user-gesture triggers, and homograph IDN/Punycode lookalikes.

### Domain 5 — Zero-exposure agent secrets

- **Rule:** Never place raw API keys, bearer tokens, passwords, or private keys inside LLM system prompts, tool outputs, context windows, transcripts, or memory files.
- **Specs:** `SPIFFE / SPIRE` (`X.509-SVID` / `JWT-SVID`), **`IETF WIMSE` (`draft-ietf-wimse-arch-09` & `draft-ietf-wimse-http-signature-09`, Nov 2026)**, `RFC 8693` (`act` delegation claims), `RFC 9449` (DPoP), `RFC 8705` (`cnf.x5t#S256`), `RFC 9421` (HTTP Message Signatures), `RFC 9728` / MCP Authorization, short-lived JIT leases, and tamper-evident HMAC-anchored audit trails (prefer cursor pagination over `COUNT(*)` / `OFFSET` scans).

### Domain 6 — Secret injection for egress proxies

When an out-of-guest credential gateway or MITM egress proxy inserts upstream credentials on behalf of an agent or service:

1. **Redirect credential stripping:** Disable automatic redirect following (`reqwest::redirect::Policy::none()`) on outbound credential-injected requests so a malicious `302`/`307` cannot bounce injected `Authorization` / `Cookie` / API keys to an attacker host.
2. **CONNECT / SNI / `Host` authority binding:** Reject mismatched `CONNECT` target vs TLS SNI vs inner HTTP `Host` with `421 Misdirected Request`; enforce allowlisted upstream host/port/scheme per secret lease.
3. **Reflection & echo-oracle scrubbing:** Force `Accept-Encoding: identity` (or decompress boundedly before inspection) and pass upstream response bodies and headers through a streaming secret scrubber matching raw, URL-encoded, hex, base64, and JSON-escaped encodings of any active injected secret so echo endpoints (`httpbin`, error dumps, upstream debug headers) never leak the credential back to the caller.
4. **Cross-tenant phantom-token & mixed-auth confusion:** Never share phantom-token lookup caches across tenants; reject requests mixing multiple auth schemes (`400 mixed_auth`) rather than picking one silently.
5. **Pooled connection smuggling & header bleed:** Set `pool_max_idle_per_host(0)` (or strict per-lease pools) when upstream TLS/connections carry session or credential state, and strip dangerous proxy/backend headers (`x-amz-copy-source`, `Proxy-Authorization`, hop-by-hop headers) before injection.
6. **Child process ancestry isolation:** When launching subprocesses with injected env secrets, enforce process ancestry isolation on local daemon sockets so untrusted children cannot query sibling vault endpoints, and stream-scrub stdout/stderr.

### Agent-readable crypto, vault, and proxy testing tools

| Tool / suite                | Domain                                                          | Machine-readable invocation                            | Notes / caveats                                                   |
| --------------------------- | --------------------------------------------------------------- | ------------------------------------------------------ | ----------------------------------------------------------------- |
| **`C2SP/wycheproof`**       | AEAD, HKDF, ECDH, signatures, edge vectors                      | JSON vector runner (`cargo test` / JUnit)              | Essential baseline for `RFC 8439`, `RFC 8452`, AES-GCM, RSA/ECDSA |
| **`usnistgov/ACVP`**        | NIST CAVP test vectors (ML-KEM, ML-DSA, AES, HKDF)              | JSON prompt/expected-result verification               | Validate `FIPS 203/204/205` and `SP 800-108r1` conformance        |
| **`dudect-bencher`**        | Constant-time side-channel timing checks                        | `abs(max_t)` Welch t-test statistics                   | Alert when `abs(t) > 4.5` on key/HMAC/tag comparison code         |
| **`valgrind`**              | Memory safety / uninitialized reads in C/FFI paths              | `valgrind --xml=yes --xml-file=vg.xml ...`             | Useful where password/OS bindings touch C/OS APIs                 |
| **Playwright MV3 suite**    | Autofill traps (`opacity:0`, iframes, PSL, IDN)                 | `playwright test --reporter=json` / `--reporter=junit` | Drives real headless Chromium extension MV3 context               |
| **Loopback proxy red-team** | Loopback secret-injection oracle (`302`, echo, SNI, mixed auth) | Custom Rust loopback harness -> `findings.jsonl`       | Verifies redirect stripping, reflection scrubbing, and SNI binds  |

---

## 5. Metasploit scope and the agent-readable execution pipeline

### Honest role of Metasploit

`metasploit-framework` (`msfconsole -q -x` + `db_export -f xml` / JSON RPC) has **narrow, concrete value** and **high noise outside that scope**:

- **Where Metasploit adds real value (Tier 3 lab VMs only):** Probing perimeter/companion stacks on isolated test VMs — exposed PostgreSQL (`5432`), Redis (`6379`), Docker `socket-proxy` (`2375`), admin interfaces (`9090`), TLS/SSH service scanners, and lateral blast-radius validation after a foothold.
- **Where Metasploit is ~99% noise:** Pure Rust Axum/Hyper services, modern cryptography, OAuth/OIDC protocol corner cases, and HTTP/2 smuggling. Use `Wycheproof`/`ACVP`, `cargo-fuzz`, `Schemathesis`, `http-garden`/`h2spec`, `OIDF`, `Nuclei` custom YAML, and `ZAP` + Playwright instead.

### Three-tier automated security stack

1. **Tier 1 — Fast local & PR gates (`<= 5 min`, zero network):** `cargo deny check`, `cargo audit --json --deny yanked`, `cargo geiger`, `opengrep`, `gitleaks`, `trivy fs`, `Wycheproof`/`ACVP`, custom Rust SAML/JWT/`http-garden`/proxy-injection unit suites, and short `cargo-fuzz` smoke runs.
2. **Tier 2 — Scheduled & deep local loopback (`15–45 min`, `127.0.0.1` + `pebble`):** Long `cargo-fuzz`/`cargo-bolero`, `dudect-bencher`, `Schemathesis v4`, `OIDF` conformance, `h2spec`/`h3spec`, `testssl.sh`, `tlsx`, `Nuclei`, `OWASP ZAP` Automation Framework, and Playwright MV3 autofill-trap tests.
3. **Tier 3 — Isolated lab VM perimeter (opt-in only):** Full Docker Compose / systemd stack probed with `Nuclei`, `tlsx`, `testssl.sh`, and targeted `Metasploit` auxiliary/perimeter modules.

### Normalized JSONL and SARIF 2.1.0 output contract

Every Tier 1–3 runner should normalize heterogeneous tool outputs into two artifacts per run inside a `0700` temporary run directory outside git:

1. **`findings.jsonl`** (one compact JSON object per line for fast grep/triage by agents):

   ```json
   {
     "tool": "proxy-redteam",
     "rule_id": "PROXY-INJ-001",
     "cwe": "CWE-200",
     "owasp": "API7:2023",
     "severity": "high",
     "target": "http://127.0.0.1:8787",
     "endpoint": "POST /v1/proxy/forward",
     "evidence": "302 Location echoed injected Authorization header to untrusted loopback trap",
     "repro_cmd": "cargo test -p proxy-redteam redirect_strips_auth -- --nocapture",
     "artifact_path": "proxy-redteam.json",
     "confidence_hint": "high",
     "fingerprint": "sha256:..."
   }
   ```

2. **`results.sarif.json`** (standard SARIF 2.1.0 for GitHub Code Scanning / cross-repo aggregation).

### Unified runner pattern (`eng/security/run-suite.vts` + `lib.ts`)

Per [scripting.md](scripting.md), place reusable pure normalization and target-validation logic in `eng/security/lib.ts` (cross-runtime testable) and keep `eng/security/run-suite.vts` as the thin VaelJS CLI entrypoint:

- Parse `--suite tier1|tier2|tier3`, `--target <url>`, `--allow-lab-vm`, and `--run-id`.
- Call `assertSafeTarget(target, allowLabVm)` before launching any scanner.
- Construct a scrubbed subprocess environment (clearing personal/operator tokens and disabling telemetry).
- Execute the suite's tools, write raw artifacts (`0600`) inside a `0700` run directory outside git, and emit `findings.jsonl` + `results.sarif.json`.

### Verification rigor workflow

Feed `findings.jsonl` into a deterministic 5-step triage workflow:

1. Group and deduplicate raw scanner emissions by `fingerprint`.
2. Verify each candidate finding locally with the deterministic `repro_cmd` and attach explicit **Counterevidence** + **Confidence** (`high | medium | low`).
3. Calibrate CVSS-anchored severity and check real attack chains across boundaries without stacking scores.
4. Patch the root cause (not a surface regex/denylist) and add a permanent regression test to Tier 1/2.
5. Re-run `repro_cmd`, probe adjacent encoding/case/redirect/header bypasses, and record fix depth (`root-cause` vs `surface`) and status (`remediated | partially remediated | not remediated`).

### Mandatory safety guardrails

- **Target allowlist (`assertSafeTarget`):** Default-allow **only** `127.0.0.1`, `[::1]`, and `localhost`. Remote runs require explicit `--allow-lab-vm` AND membership in an explicit test-VM allowlist; unconditionally reject production hosts and public domains.
- **ACME safety:** Allow only local `pebble` or Let's Encrypt staging (`acme-staging-v02`) in automated suites; never touch production ACME endpoints.
- **Clean subprocess environment:** Strip `AWS_*`, `CF_*`, `GITHUB_TOKEN`, SSH agent sockets, and operator API keys from child scanner environments; pass only dedicated synthetic test tokens.
- **Telemetry opt-out:** Always export `DO_NOT_TRACK=1`, `NUCLEI_DISABLE_UPDATE_CHECK=true`, and `ZAP_TELEMETRY=false` before spawning scanners.
- **Artifact permissions & retention:** Create run directories with mode `0700` and raw/normalized outputs with mode `0600` outside git; **never** commit raw scanner captures, PCAPs, or synthetic secret fixtures into git.
