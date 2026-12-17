---
title: Cryptography, PQC, AI, robotics, IoT, and compliance
description: Verified 2024–2026 PQC timelines, FIPS 140-3 Rust backends, SIMD/hardware offload, AI/agent standards, robotics/IoT regulations, and agent-readable compliance tools.
visibility: public
tags: [standards, cryptography, pqc, fips, simd, compliance, ai, robotics, iot, embedded]
updated: 2026-12-15
status: published
authors: [neotales]
---

# Cryptography, PQC, AI, robotics, IoT, and compliance

Authoritative post-quantum cryptography (PQC) timelines, FIPS 140-3 Rust boundary rules, SIMD/hardware offload baselines, 2024–2026 AI/robotics/IoT regulatory deltas, and headless compliance verification tools for Rust services, CLI tools, AI agents, and embedded/edge appliances.

See [security-testing.md](security-testing.md) for protocol RFCs, reverse-proxy/auth/vault attack checklists, and the Tier 1–3 automated testing harness.

---

## 1. Post-Quantum Cryptography (PQC) and global timelines

### NIST PQC standards and federal roadmap

| Standard / Doc           | Subject                     | Verified Status (2026-12-15)           | Key Engineering Takeaway                                                                                                                                                            |
| ------------------------ | --------------------------- | -------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **FIPS 203**             | **ML-KEM** (Kyber)          | Final (`2024-08-13`)                   | Primary KEM; use `ML-KEM-768` (or `ML-KEM-1024` for CNSA 2.0)                                                                                                                       |
| **FIPS 204**             | **ML-DSA** (Dilithium)      | Final (`2024-08-13`)                   | Primary PQC signature (`ML-DSA-65` / `87`); signs full messages                                                                                                                     |
| **FIPS 205**             | **SLH-DSA** (SPHINCS+)      | Final (`2024-08-13`)                   | Stateless hash-based backup signature; conservative code/root signing anchor                                                                                                        |
| **FIPS 206**             | **FN-DSA** (Falcon)         | Draft / in development                 | Initial public draft awaiting clearance; do **not** bet near-term shipping protocols on it                                                                                          |
| **HQC (`NIST IR 8545`)** | **HQC** backup KEM          | Selected (`2025-03-11`); FIPS drafting | Code-based diversity hedge alongside lattice `ML-KEM`; keep KEM layers crypto-agile                                                                                                 |
| **NIST SP 800-227**      | Recommendations for KEMs    | Final (`Sep 2025`)                     | Authoritative rules for KEM usage, key confirmation, binding, and KDF mixing (`SP 800-56Cr2`)                                                                                       |
| **NIST IR 8547**         | Transition to PQC Standards | Final (`2026-10-27`)                   | RSA, ECDSA, EdDSA, DH, ECDH **deprecated after 2030**, **disallowed after 2035**; EO 14412 & OMB M-26-15 push high-impact federal systems to end-2030 (KEM) / end-2031 (signatures) |
| **NSA CNSA 2.0**         | National Security Systems   | Active (`2025–2035`)                   | `2027-01-01` NSS acquisition gate; `2030` code signing; `2033` web/cloud; `2035` full. Mandates `ML-KEM-1024`, `ML-DSA-87`, `LMS`/`XMSS`, `AES-256`, `SHA-384`/`SHA-512`            |

### IETF, LAMPS, and C2SP interoperability

- **TLS 1.3 PQ/T hybrids — `RFC 10024` (`Aug 2026`):** Standardizes `X25519MLKEM768`, `SecP256r1MLKEM768`, and `SecP384r1MLKEM1024`. Modern `rustls` + `aws-lc-rs` prefers `X25519MLKEM768` by default.
- **X.509 & PKI (`LAMPS`):**
  - `RFC 9881` (`Oct 2025`) — `ML-DSA` algorithm identifiers and X.509 certificate encodings.
  - `RFC 9935` (`Mar 2026`) — `ML-KEM` algorithm identifiers and X.509 encodings.
  - `RFC 10073` — Composite `ML-DSA` + classical signatures for X.509 PKI.
  - `RFC 9629` — CMS `KEMRecipientInfo` framework (paired with active LAMPS CMS ML-KEM / ML-DSA drafts).
- **Hybrid KEM & file encryption:**
  - **`X-Wing`** (`draft-connolly-cfrg-xwing-kem-11`, `Sep 2026`): general-purpose `ML-KEM-768` + `X25519` combiner (`SHA3-256` label-bound).
  - **`c2sp.org/age` v1 PQC:** `mlkem768x25519` hybrid recipient stanza for file and backup encryption.

### Regional PQC roadmaps

