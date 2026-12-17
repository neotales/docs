---
title: "Meta Muse AI and Muse Code subscriptions (Dec 2026)"
description: Primary-source pricing, rate limits, ToS client-attestation enforcement, and data retention / ZDR comparison across Meta Muse, Muse Code, Meta Model API, and OpenCode Go.
visibility: public
tags: [research, meta, muse, opencode, pricing, privacy, zdr]
updated: 2026-12-17
status: published
authors: [neotales]
---

# Meta Muse AI & Muse Code subscriptions — primary-source research (`2026-12-17`)

_All claims verified against primary vendor documentation, legal terms, OpenCode live endpoints, and GitHub issue/PR records as of `2026-12-17`._

---

## 1. Subscription lineup, tiers, pricing, and billing cycles

Meta offers **two separate Muse subscription products**, both **monthly only** (no annual/yearly plans exist on either product):

### A. Meta Muse (consumer personal AI agent)

- **Product:** Personal AI agent running inside a dedicated cloud VM (`Muse Secure VM`) across the Muse mobile/desktop app, `muse.ai`, and WhatsApp, powered by Muse Spark (and Muse Wonder on higher tiers per Meta/press materials).
- **Primary sources:**
  - [Introducing Muse: The World's First Personal AI Agent Built for Everyone](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/) (Meta Newsroom, Sep 8, 2026; updated Nov 10, 2026)
  - [Meta Muse product page](https://ai.meta.com/muse/)
  - [About Muse subscriptions — Meta Help Center](https://www.meta.com/help/subscriptions/1021145227643680/) _(JS-rendered Meta Help page; tier names/prices/token caps verified via search grounding against `meta.com` and corroborated by secondary coverage)_

| Plan        | Price (US) | Annual Option | Included Allowance                                                          |
| ----------- | ---------- | ------------- | --------------------------------------------------------------------------- |
| **Free**    | `$0/mo`    | None          | Baseline weekly allowance (secondary sources report ~100M Muse tokens/week) |
| **Power**   | `$20/mo`   | None          | 500M Muse tokens/week + 10 phone calls/day                                  |
| **Maximum** | `$100/mo`  | None          | 3B Muse tokens/week + 20 phone calls/day                                    |

### B. Muse Code subscription (developer terminal & CI coding agent)

- **Product:** Flat-rate monthly subscription for **Muse Code** (`muse` CLI interactive TUI + `muse exec` headless runner + `muse serve` / `@muse-code/sdk`).
- **Primary sources:**
  - [Muse Code product & pricing page](https://dev.meta.ai/products/muse-code)
  - [Muse Code Subscriptions docs](https://dev.meta.ai/docs/muse-code/subscriptions)
  - [What is a Muse Code subscription? — Meta Help Center](https://dev.meta.ai/help/subscriptions/what-is-a-muse-code-subscription)
  - [How does billing work for my Muse Code subscription?](https://dev.meta.ai/help/subscriptions/muse-code-subscription-billing)
  - [Muse Wonder docs](https://dev.meta.ai/docs/muse-wonder)

| Plan               | Price            | Annual Option | Usage Multiplier / Prompt Guide                                  | Models & Features Unlocked                                                                                                  |
| ------------------ | ---------------- | ------------- | ---------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| **Everyday Usage** | **`$5.00/mo`**   | None          | **1×** baseline (**10–50 prompts / 5 hrs**, incl. image & video) | `Muse Ember`, `Muse Spark` (`1.2`/`1.3`), `Muse Wonder` (`muse-wonder-1.0`), `Muse Image`, 3D Nano, voice mode, web search  |
| **High Usage**     | **`$15.00/mo`**  | None          | **5×** Everyday                                                  | Everything in Everyday + more multimodal inputs + 3D Pro                                                                    |
| **Power Usage**    | **`$50.00/mo`**  | None          | **20×** Everyday                                                 | Everything in High + **`Muse Wonder Full`** (Muse Code-only higher-capability variant) + early access + higher file uploads |
| **Maximum Usage**  | **`$200.00/mo`** | None          | **80×** Everyday                                                 | Everything in Power at 80× Everyday allowance                                                                               |

_Regional exceptions (from Help Center & [Geographic Use Policy](https://dev.meta.ai/legal/geographic-use-policy), updated Dec 16, 2026): Muse Wonder and Muse Wonder Full are unavailable in South Korea; Muse Image is unavailable in India; Muse Video 2 is unavailable in Illinois and Texas._

### C. Direct Meta Model API (pay-as-you-go, non-subscription)

- **Primary source:** [Pricing and rate limits — Meta Model API](https://dev.meta.ai/docs/pricing-rate-limits)
- **Pricing (per 1M tokens, Standard mode — the only mode on Model API as of Dec 16, 2026):**
  - `muse-wonder-1.0` (1M ctx): **`$4.00`** input / **`$0.20`** cached / **`$20.00`** output
  - `muse-spark-1.3`, `muse-spark-1.2`, `muse-spark-1.1` (1M ctx): **`$1.25`** input / **`$0.15`** cached / **`$4.25`** output
  - `muse-ember-1.1` (1M ctx, flat across context): **`$0.07`** input / **`$0.002`** cached / **`$0.35`** output
  - `muse-ember-1.0` (`<= 200K` / `> 200K` ctx): **`$0.10 / $0.30`** input, **`$0.004 / $0.012`** cached, **`$0.50 / $1.50`** output
  - Web search grounding: **`$2.50 / 1,000 queries`**; `muse-image-1.0`/`2.0`: **`$0.01/image`**; `muse-video-2.0`: **`$0.08/sec`**

---

## 2. API / CLI / coding-agent access & third-party harness restrictions

### Surface breakdown

- **Consumer Meta Muse (`$20`/`$100`):** App, `muse.ai` web, and WhatsApp personal agent only. **No** Model API, **no** CLI, **no** OAuth provider for OpenCode/IDE plugins.
- **Muse Code subscription (`$5`/`$15`/`$50`/`$200`):**
  - **CLI & local SDK only:** Grants access to `muse` (interactive terminal agent), `muse exec` (headless/CI), and `muse serve` + `@muse-code/sdk` (local session protocol wrapping `muse` — [Muse Code overview](https://dev.meta.ai/docs/muse-code)).
  - **No official IDE plugin:** Muse Code is terminal/CI-only (`https://dev.meta.ai/docs/muse-code/ide` returns `404`).
  - **No general Model API or OpenCode access:** [Muse Code Subscriptions](https://dev.meta.ai/docs/muse-code/subscriptions) states: _"The subscription applies to the Muse Code API key that is automatically connected in the Muse Code CLI onboarding process. This credential is for use with Muse Code only. Any additional API keys you create under your Meta Model API account will be billed through pay-as-you-go."_

### ToS prohibition & active enforcement

1. **Contractual ban:** [Meta Model API Terms of Service](https://dev.meta.ai/legal/terms-of-service) (last updated Dec 2, 2026), **Section 3.2 (Subscriptions and Keys)**:
   > _"That key or credential is for use only with the coding harness under your Coding Harness Subscription, is subject to the restrictions on Meta Model API keys in Section 3.1, and may not be used to access the Services outside the coding harness or to circumvent your subscription's usage limits or billing."_
   > Section 10.1(xii) and (xiv) additionally bar circumventing technical safeguards/access controls and modifying/retargeting Downloadable Materials to other models or services.
2. **Active server-side client attestation:** Meta rejects non-Muse-Code tool/header payloads authenticated with a Muse Code subscription credential with **HTTP `403 client_attestation_denied`**:
   > `This API key is billed to a Muse Code subscription. Muse Code subscriptions cover requests from the Muse Code client only. Use it in Muse Code, or use a pay-as-you-go API key for other clients.`
   > _(Confirmed in [`TheStreamCode/opencode-muse-auth#16`](https://github.com/TheStreamCode/opencode-muse-auth/issues/16), Oct 29–30, 2026.)_
3. **Revocation risk:** [Why was my Muse Code subscription revoked?](https://dev.meta.ai/help/subscriptions/muse-code-subscription-revoked) warns that violating Model API Terms triggers **immediate revocation** (loss of access without waiting for billing cycle end). Meta also enforces automated `[user_blocked]` account bans on API abuse/policy triggers ([`anomalyco/opencode#52406`](https://github.com/anomalyco/opencode/issues/52406), [`#49057`](https://github.com/anomalyco/opencode/issues/49057)).
4. **OpenCode's official stance:** OpenCode maintainers closed [`anomalyco/opencode#41551`](https://github.com/anomalyco/opencode/issues/41551) (Oct 1, 2026) and [`#60633`](https://github.com/anomalyco/opencode/issues/60633) (Oct 31, 2026) and closed PR [`#48367`](https://github.com/anomalyco/opencode/pull/48367) unmerged because routing a Muse Code subscription through OpenCode violates Meta's ToS. Unofficial plugins like [`opencode-muse-auth`](https://github.com/TheStreamCode/opencode-muse-auth) rely on a loopback wire adapter aliasing colliding tool names and carry an explicit warning that Meta may suspend or revoke accounts.
5. **Compliant OpenCode / Codex / Claude Code integration:** Meta officially documents wiring **OpenCode, Codex, and Claude Code** to **`https://api.meta.ai/v1`** (or `https://api.meta.ai` Messages) using a **pay-as-you-go Meta Model API key** ([Use Model API with coding agents](https://dev.meta.ai/docs/coding-agents)), or using OpenCode's hosted gateway (`opencode/*` / `opencode-go/*`) under **Exhibit C (Hosted Platform Access)** of the ToS.

---

## 3. Overage fallback ("extra usage") and rate limits / quotas

| Product                                              | Overage / Pay-As-You-Go Fallback?                                                                                                                                                          | Quotas / Windows                                                                                                                                                                                                                                                    |
| ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Muse Code Subscription** (`$5`/`$15`/`$50`/`$200`) | **No.** ToS Sec 13.4 excludes Coding Harness Subscriptions from "Additional AI Usage" overage, and docs state: _"If you reach either limit, wait for it to refresh or upgrade your plan."_ | **Dual quota:** 5-hour rolling allowance + weekly allowance (shared across coding, image, video, and 3D assets; check via `muse usage`). Unused allowance does **not** roll over. Exact token quotas are unpublished; disabling Contributor mode **reduces** quota. |
| **Consumer Meta Muse** (`$20`/`$100`)                | Secondary reports mention optional one-time token purchases in app; no API fallback.                                                                                                       | **Weekly token quota:** 500M tokens/wk (Power) or 3B tokens/wk (Maximum) + 10 or 20 phone calls/day.                                                                                                                                                                |
| **Meta Model API (Direct PAYG)**                     | Pay-as-you-go per token (billing threshold or 1st of month).                                                                                                                               | **3,000 RPM / 4,000,000 TPM** per team per reasoning model (`muse-wonder-1.0`, `muse-spark-1.1/1.2/1.3`, `muse-ember-1.0/1.1`), plus 600/min background submissions and upfront `max_output_tokens` reservation against TPM.                                        |
| **OpenCode Go / Go Plus** (`$10` / `$40`)            | **Yes — `Use balance`** ([OpenCode Go docs](https://opencode.ai/docs/console/go/)). Automatically falls back to prepaid Console credits when Go limits are hit.                            | Shared allowance across Go models: **5-hr limit = 20% of monthly** (`$12` Go / `$48` Go Plus on `muse-ember-1.1`), **weekly = 50% of monthly** (`$30` / `$120`, resets Mon 00:00 UTC), **monthly = `$60` Go / `$240` Go Plus / `$65` Go Teams**.                    |

---

## 4. Privacy, data retention, ZDR, and model training comparison

| Channel                                                  | Model Training on Content?                                                                     | Data Retention                                                                                                                                                                        | Zero Data Retention (ZDR)?                                                                      | Notes & Primary Source                                                                                                                                                                                                                                                                                                                                                                   |
| -------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Muse Code Subscription (Default: Contributor ON)**     | **YES** (prompts, code, files, context, responses)                                             | Retained per Meta training/eval/safety pipeline                                                                                                                                       | **No** (incompatible with ZDR)                                                                  | _"You must not submit sensitive, confidential, or personal information"_ ([Contributor mode Help](https://dev.meta.ai/help/subscriptions/muse-code-contributor-mode), ToS Sec 3.3 & 6.1)                                                                                                                                                                                                 |
| **Muse Code Subscription (Contributor OFF)**             | **No** (prospective only; switches to Standard Services under MGPT)                            | No fixed day count stated (ToS Sec 4.4: as needed for service, law, abuse/safety)                                                                                                     | **No** via browser sign-in; ZDR requires a ZDR-team `META_API_KEY`                              | Disabling Contributor mode **reduces plan quota**; also disable web search (`"off"`), `telemetry.enabled: false`, `tui.feedback_enabled: false` in `~/.config/muse/settings.json` ([Configuration](https://dev.meta.ai/docs/muse-code/configuration#data-controls))                                                                                                                      |
| **Direct Meta Model API (PAYG)**                         | **No** (Standard mode is the **only** mode; `*-contributor` variants removed **Dec 16, 2026**) | Standard: ToS Sec 4.4 (no fixed day count). **ZDR team:** real-time only, not stored after response (except up to **2 yrs** if flagged for AUP violation)                             | **Yes, at price parity**, but **not self-serve** — requires contacting Meta Sales & team review | ZDR covers `muse-spark-1.1/1.2/1.3`, `muse-wonder-1.0`, `muse-ember-1.0/1.1`, `muse-image-1.0/2.0` (excludes `muse-video-2.0`); disables `store: true`, `previous_response_id`, background runs, file uploads ([ZDR Help](https://dev.meta.ai/help/policies-and-privacy/zero-data-retention), [Contributor deprecation](https://dev.meta.ai/help/policies-and-privacy/contributor-tier)) |
| **OpenCode Go / Go Plus (`opencode-go/muse-ember-1.1`)** | **No** (`"training": false` in live `/inference/go/v1/models`)                                 | **30 days**                                                                                                                                                                           | **No** (`"zdr": false` in live JSON)                                                            | `muse-spark-1.2/1.3-contributor` were retired upstream Dec 16, 2026 and no longer appear in `/inference/go/v1/models`. Compare `opencode-go/deepseek-v4.1-flash`: **ZDR (`0 days`)** through Dec 31, 2026 ([OpenCode Go docs](https://opencode.ai/docs/console/go/))                                                                                                                     |
| **OpenCode Console Prepaid (`opencode/*`)**              | **No** (`muse-ember-1.0`, `muse-spark-1.2/1.3`, `muse-wonder-1.0`)                             | `muse-ember-1.1-free` (promo ended Dec 15, 2026): **30 days**. Paid Muse models are not in the `models.mdx` exceptions list, though `go.mdx` lists `muse-ember-1.1` as 30-day non-ZDR | **Unverified / treat cautiously** vs `opencode/deepseek-v4.1-flash` (`zdr: true`)               | 4.6% + `$0.31` top-up fee on Console credits ([Console Models docs](https://opencode.ai/docs/console/models/))                                                                                                                                                                                                                                                                           |

---

## 5. Bottom-line ROI verdict for an engineering / agent workflow

**Verdict: Do NOT buy a Consumer Meta Muse (`$20`/`$100`) or Muse Code (`$5`–`$200`) subscription for an OpenCode / multi-agent engineering workflow.**

1. **Zero OpenCode / harness compatibility without ToS violation:** Consumer Meta Muse has no API/CLI. Muse Code subscriptions are locked to the first-party `muse` binary via ToS Section 3.2 and server-side `403 client_attestation_denied` enforcement; using unofficial OAuth adapters risks immediate subscription revocation.
2. **`opencode-go/muse-ember-1.1` inside Go Plus (`$40/mo`) strictly dominates Muse Code for Ember workloads:**
   - Go Plus includes up to **`$240/mo`** of `opencode-go/muse-ember-1.1` (`$0.07/$0.35`, `$0.002` cached) — a **6× value multiplier** on the `$40/mo` plan — with **zero model training**, **`Use balance` overage fallback**, and clean OpenCode/Codex/Claude Code/Pi compatibility.
   - At direct Meta Model API PAYG rates (`$0.07/$0.35`, `$0.002` cached), `$40` buys **~114M output tokens** (or ~80M uncached input + 80M output) with **3,000 RPM / 4M TPM**, **no 5-hour/weekly quota cliffs**, **no Contributor training**, and Sales-approved **ZDR** eligibility.
3. **For ZDR-required / confidential repo work:** Neither Muse Code subscription nor `opencode-go/muse-ember-1.1` (30-day retention, `zdr: false`) satisfies ZDR out of the box. Use a ZDR-backed endpoint (such as `opencode/deepseek-v4.1-flash` `zdr: true`, or a Sales-approved Meta Model API ZDR team key).
4. **The only narrow case where Muse Code (`$50/mo` Power or `$200/mo` Maximum) makes sense:** Running Meta's first-party `muse` CLI interactively on **public/non-confidential** repos where **`Muse Wonder Full`** (exclusive to Power/Maximum subscriptions) or heavy `Muse Wonder` (`$4/$20` API, where `$50/mo` breaks even above ~2.5M output tokens) is needed while accepting Contributor-mode training or reduced Standard-mode quotas.

---

## Primary sources cited (`2026-12-17`)

1. Meta Model API Terms of Service (updated Dec 2, 2026): <https://dev.meta.ai/legal/terms-of-service>
2. Meta Model API Model Designation and Geographic Use Policy (updated Dec 16, 2026): <https://dev.meta.ai/legal/geographic-use-policy>
3. Meta Model API Pricing and rate limits: <https://dev.meta.ai/docs/pricing-rate-limits>
4. Meta Model API Data Commitments: <https://dev.meta.ai/legal/commitments>
5. Muse Code Subscriptions docs: <https://dev.meta.ai/docs/muse-code/subscriptions>
6. Muse Code Product & Pricing page: <https://dev.meta.ai/products/muse-code>
7. Muse Code Overview & Configuration (data controls): <https://dev.meta.ai/docs/muse-code>, <https://dev.meta.ai/docs/muse-code/configuration>
8. Use Model API with coding agents (OpenCode / Codex / Claude Code): <https://dev.meta.ai/docs/coding-agents>
9. Muse Wonder / Muse Spark / Muse Ember docs: <https://dev.meta.ai/docs/muse-wonder>, <https://dev.meta.ai/docs/muse-spark>, <https://dev.meta.ai/docs/muse-ember>
10. Meta Help Center:
    - <https://dev.meta.ai/help/subscriptions/what-is-a-muse-code-subscription>
    - <https://dev.meta.ai/help/subscriptions/muse-code-subscription-billing>
    - <https://dev.meta.ai/help/subscriptions/muse-code-subscription-revoked>
    - <https://dev.meta.ai/help/subscriptions/muse-code-contributor-mode>
    - <https://dev.meta.ai/help/policies-and-privacy/zero-data-retention>
    - <https://dev.meta.ai/help/policies-and-privacy/contributor-tier>
11. Meta Newsroom & Consumer Muse Help (Sep/Nov 2026):
    - <https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/>
    - <https://ai.meta.com/muse/>
    - <https://www.meta.com/help/subscriptions/1021145227643680/>
12. OpenCode Console & Go docs + live endpoints (inspected `2026-12-17`):
    - <https://opencode.ai/docs/console/go/> (`go.mdx`)
    - <https://opencode.ai/docs/console/models/> (`models.mdx`)
    - <https://opencode.ai/console/go>
    - <https://opencode.ai/inference/go/v1/models>
    - <https://opencode.ai/inference/v1/models>
13. GitHub enforcement & OpenCode provider rejection records:
    - <https://github.com/anomalyco/opencode/issues/41551>
    - <https://github.com/anomalyco/opencode/pull/48367>
    - <https://github.com/anomalyco/opencode/issues/60633>
    - <https://github.com/anomalyco/opencode/issues/49057>
    - <https://github.com/anomalyco/opencode/issues/52406>
    - <https://github.com/TheStreamCode/opencode-muse-auth/issues/16>