- **Germany BSI (`TR-02102-1` v2026-01 & `TR-02102-2`):** Mandatory **hybrid** mode during transition; classical-only key agreement recommended only until `2031-12-31` (`2030` for classified/high-sensitivity data) and classical-only signatures until `2035-12-31`. **TLS 1.2 is phased out by `2031-12-31`** (`TR-02102-2` highlights `SecP256r1MLKEM768` and `SecP384r1MLKEM1024` for federal baselines while permitting `X25519MLKEM768`). Retains **FrodoKEM**, while newly advising **against Classic McEliece** for new developments.
- **France ANSSI:** Requires **hybrid** PQC + classical during transition; tracks the EU roadmap.
- **UK NCSC:** `2028` cryptographic inventory + roadmap; `2031` high-priority systems migrated; `2035` complete migration.
- **EU Coordinated PQC Roadmap & ETSI:** Member-state transition starts **end of 2026**; critical infrastructure (NIS2) migrated by **end of 2030**; full transition **2035**. **`ETSI TS 103 744`** standardizes quantum-safe hybrid key establishment.
- **Japan CRYPTREC:** Added **`ML-KEM`** to the official CRYPTREC Ciphers List (`ML-DSA` and `SLH-DSA` under evaluation).
- **South Korea KpqC (`Jan 2025` winners):** Standardized domestic suite: KEMs **`SMAUG-T`**, **`NTRU+`**; signatures **`HAETAE`**, **`AIMer`**.

**Engineering takeaways:**

- **TLS edge termination:** Use `rustls` + `aws-lc-rs` (never `ring`-only, which omits `X25519MLKEM768`), enabling `X25519MLKEM768` by default plus `SecP256r1MLKEM768` / `SecP384r1MLKEM1024` for federal/BSI compatibility.
- **Token & cert signing:** Use `Ed25519` (`FIPS 186-5`) or `ES256`/`ES384` today while keeping signing traits algorithm-agile for `ML-DSA` (`RFC 9881`) ahead of `2030`/`2031`; skip `FN-DSA` (`FIPS 206`) until finalized.
- **Long-lived backups & vaults:** Adopt `c2sp.org/age` `mlkem768x25519` and `X-Wing` envelopes now to neutralize harvest-now-decrypt-later risk.

---

## 2. FIPS 140-3 reality and practical Rust architecture

### CMVP module boundary and algorithm status

A FIPS 140-3 "Approved mode" is **not** merely choosing NIST-standardized algorithms. Execution must occur inside a **CMVP-validated cryptographic module boundary** (for an exact version, build artifact/hash, Operational Environment OS/CPU, and Security Policy) enforcing:

1. **POST & CAST:** Power-On Self-Tests (integrity HMAC + known-answer tests before first use) and Conditional Algorithm Self-Tests (keypair consistency per FIPS 186-5 / FIPS 203–205).
2. **CSP zeroization:** Active zeroization of Critical Security Parameters (private keys, DRBG seeds, symmetric keys).
3. **Randomness (`SP 800-90A/B/C`):** Approved DRBG (`Hash_DRBG`, `HMAC_DRBG`, `CTR_DRBG`) seeded by an `SP 800-90B` entropy source with continuous health tests (`SP 800-90C`).

**Algorithm validation status under FIPS 140-3 / `SP 800-140`:**

- **Approved:** `AES-GCM` (`SP 800-38D`), `SHA-2`/`SHA-3`/`SHAKE` (`FIPS 180-4` / `202`), `HMAC` (`FIPS 198-1`), `HKDF` via `SP 800-56Cr2` KDA, `RSA`/`ECDSA`/`Ed25519`/`Ed448` (`FIPS 186-5`), `ML-KEM` (`FIPS 203`), `ML-DSA` (`FIPS 204`), `SLH-DSA` (`FIPS 205`), and `PBKDF2` (`SP 800-132`).
- **`SP 800-132` PBKDF gap:** The `Dec 2010` standard approves **PBKDF2 only**. NIST's `May 2023` decision to add a memory-hard KDF (`Argon2id` / `scrypt`) remains stalled in extended development as of `2026`. Default/non-FIPS builds should use **`Argon2id` (`RFC 9106`)**, while strict FIPS profiles switch to high-iteration `PBKDF2-HMAC-SHA256/512`.
- **Strictly non-FIPS:** **`ChaCha20-Poly1305`** and **`BLAKE3`** are non-approved; invoking them as security functions exits FIPS mode.

### Concrete Rust and TLS cryptographic backends

| Backend                                                              | CMVP FIPS 140-3 Status (2026-12-15)                                                                                                            | PQC Support                                                                        | Operational Constraints                                                                                                                                                                                                                                     |
| -------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`aws-lc-rs` + `aws-lc-fips-sys`** (recommended Enterprise default) | **FIPS 3.1:** `#5298` (dyn), `#5314` (static `bcm.o`).<br>**FIPS 4.0:** `#5595` (dyn), `#5596` (static `bcm.o`, validates `ML-KEM` & `ML-DSA`) | `X25519MLKEM768` by default in `rustls`; `ML-KEM` & `ML-DSA` validated in FIPS 4.0 | Linux source builds need `cmake`, `go`, `nasm` (x86_64) + C/C++ toolchain. Static `bcm.o` FIPS claims apply only inside tested Linux Operational Environments (e.g., AL2023 / Ubuntu / RHEL; untargeted distros fail pre-linkage or leave the validated OE) |
| **OpenSSL 3.x FIPS Provider**                                        | `3.1.2`: `#4985` (`2025-03-10`, classical).<br>**`3.5.9`: `#5586`** (`2026-11-13`, `ML-KEM` & `ML-DSA`)                                        | Yes in `3.5+` (FIPS validated in `3.5.9` `#5586`)                                  | C FFI + `fipsmodule.cnf` provider model; loses `rustls` memory safety. Use only where C/Nginx/Envoy ecosystem interop requires OpenSSL                                                                                                                      |
| **`briansmith/ring`**                                                | None                                                                                                                                           | None (`rustls` drops `X25519MLKEM768`)                                             | Avoid wherever PQC or FIPS compliance is required                                                                                                                                                                                                           |
| **RustCrypto (`aes-gcm`, `ml-kem`, etc.)**                           | None                                                                                                                                           | Pure-Rust `ml-kem` / `ml-dsa` crates exist                                         | Preferred for portable non-FIPS defaults (`age`, `Argon2id`, `BLAKE3`, `XChaCha20-Poly1305`)                                                                                                                                                                |

> **FIPS + Hybrid `X25519MLKEM768` audit nuance:** Standalone `X25519` is not FIPS-approved. Under strict FIPS 140-3 audits, verify whether the Security Policy mandates NIST-curve hybrids (`SecP256r1MLKEM768` / `SecP384r1MLKEM1024`) or allows `X25519MLKEM768` via `SP 800-56Cr2` shared-secret concatenation, and inspect the `rustls` `fips` `CryptoProvider` curve restrictions.

### Enterprise `--features fips` gating pattern

Gate FIPS 140-3 behind an explicit `--features fips` Cargo profile (built inside the exact validated container OE) rather than breaking default portability:

- Enable `aws-lc-rs/fips` + `rustls/fips` under `#[cfg(feature = "fips")]`.
- Fail startup immediately if `aws_lc_rs::try_fips_mode().is_err()` (or equivalent FIPS self-test status) returns false.
- Under `#[cfg(feature = "fips")]`, disable/swap non-FIPS algorithms (`BLAKE3` -> `SHA-256`, `ChaCha20-Poly1305` -> `AES-256-GCM`, `Argon2id` -> `PBKDF2`) cleanly via feature-gated crypto provider traits.

---

## 3. SIMD, hardware-accelerated encryption, and kernel/HSM/TPM offload

### Mandatory portable-build and constant-time rules

1. **NEVER ship `-C target-cpu=native`:** Compiling with `RUSTFLAGS="-C target-cpu=native"` bakes build-host ISA extensions (`AVX-512`, `VAES`, `AVX2`, `ARMv8.2+`) unconditionally into LLVM codegen and causes crates like `blake3` and `cpufeatures` to **bypass runtime feature detection**. Target x86_64 hosts or ARM64 SBCs lacking those instructions crash immediately with **`SIGILL`**. Always build portable baseline targets (generic `x86_64` / `aarch64`, or at most `x86-64-v3` on controlled server fleets) and rely on runtime CPUID/auxval dispatch.
2. **NEVER write custom `unsafe` SIMD crypto inside application crates:** Delegate SIMD acceleration to audited, runtime-dispatching crates (`aws-lc-rs`, `blake3`, RustCrypto).
3. **NEVER use table-lookup software AES:** Non-CE software AES fallbacks MUST be constant-time bitsliced (`fixslice`), never cache-timing-vulnerable T-tables.

### CPU ISA extensions and ARM64 SBC hardware reality

| Architecture          | Hardware Crypto / SIMD ISA                                                                                                               | Audited Dispatch / Crates                                        | Platform Trap                                                                                                                                                                                                                                                                                                                   |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **x86_64**            | `AES-NI` + `PCLMULQDQ`, `VAES` + `VPCLMULQDQ` (`AVX2`/`AVX-512`), `SHA-NI`                                                               | `aws-lc-rs` asm; RustCrypto `fixslice`; `blake3` multi-lane SIMD | Never enable `AVX-512` statically; let `blake3`/`aws-lc-rs` runtime-dispatch                                                                                                                                                                                                                                                    |
| **ARM64 (`aarch64`)** | ARMv8 Crypto Extensions (`aes`, `pmull`, `sha2`, `sha3`), `NEON` (always present), `SVE2` (`sve2-aes`, `sve2-sha3`, `sve2-sm4` on ARMv9) | `aws-lc-rs`; RustCrypto NEON `fixslice` & `ChaCha20-Poly1305`    | **Raspberry Pi 4 (`BCM2711`, Cortex-A72) LACKS AES-CE** (`AES-256-GCM` runs at `~50–60 MB/s` in SW; **`ChaCha20-Poly1305` is 4–6x faster**). **Pi 5 (`BCM2712`, Cortex-A76) HAS AES/SHA CE** (`> 1 GB/s`, `20–30x` faster than Pi 4). Default non-FIPS cipher negotiation on no-CE ARM64 SBCs should prefer `ChaCha20-Poly1305` |
| **RISC-V**            | `Zkn` (scalar AES/SHA), `Zvkn` (vector crypto on RVV `v`)                                                                                | `is_riscv_feature_detected!` + target-specific builds only       | Ecosystem still maturing; verify crate support before shipping                                                                                                                                                                                                                                                                  |

### Kernel, HSM, TPM 2.0, and accelerator offload

- **Linux kTLS (`rustls-ktls`, `SOL_TLS` + `sendfile()`):** Supports `AES-128-GCM`, `AES-256-GCM`, and `ChaCha20-Poly1305` on Linux `5.11+` for zero-copy static serving. **Critical caveat:** TLS servers MUST explicitly handle TLS 1.3 `KeyUpdate` limits and rekey events (tearing down or rekeying kTLS sockets cleanly) rather than stalling long-lived streams.
- **OASIS PKCS#11 `v3.2` (`Jun 2026`):** Adds Section `6.67` (`ML-DSA`), `6.68` (`ML-KEM`), `6.69` (`SLH-DSA`), `C_EncapsulateKey`, `C_DecapsulateKey`, authenticated wrapping, and async primitives; integrate in Rust via `cryptoki`.
- **TCG TPM 2.0 (`Library Spec v1.85`):** Adds `ML-KEM` Endorsement Keys, `ML-DSA` Attestation Keys, and streaming signing (`SignVerifySequenceStart`, `SignSequenceComplete`, `VerifySequenceComplete`) for large unhashed ML-DSA payloads. Use `tss-esapi` + `rustls-tpm-signer` so device mTLS private keys stay inside TPM boundaries.
- **Intel QAT (`qatlib`) scoping:** **Out of scope for typical web/TLS apps.** No official first-party Rust crate exists, buffers require physically contiguous `2 MiB` hugepages (`libusdm`), and polling/ring-submission latency makes typical small TLS records _slower_ than CPU `VAES`/`AVX-512`.

---

## 4. 2024–2026 AI and AI agent standards delta

### NIST AI and agent identity milestones

- **NIST CSF 2.0 (`2024-02-26`):** Adds the **Govern (`GV`)** core function and expanded supply-chain risk (`GV.SC`) — baseline governance taxonomy.
- **NIST AI 600-1 (_GenAI Profile_, `2024-07-26`):** Maps 12 GenAI risk classes (confabulation, privacy, information security, value chain) to `GOVERN`/`MAP`/`MEASURE`/`MANAGE`.
- **NIST SP 800-218A (_SSDF GenAI Community Profile_, `2024-07-26`):** Requires hash-verifying and provenance-tracking GGUF/ONNX model weights like binaries.
- **NIST AI 100-2 E2025 (_Adversarial Machine Learning_, `2025-03-24`):** Standardizes threat vocabulary (evasion, poisoning, privacy extraction, indirect prompt injection) for RAG/FTS5 and agent reviews.
- **NIST SP 800-53 Rel 5.2.0 (`2025-08-27`):** Adds `SA-15(13)`, `SA-24`, and `SI-02(07)` for update integrity, patching, and fail-safe resiliency.
- **NIST NCCoE _AI Agent Identity & Authorization_ (`2026-02-05`) & CAISI _AI Agent Standards Initiative_ (`2026-02-17`):** Reject static over-privileged agent service accounts in favor of OAuth 2.1, OIDC, SPIFFE/SPIRE, `RFC 8693` delegation chains, short-lived JIT leases, and immutable audit logs.
- **NIST COSIS & `NIST IR 8605 / 8605A` (`2026-12-11`):** COSAiS was renamed **COSIS** (_Control Overlays for Super Intelligence Systems_, `2026-10-20`); initial drafts of `IR 8605` (Methodology) and `8605A` (Predictive SI) opened comments through `2027-02-12`, with Generative and **Single/Multi-Agent SI** overlays next on the roadmap.

### OWASP LLM, Agentic, MCP, and A2A frameworks

- **OWASP Top 10 for LLM Applications 2025 v2.0 (`2024-11-17`):** `LLM01` Prompt Injection through `LLM10` Unbounded Consumption (`LLM05` Improper Output Handling & `LLM06` Excessive Agency govern strict schema validation and tool scoping).
- **OWASP _Agentic AI – Threats and Mitigations_ (`2025-02-17`):** Baseline threat-model structure for autonomous loops and inter-agent delegation (`orchestrator` -> worker/admin boundaries).
- **OWASP Top 10 for Agentic Applications (2026) (`2025-12-09`):** `ASI01` Agent Goal Hijack, `ASI02` Tool Misuse, `ASI03` Identity & Privilege Abuse, `ASI04` Agentic Supply Chain, `ASI05` Unexpected Code Execution (RCE), `ASI06` Memory & Context Poisoning, `ASI07` Insecure Inter-Agent Communication, `ASI08` Cascading Failures, `ASI09` Human-Agent Trust Exploitation, `ASI10` Rogue Agents.
- **OWASP MCP & A2A Security Guidance (`late 2025 / Feb 2026`, _Securing Agentic Applications V2_ `Nov 2026`):** Addresses MCP tool poisoning (TOFU tool-description pinning, server auth, client sandboxing) and A2A threats (pinned HTTPS + JWS-signed Agent Cards, per-skill mTLS/OAuth authz, untrusted peer payloads, human-in-the-loop gates).

### ISO/IEC AI, CIS benchmarks, and AICPA SOC 2

- **ISO/IEC AI suite:** `42001:2023` (`2023-12-18`, certifiable AIMS), `42005:2025` (`2025-05-28`, Impact Assessment), `42006:2025` (`2025-07-07`, Accreditation for 42001 auditors), **`27090:2026` (`2026-10-14`, AI cybersecurity threats/compromises)**, plus unchanged `5338:2023` and `23894:2023`.
- **CIS (`Controls v8.1` `2024-06-24`):** Three **AI/LLM, AI Agents, and MCP Companion Guides** (`2026-04-20`), AWS Foundations `v7.1.0` (Bedrock), and **`CIS MCP Server Benchmark v1.0.0`** (`2026-09-16`, updated `v1.0.1` — **55 prescriptive recommendations across 10 domains** for MCP servers/gateways; note no standalone vendor-neutral CIS benchmark exists for local LLM runtimes like `llama.cpp`).
- **AICPA SOC 2 Exposure Draft (`late Oct 2026`):** Adds AI points of focus (governance, model drift, training data poisoning, prompt manipulation, explainability), comments through `2027-01-15`, proposed effective `2027-12-31`. Auditors test five controls across SOC 2 <-> ISO 42001: zero-retention gateway routing, immutable prompt/tool/override logs, model/subprocessor inventory, human step-up approvals, and query-time tenant RAG/FTS5 RBAC isolation.

### EU AI Act (`Reg (EU) 2024/1689`) and Digital Omnibus (`Reg (EU) 2026/1744`)

- **Already in force:** Art 5 prohibited practices & Art 4 AI literacy (`2025-02-02`); Chapter V GPAI obligations (`2025-08-02`); **Art 50 transparency** (disclosing AI interaction and marking synthetic content, **`2026-08-02`**, legacy marking grace to `2026-12-02`).
- **Postponed by Digital Omnibus (`Reg (EU) 2026/1744`, entered into force `2026-07-27`):** Annex III stand-alone High-Risk AI shifted to **`2027-12-02`**; Annex I embedded High-Risk AI in regulated products shifted to **`2028-08-02`**. Added explicit deepfake/intimate-imagery and CSAM bans and stronger AI Office enforcement.

---

## 5. Robotics, IoT, and embedded device security standards (2024–2026)

### Robotics and machinery safety-cybersecurity convergence

- **`ISO 10218-1:2025` & `ISO 10218-2:2025` (`Feb 2025`):** First mandatory safety-related **cybersecurity requirements** (formal threat assessment alongside `ISO 12100`, authenticated remote programming, signed OTA) and absorbs `ISO/TS 15066:2016` ("collaborative application").
- **`ISO/FDIS 13482:2026` (Stage `60.00`, `Nov 2026`):** Replaces 2014 personal care robot standard, expanding to personal, professional, and commercial service robots.
- **`EU Machinery Regulation (EU) 2023/1230` (mandatory `2027-01-20`):** Replaces `2006/42/EC`; mandates safety controls for **AI/ML self-evolving behavior**, **cybersecurity protection against software corruption**, and permits digital instructions.
- **Companion AI/autonomy safety specs:** `ISO/IEC TR 5469:2024` (`2024-01-08`) + `ISO/TR 22100-5:2021` (AI/ML functional safety), `UL 4600` 3rd Ed (`2023-03-17`, autonomous safety case), **`ROS 2 SROS2`** (Jazzy `2024` / Kilted `2025` — mandatory X.509/DDS Security enclaves if DDS is ever used), **`IEEE 7009-2024`** (`Jul 2024`, fail-safe autonomous design), and **`IEEE 7003-2024`** (`Jan 2025`, algorithmic bias).

### Consumer and industrial IoT regulations and baselines

| Regulation / Standard                               | Status & Effective Date                                          | Key Requirements & Engineering Traps                                                                                                                                                                                                                                                                                                  |
| --------------------------------------------------- | ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **EU RED `(EU) 2022/30` + `EN 18031-1/-2/-3:2024`** | **In force (`2025-08-01`)** via OJEU `(EU) 2025/138`             | Governs Wi-Fi/BLE/Zigbee/Thread radio devices: network (`-1`), privacy/childcare (`-2`), fraud (`-3`). **Notified Body trap:** Module A self-declaration FAILS if relying on informative `"Rationale"` sections, allowing password bypass under `6.2.5.1`/`6.2.5.2`, or omitting parental/guardian controls (`18031-2` `6.1.3–6.1.6`) |
| **EU Cyber Resilience Act `(EU) 2024/2847`**        | **Art 14 LIVE (`2026-09-11`)**; full compliance **`2027-12-11`** | Art 14 mandates 24h early-warning / 72h notification of actively exploited vulns to ENISA (applies retroactively to legacy products on market). Dec 2027 mandates CE marking, secure-by-default, support windows, and **machine-readable SBOM**                                                                                       |
| **UK PSTI Act 2022**                                | **In force (`2024-04-29`)**                                      | Bans universal default passwords, mandates public vuln disclosure policy, and requires published minimum security-update window (maps to `ETSI EN 303 645 v2.1.1`)                                                                                                                                                                    |
| **ETSI EN 303 645**                                 | `v3.1.3` (`Sep 2024`)                                            | 13 provisions: unique per-device passwords, signed OTA, no open debug ports, encrypted storage, simple factory-reset data deletion, input validation                                                                                                                                                                                  |
| **NISTIR 8259/8259A/8425 & FCC Cyber Trust Mark**   | Rollout notices `Oct–Nov 2026` -> retail `2027`                  | Covers device + companion mobile app + cloud (`ioXt` Lead Admin, `A2LA`/`ANAB` labs, QR label routing, 3-year renewal cycle)                                                                                                                                                                                                          |
| **IEC 62443-4-1 & 62443-4-2**                       | Active (`prAA` CRA alignment expected `Jan 2027`)                | Secure Product Development Lifecycle (`4-1`) and embedded component security controls (`4-2`)                                                                                                                                                                                                                                         |
| **SESIP (`EN 17927:2023`) & PSA Certified**         | Active (`EN 17927:2023`)                                         | Modular SoC/RoT certification reuse under `ISO/IEC 15408` (precision note: `ISO/IEC 18180:2013` is XCCDF, _not_ SESIP)                                                                                                                                                                                                                |
| **OWASP IoT Top 10 & FSTM**                         | Active                                                           | 9-stage Firmware Security Testing Methodology (recon through extraction, QEMU emulation, runtime `gdb`, and exploit test)                                                                                                                                                                                                             |

### Boot, OTA, media erasure, and local radio hardening

- **Linux appliances:** **UEFI Secure Boot** validating signed **Unified Kernel Images (`UKI`)** (or **U-Boot Verified Boot** with signed `FIT/FDT` on non-UEFI ARM64 SBCs), **`dm-verity`** immutable rootfs, **`systemd-cryptenroll` + TPM 2.0** LUKS2 partition binding, and **`TCG DICE`** hardware-derived attestation identities.
- **MCU accessories (`ESP32-S3` / `ESP32-C6`):** **Secure Boot v2** (`RSA-3072` PSS or `ECDSA-256` key digest in OTP eFuse — never legacy v1), **XTS-AES Flash Encryption** (plus SPI RAM encryption on S3), **MCUboot** (`imgtool`) where dual-slot swap is used, and **irreversible production eFuses** disabling JTAG (`DIS_PAD_JTAG`, `DIS_USB_JTAG` / `DIS_USB_SERIAL_JTAG`) and UART flash download (`DIS_FORCE_DOWNLOAD`, `DIS_DOWNLOAD_MANUAL_ENCRYPT`).
- **Factory reset (`NIST SP 800-88 Rev 2`, Final `2025-09-26`):** Wear-leveling defeats `rm` and single-pass overwrites. Implement Factory Reset via **Cryptographic Erase** (zeroize/rotate LUKS2 + TPM/eFuse wrapping keys) to satisfy both `SP 800-88r2` Purge/CE and `ETSI EN 303 645` Provision 11.
- **Signed atomic OTA & anti-rollback:** Align firmware metadata with **`IETF SUIT`** (`RFC 9019`, `RFC 9124`, plus 2025–2026 RFC Editor Queue manifest specs), **`TUF` / `Uptane`** (Image + Director split for downstream MCU OTA), and **`RAUC` / `Mender` / `systemd-sysupdate`** A/B dual partitions. Enforce hardware/protected NV monotonic anti-rollback (`CONFIG_BOOTLOADER_APP_ANTI_ROLLBACK`, TPM NV counters).
- **Radio & LAN appliance defenses:**
  - **Matter (`1.3` `2024-05-08`, `1.4` `2024-11-07`, `1.5` `late 2025` + `1.5.1`):** Enforce PASE commissioning, CASE mTLS, and CSA Distributed Compliance Ledger (`DCL`) `DAC -> PAI -> PAA` validation.
  - **Zigbee 3.0:** Require per-device **install codes** and tight Permit-Join windows; never rely solely on the public `ZigBeeAlliance09` (`5A:69:67:42:65:65:41:6C:6C:69:61:6E:63:65:30:39`) default key.
  - **BLE:** Require **LE Secure Connections (BT 4.2+ ECDH)** + authenticated pairing (Numeric Comparison / Passkey / OOB) and reject downgrade to unauthenticated `Just Works`.
  - **LAN HTTP DNS rebinding:** Enforce strict HTTP `Host` header allowlists, CSRF/`Origin` validation, authenticated endpoints, and zero wildcard CORS (`*`) on local appliance HTTP servers.
  - **Physical kiosks:** Disable USB mass-storage auto-mount and lock down exposed USB ports via `udev` against **BadUSB** HID keyboard injection.
  - **Deterministic policy boundary:** Never place unverified ML models directly in physical lock/safety control paths without deterministic policy enforcement and reversible safety gates.

---

## 6. Cross-cutting infra deadlines, SBOMs, and agent-readable verification tools

### Critical active and upcoming compliance deadlines

| Effective Date | Standard / Regulation                  | Mandate & Engineering Impact                                                                                                                                                              | Status (2026-12-15) |
| -------------- | -------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------- |
| `2025-03-31`   | **PCI DSS `v4.0.1`**                   | Future-dated controls mandatory: `Req 6.4.3` (payment-page script inventory/SRI), `Req 11.6.1` (tamper/header checks), `Req 8.4.2` (universal MFA), `Req 10.4.1.1` (automated log review) | **In force**        |
| `2025-08-01`   | **EU RED `(EU) 2022/30` + `EN 18031`** | Mandatory radio device cybersecurity (`-1`/`-2`/`-3`), subject to OJEU `(EU) 2025/138` restrictions                                                                                       | **In force**        |
| `2025-08-06`   | **Let's Encrypt OCSP Shutdown**        | Responders offline (AIA OCSP URLs dropped `2025-05-07`); rely on CRL, ARI, and `shortlived` certs                                                                                         | **In force**        |
| `2026-03-15`   | **CA/B Forum `SC-081v3`**              | Public TLS cert max validity & DCV reuse cut to **`200` days**                                                                                                                            | **In force**        |
| `2026-08-02`   | **EU AI Act `(EU) 2024/1689`**         | Art 50 transparency obligations active (legacy marking grace to `2026-12-02`)                                                                                                             | **In force**        |
| `2026-09-11`   | **EU CRA `(EU) 2024/2847`**            | Art 14 mandatory `24h`/`72h` ENISA active-exploit reporting (incl. legacy products)                                                                                                       | **In force**        |
| `2027-01-20`   | **EU Machinery `(EU) 2023/1230`**      | Full enforcement (AI self-evolving safety + cybersecurity)                                                                                                                                | Upcoming            |
| `2027-03-15`   | **CA/B Forum `SC-081v3`**              | Public TLS cert max validity & DCV reuse cut to **`100` days**                                                                                                                            | Upcoming            |
| `2027-12-02`   | **EU AI Act (Omnibus `2026/1744`)**    | Annex III stand-alone High-Risk AI systems                                                                                                                                                | Upcoming            |
| `2027-12-11`   | **EU CRA `(EU) 2024/2847`**            | Full conformity, CE marking, secure-by-default, **machine-readable SBOM**                                                                                                                 | Upcoming            |
| `2027-12-31`   | **AICPA SOC 2 Draft TSC**              | Proposed effective date for AI points of focus                                                                                                                                            | Proposed            |
| `2028-08-02`   | **EU AI Act (Omnibus `2026/1744`)**    | Annex I embedded High-Risk AI in regulated products                                                                                                                                       | Upcoming            |
| `2029-03-15`   | **CA/B Forum `SC-081v3`**              | Public TLS cert max **`47` days** & DCV reuse **`10` days**                                                                                                                               | Upcoming            |

- **Additional compliance baselines:** **ISO/IEC 27001:2022** (`Annex A 8.24` cryptography, key lifecycle, CI vulnerability/secret gates), **EU NIS2 & DORA** (`2025-01-17` enforceable financial ICT resilience + 24h/72h reporting + EU 2030 PQC anchor), **FedRAMP Rev 5 / FedRAMP 20x (`CR26`)** (FIPS 140-3 + JSON continuous monitoring), **HIPAA Security Rule NPRM** (eliminating "addressable" encryption loopholes toward `2027`), and **China OSCCA (`SM2`/`SM3`/`SM4`)** (**out of scope** unless deploying inside mainland China).
- **SBOM, CBOM, ML-BOM, and Provenance (`ci-cd.md` upgrades):**
  - **`SPDX 3.0.1`** (`Mar 2025`, JSON-LD modular **AI Profile** + **Security/VEX Profile**) — track model provenance alongside software packages.
  - **`CycloneDX 1.7`** (`2025-10-21`, building on `1.6` `2024-04-09`) — emit **CBOM (Cryptography Bill of Materials)** to audit `ring` vs `aws-lc-rs`/`ML-KEM` PQC readiness across repos.
  - **`SLSA v1.2`** (`2025-11-24`, building on `v1.1` `2025-04-21`) — adopt normative **Source Track** attestations alongside Build Track provenance.

### Agent-readable compliance, crypto, and firmware verification matrix

| Tool                                  | Target Domain                     | Verified Headless CLI Flags & Machine Output                                                                                                      | Primary Use & Caveats                                                                                                                       |
| ------------------------------------- | --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| **`usnistgov/ACVP-Server`**           | PQC / AES-GCM / HKDF vectors      | Load `gen-val/json-files/<algo>/{prompt.json,expectedResults.json}` in `cargo test`                                                               | Authoritative byte-level validation for crypto libraries and vaults                                                                         |
| **`aws-lc-rs` FIPS tests**            | CMVP FIPS 140-3 runtime gate      | `cargo test --features fips` + `aws_lc_rs::try_fips_mode()` startup check                                                                         | Run inside target container OS (validated OE) to verify `bcm.o` & `FIPS_mode()`                                                             |
| **`testssl.sh` / `openssl` / `tlsx`** | PQ hybrid TLS (`X25519MLKEM768`)  | `testssl.sh --jsonfile out.json --fs <host:port>`<br>`openssl s_client -connect <host:port> -groups X25519MLKEM768`<br>`tlsx -json`               | `testssl.sh` requires OpenSSL `3.5+` for PQ KEMs; track `tlsx` issue `#999` `-tls-groups` and keep `openssl s_client` as deterministic gate |
| **`cargo-criterion`**                 | SIMD / dispatch cliff detection   | `cargo criterion --message-format=json > estimates.json`                                                                                          | Detect scalar fallback regressions across x86_64 vs Pi 4 vs Pi 5                                                                            |
| **`dudect-bencher`**                  | Constant-time leak detection      | `cargo run --release --example <ct_bench> --out data.csv`                                                                                         | Check `max_t`; `abs(t) > 4.5` signals timing leak. Binary/example, not `cargo bench`                                                        |
| **`SoftHSM2` + `opensc`**             | PKCS#11 HSM CI harness            | `SOFTHSM2_CONF=/tmp/softhsm2.conf softhsm2-util --init-token --slot 0 --label ci_token --pin ... --so-pin ...` + `pkcs11-tool` / `cryptoki` tests | Check SoftHSM2 mechanism availability before running PKCS#11 v3.2 PQC calls                                                                 |
| **`swtpm` + `libtss2-dev`**           | Headless TPM 2.0 emulator         | Run `swtpm` daemon + `cargo test` (`tss-esapi` / `rustls-tpm-signer`)                                                                             | Validates sealing, unseal, PCR binding, and mTLS keys without hardware                                                                      |
| **`systemd-analyze security`**        | Systemd sandbox exposure grade    | `systemd-analyze security --json=pretty [unit.service]`                                                                                           | Gate Linux service/appliance units (`0.0` hardened to `10.0` exposed)                                                                       |
| **`syft`**                            | Rootfs / OCI / firmware SBOM      | `syft /path/to/rootfs -o cyclonedx-json=@sbom.json` (or `-o spdx-json`)                                                                           | Satisfies EU CRA Annex I Part II(1) machine-readable SBOM requirement                                                                       |
| **`grype`**                           | SBOM / rootfs CVE gate            | `grype sbom:sbom.json --output sarif` (or `json`)                                                                                                 | CI CVE threshold + SARIF upload                                                                                                             |
| **`trivy rootfs`**                    | Rootfs CVEs, secrets & misconfigs | `trivy rootfs --format sarif --output results.sarif /path/to/rootfs` (or `-f json`)                                                               | Comprehensive unpacked rootfs scan                                                                                                          |
| **`EMBA`**                            | Full Linux firmware & CRA SBOM    | `./emba -f /path/to/firmware.bin -l /tmp/emba-log/`                                                                                               | Emits CycloneDX JSON SBOMs + VEX (`F15_cyclonedx_sbom.sh`) and JSON/CSV logs (`S09_*`)                                                      |
| **`binwalk` v3**                      | Rust firmware carving & entropy   | `binwalk3 -e -l results.json firmware.bin`                                                                                                        | Verify flash encryption and zero plaintext secrets inside flash/OTA blobs                                                                   |
| **`unblob`**                          | Recursive firmware extraction     | `unblob --report report.json firmware.bin`                                                                                                        | Extracts 78+ container/FS formats with JSON offset/entropy/permission manifest                                                              |
| **`checksec`**                        | ELF binary hardening audit        | `checksec --output=json ...`                                                                                                                      | Assert `RELRO`, Stack Canary, `NX`, `PIE`, `FORTIFY_SOURCE` across Linux binaries                                                           |
| **`cve-bin-tool`**                    | Bundled C/OS binary CVE audit     | `cve-bin-tool -f json <dir_or_sbom>`                                                                                                              | Secondary NVD/OSV binary signature scan for bundled C dependencies                                                                          |
| **`nmap`**                            | Appliance LAN port exposure       | `nmap -oX scan.xml <appliance-ip>`                                                                                                                | Verify zero unexpected open ports/services (OWASP FSTM Stage 7)                                                                             |
| **`cargo-fuzz` / `boofuzz`**          | Protocol parser fuzzing           | `cargo fuzz run <target> -- -runs=<n> -max_len=<bytes> -max_total_time=<s> -workers=<n>`                                                          | Fuzz Matter/Zigbee/BLE/mDNS CBOR & TLV decoders; `boofuzz` for black-box wire protocols                                                     |
| **`qemu-system-aarch64` + `swtpm`**   | Headless ARM64 measured-boot CI   | Boot Linux ARM64 image attached to `swtpm`                                                                                                        | Verifies UEFI/U-Boot + TPM PCRs + systemd unit grades in headless CI                                                                        |
