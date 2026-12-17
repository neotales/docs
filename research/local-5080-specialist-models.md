---
title: Local RTX 5080 specialist models and Gradiated/grad evaluation
description: Primary-source evaluation of Gradiated/grad v0.5.0 (Experiment/Watch) vs Unsloth + TRL + llama.cpp GGUF/GBNF on 16 GB RTX 5080 (sm_120) for mechanical commit, SARIF, and intent-routing specialists.
visibility: public
tags: [research, local-models, fine-tuning, rtx-5080, grpo, unsloth, grad]
updated: 2026-12-16
status: published
authors: [neotales]
---

# Evaluation: `Gradiated/grad` & RTX 5080 (16 GB Blackwell `sm_120`) Small-Model Training ROI (`2026-12-16`)

Based on direct primary-source inspection of `Gradiated/grad`, `unslothai/unsloth`, `huggingface/trl`, `axolotl-ai-cloud/axolotl`, `hiyouga/LLaMA-Factory`, `ggml-org/llama.cpp`, and live HuggingFace Hub model metadata/configs as of **2026-12-16**.

---

## Executive verdict

- **Verdict on `Gradiated/grad` (`v0.5.0`, `MIT`):** **`Experiment / Watch` — NOT the right primary trainer for an RTX 5080 (16 GB) workstation today.**
  - `grad` is a clean, rapidly evolving **MIT** Rust + Python post-training orchestrator (`1,282` stars), with CUDA **13.2** (`sm_120`-compatible) wheels and Qwen3.5 `fla-core` support. However, its built-in PyTorch/PEFT stack lacks Unsloth's ~60–90% GRPO/LoRA VRAM optimizations (estimating **28 GiB** VRAM for `qwen3.5-4b`), restricts `--qlora` (`nf4`) strictly to `sft` + `lora` (`core/src/request.rs:232`), limits `GRPORecipe` to 8 static string validators (`validators.py`), and locks new runs down to a 6-model built-in catalog (`v0.3.0`).
- **Recommended RTX 5080 stack:** **Unsloth + TRL (`SFTTrainer` / `GRPOTrainer`) + `llama.cpp` (`Q4_K_M`/`Q8_0` GGUF + `json_schema`/GBNF grammar)** on CUDA `12.8+` / PyTorch `cu128+`.
- **Sweet-spot local models on 16 GB RTX 5080:**
  - **Tool calling / git / SARIF specialist (`4B`):** **`Qwen/Qwen3-4B-Instruct-2507`** (`Apache-2.0`, dense `Qwen3ForCausalLM`, `262K` ctx) or **`Qwen/Qwen3.5-4B`** (`Apache-2.0`, `262K` ctx, **BF16 LoRA ~10 GB** — avoid 4-bit QLoRA on Qwen3.5!).
  - **Fast edge classifier / intent router (`2B`–`E4B`):** **`google/gemma-4-E2B-it`** (`Apache-2.0`, `5.1B` total / **`2.3B` effective**, `128K` ctx), **`google/gemma-4-E4B-it`** (`8B` total / **`4.5B` effective**), or **`Qwen/Qwen3.5-2B`** (`~5–8 GB` BF16 LoRA); **`google/functiongemma-270m-it`** (`Gemma` license, ~550 MB) works for ultra-low-footprint CPU/edge dispatch _only_ after task-specific fine-tuning.

---

## 1. Primary-source inspection of `Gradiated/grad`

### 1.1 Repo metadata, stack & capabilities

| Property                                 | Directly Verified Reality (`2026-12-16`)                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | Primary Source                                                                             |
| :--------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------- |
| **Repo & activity**                      | Created `2026-11-26T23:13:51Z`; **`1,282` stars, `69` forks, `33` open issues**, latest push `2026-12-16T18:18:22Z`, latest release **`v0.5.0` (`2026-12-15T22:12:05Z`)**; built by **Gradiated** (PostHog ecosystem; native Langfuse/LangSmith/Braintrust/PostHog connectors)                                                                                                                                                                                                                                  | `Gradiated/grad` `README.md`                                                               |
| **License & languages**                  | **`MIT`** across the repo; **Rust workspace** (`cli`, `core`, `server/store`, `server/rust`, `server/trainer` wrapper, `auth/rust`, `sdks/rust`, `tests/harness`, MSRV `1.88`) + **Python `grad-trainer`** (`requires-python >= 3.11`) + Go/TS/Python SDKs                                                                                                                                                                                                                                                      | `LICENSE`, `Cargo.toml`, `server/trainer/pyproject.toml`                                   |
| **Trainer stack & Blackwell (`sm_120`)** | Pins **`torch==2.15.0`**, **`nvidia-cuda-runtime==13.2.86`**, **`triton==3.9.0`**, `transformers==5.23.0`, `peft==0.21.3`, `accelerate==1.15.0`, `bitsandbytes==0.51.0` (`qlora` extra), plus **`fla-core==0.6.0`** (Gated DeltaNet Triton kernels — README comments H100 `Qwen3.5-4B` SFT `3,459 -> 7,039 tok/s`). Isolated separate venv for `vllm==0.34.0` (`torch==2.14.0`) to avoid dependency conflict with `fla-core`/`transformers`. CUDA `13.2` natively supports Blackwell `sm_120`.                  | `pyproject.toml`, `requirements-gpu.txt`, `requirements-gpu.lock`, `requirements-vllm.txt` |
| **Execution modes**                      | 1. **`grad train --local` (`direct.py`)**: Zero-server CLI run via `uv` (`--device cuda:0`, `--qlora`, `--resume`, `--plan`, `--export`), writing `plan.json`, `metrics.jsonl`, and `artifact.grad.tar.gz`.<br>2. **`grad local` (`grad local up`)**: Spawns Rust API + auto-downloaded **PostgreSQL 17** + private **Valkey** + `mprocs` dashboard (`CHANGELOG.md`). Required for queued runs, web UI, and interactive `Trainer` sessions.<br>3. **Self-hosted K8s (Helm + Postgres + S3) / Gradiated Cloud**. | `README.md L276–L353`, `cli/src/direct.rs`, `CHANGELOG.md`                                 |
| **GGUF / Ollama export & local serving** | `grad artifacts export <bundle> --format peft_dir\|merged_hf\|gguf\|ollama [--quant q4_k_m]` merges LoRA and invokes **`convert_hf_to_gguf.py`** + **`llama-quantize`** (requires `llama.cpp` on `PATH`). `grad serve <bundle>` starts a loopback `/v1/chat/completions` HF dev server (max `1024` tokens in `exporter.py`, `512`/`64` defaults noted in `README.md`).                                                                                                                                          | `exporter.py L80–L205`, `README.md L301–L308`                                              |

### 1.2 Critical gaps & quirks found in `grad` source code

1. **Too heavy for 16 GB RTX 5080 above ~2B (`core/data/catalog.json`):**
   - `grad`'s planner hardcodes minimum GPU VRAM estimates without Unsloth's kernel optimizations: **`qwen/qwen3.5-0.8b` = `12` GB**, **`qwen/qwen3.5-2b` = `16` GB**, **`qwen/qwen3.5-4b` = `28` GB**, **`qwen/qwen3.5-9b` = `40` GB**, **`gradiated/linden-1` = `78` GB** (`grad train --local` emits a warning when GPU VRAM is below `min_gpu_memory_gb`).
   - In `sft.py`, linear-attention models (`Qwen3.5` Gated DeltaNet) cannot use varlen flash-attention packing and fall back to **one padded example per row**, increasing activation memory.
2. **`--qlora` (`nf4`) hard-gated to SFT-only & adapter-only export (`core/src/request.rs L228–L244`):**
   - Validation explicitly rejects `nf4` unless `kind == "sft" && adapter.kind == "lora"` — **you cannot run QLoRA on `grpo`, `dpo`, `distill`, `router`, or `decision` recipes**.
   - It also rejects `merge_on_export = true` during NF4 runs (`"NF4 training requires adapter-only export"`), forcing a separate full-precision reload step on export.
3. **`GRPORecipe` only supports 8 built-in string validators (`server/trainer/grad_trainer/validators.py`):**
   - `GRPORecipe` (`grpo.py`) runs `LoraEngine.sample` + Schulman k3 KL (`weights="initial"`) + PPO/DAPO/Dr. GRPO clipping, **but `validators.py` accepts only:** `exact_match`, `contains`, `math_equivalence`, `final_number`, `choice`, `json`, `non_empty`, `regex`.
   - You **cannot** pass custom Python/Rust/JS evaluators (e.g., commit-message lint, SARIF alert verifier, `cargo check`) into `GRPORecipe`. Running custom verifiable RL in `grad` requires running the full `grad local` stack (Postgres + Valkey + Rust server) and driving the interactive **`Trainer` SDK (`forward_backward`, `optim_step`, `sample`)** like `examples/rl_tools_calculator.py`.
4. **Catalog reduction (`v0.3.0` `#123`) & gated decision backbone:**
   - `BUILTIN_MODELS` (`models.py L136–L160`) offers only 6 models for new runs: `qwen3.5-{0.8b,2b,4b,9b}`, `qwen3.8-27b`, and **`gradiated/linden-1`** (which is HF-gated and requires an `HF_TOKEN` with access for `DecisionModelRecipe`). `Qwen3-{0.6B..32B}` and `Gemma-4-{E2B,E4B,12B}` were moved to `LEGACY_MODELS` (`not offered for new runs` unless self-hosted via `GRAD_EXTRA_MODELS_JSON` + `GRAD_MODEL_PATHS`).
5. **High beta churn & Qwen3.5 cold-compile issues:**
   - Only ~20 days old (`2026-11-26`), `README.md` still labels `DPO`/`GRPO`/`Distill` _"coming soon"_ despite implementations in `recipes/`, and open issues `#211`/`#212` track Qwen3.5 Triton/GPU kernel compile delays while `#203` tracks duplicate weight loads in vLLM sampling sessions.

---

## 2. RTX 5080 (16 GB VRAM, Blackwell `sm_120`) small-model training & stack (`2026-12-16`)

### 2.1 Blackwell `sm_120` hardware & dependency baseline

- **RTX 5080 specs:** **16 GB GDDR7** (~**960 GB/s** bandwidth — key driver of single-batch decoding speed), native FP4/FP8/BF16 Tensor Cores, compute capability **`sm_120` (`compute_120a`)**.
- **Non-negotiable toolchain gate:** PyTorch wheels built for `<= CUDA 12.6` fail with _"no kernel image is available"_. Require **CUDA `12.8+`** (or `13.x`), **PyTorch `2.7+` (`cu128`+)** (`torch.cuda.get_arch_list()` must include `sm_120`), **`triton >= 3.3.1`**, and **`bitsandbytes >= 0.45.2`** (or `0.48+`/`0.51` for native CUDA 12.8 runtime support). Note that `xformers` may require building from source with `TORCH_CUDA_ARCH_LIST="12.0"` if pip wheels lack `sm_120` (or use `sdpa`/Unsloth Triton kernels).
- **Observed single-stream inference throughput on RTX 5080 (third-party benchmarks):** ~**130–145 tok/s** (`Q4_K_M`) / **~150 tok/s** (`FP8`, **~1,100–1,250 tok/s** batched in vLLM) for 7B–8B models — `1.7B–4B` models run even faster for interactive commit/SARIF/routing loops due to lower per-token memory reads.

### 2.2 Top verified small open-weight candidate models (`2026-12-16` live HF Hub)

| Model (Exact HF ID)                        | Params & Architecture                                                                                                                 |    Context     | License                                   | Tool-Calling & Fine-Tuning Notes on 16 GB RTX 5080                                                                                                                                                                                              |
| :----------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------ | :------------: | :---------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`Qwen/Qwen3.5-4B`**                      | `4B` (`qwen3_5_text` Gated DeltaNet 3:1 hybrid + vision)                                                                              |     `262K`     | `Apache-2.0`                              | Native `<tool_call>` template (`enable_thinking=False` for strict JSON). **Unsloth warns AGAINST 4-bit QLoRA on Qwen3.5** (quantization degradation); **BF16 LoRA takes ~10 GB**, fitting cleanly on 5080. Needs `fla-core` or Unsloth kernels. |
| **`Qwen/Qwen3-4B-Instruct-2507`**          | `4B` dense GQA (`Qwen3ForCausalLM`)                                                                                                   |     `262K`     | `Apache-2.0`                              | `16.7M` HF downloads; mature dense transformer (no linear-attention packing quirks), works reliably with **both BF16 LoRA and 4-bit QLoRA + GRPO** on 16 GB.                                                                                    |
| **`google/gemma-4-E4B-it`** / **`E2B-it`** | **`E4B`**: `8B` total / **`4.5B` effective**; **`E2B`**: `5.1B` total / **`2.3B` effective** (Per-Layer Embeddings; text+image+audio) |     `128K`     | **`Apache-2.0`** _(no Gemma-custom gate)_ | Built-in function calling & system prompts; Unsloth supports `Gemma 4 E2B/E4B` LoRA in **~8–10 GB** and third-party lab benchmarks report lower reasoning latency vs Qwen3.5-4B (while Qwen3.5-4B edges ahead on complex multi-step reasoning). |
| **`Qwen/Qwen3.5-2B`** / **`Qwen3-1.7B`**   | `2B` hybrid (`Qwen3.5`) / `1.7B` dense (`Qwen3`)                                                                                      | `262K` / `40K` | `Apache-2.0`                              | Best high-throughput local specialist sizes: `Qwen3.5-2B` BF16 LoRA uses **~5–8 GB**; leaves abundant VRAM headroom for multi-rollout **GRPO** inside 16 GB.                                                                                    |
| **`microsoft/Phi-4-mini-instruct`**        | `3.8B` dense (`Phi3ForCausalLM`)                                                                                                      |     `131K`     | **`MIT`**                                 | Built-in function calling + strong math/code; solid MIT-licensed fallback alongside Qwen3/Gemma 4.                                                                                                                                              |
| **`Qwen/Qwen3.5-0.8B`** / **`Qwen3-0.6B`** | `0.8B` hybrid / `0.6B` dense                                                                                                          | `262K` / `40K` | `Apache-2.0`                              | ~3–5 GB BF16 LoRA; fast for narrow binary/routing classifiers, weaker on messy git diffs.                                                                                                                                                       |
| **`google/functiongemma-270m-it`**         | `270M` text-only (Gemma 3 arch)                                                                                                       |      Edge      | `Gemma` _(gated)_                         | ~550 MB unquantized RAM; weak zero-shot (`~10–39%` multi-turn), jumps to **`~90–97%`** after LoRA tuning on narrow fixed schemas — strong CPU/edge router candidate if GBNF + fine-tuning is used.                                              |

### 2.3 Realistic 16 GB RTX 5080 VRAM feasibility by model tier (Unsloth vs standard)

| Tier                                                           |               BF16 LoRA SFT (Unsloth)               |         4-bit QLoRA SFT (Unsloth)         | GRPO / RLVR on 16 GB (`num_generations=4–8`)                                                                              | Verdict on RTX 5080 (16 GB)                                                               |
| :------------------------------------------------------------- | :-------------------------------------------------: | :---------------------------------------: | :------------------------------------------------------------------------------------------------------------------------ | :---------------------------------------------------------------------------------------- |
| **`0.6B–0.8B` / `270M`**                                       |                     **~3–5 GB**                     |      N/A _(skip 4-bit on `Qwen3.5`)_      | **Trivial (`<6 GB`)**; high `group_size`, fast iterations                                                                 | Best for ultra-cheap routers / Edge CPU, **not** nuanced diff/SARIF synthesis             |
| **`1.7B–2.3B` (`Qwen3-1.7B`, `Qwen3.5-2B`, `Gemma-4-E2B`)**    |                     **~5–8 GB**                     |         ~3–4 GB _(dense `Qwen3`)_         | **Easy (`~5–8 GB`)** — fits GRPO + reward harness cleanly                                                                 | **Best GRPO experimentation tier** and fastest edge/laptop deployable                     |
| **`3.8B–4.5B` (`Qwen3-4B-2507`, `Qwen3.5-4B`, `Gemma-4-E4B`)** |                    **~8–10 GB**                     | **~3.5–5 GB** _(skip 4-bit on `Qwen3.5`)_ | **Fits tightly with Unsloth (~70–90% VRAM savings)** (`batch=1`, `num_generations=4`, short completions `<=512–1024` tok) | **Overall quality/VRAM/speed sweet spot** for SFT + deterministic GRPO + `Q4_K_M` serving |
| **`7B–9B` (`Qwen3-8B`, `Qwen3.5-9B`)**                         | `Qwen3.5-9B`: **~22 GB** _(OOM / requires offload)_ |        `7B–8B` dense: **~5–6 GB**         | **Tight / OOM on 16 GB** for long-context GRPO without CPU offload (`24–80 GB` tier in Unsloth docs)                      | Good **SFT QLoRA** (`Qwen3-8B`) or **Q4_K_M/FP8 inference**, poor fit for fast local GRPO |

### 2.4 Trainer framework comparison (`2026-12-16`)

| Framework                                 | Version / License / Stars                    | Blackwell (`sm_120`) Readiness                                                                       | GRPO / RLVR Flexibility                                                                                              | 16 GB Memory Efficiency                                                        | GGUF Export (`llama.cpp`)                                                       |
| :---------------------------------------- | :------------------------------------------- | :--------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------- | :------------------------------------------------------------------------------ |
| **`Unsloth` (`unslothai/unsloth`)**       | `v0.1.935-beta`, `Apache-2.0`, `84.3k stars` | **Explicit RTX 50 / Blackwell guide** (`cu128`, `triton>=3.3.1`, source `xformers` recipe)           | **Full custom Python reward functions** via `GRPOTrainer` + GSPO                                                     | **Best-in-class** (~50–90% less VRAM; enables 4B BF16 LoRA + GRPO in 16 GB)    | **Native 1-call `save_pretrained_gguf`** (`q4_k_m`, `q5_k_m`, `iq2_xxs`)        |
| **`HuggingFace TRL` (`huggingface/trl`)** | `v1.20.0`, `Apache-2.0`, `20.0k stars`       | Good with `torch>=2.7 cu128` + `bnb>=0.45.2`                                                         | **Canonical `GRPOTrainer` + custom Python reward hooks**, `vllm_mode="colocate"`                                     | Baseline PyTorch/PEFT (much higher VRAM than Unsloth without custom chunking)  | Manual (`peft` merge + `llama.cpp` `convert_hf_to_gguf.py`)                     |
| **`Gradiated/grad`**                      | `v0.5.0`, `MIT`, `1.3k stars`                | **`torch==2.15.0` + `CUDA 13.2` + `fla-core 0.6.0`** (ready, though `#211`/`#212` cold-compile open) | `GRPORecipe` capped at **8 built-in validators**; custom rewards require full Postgres+Valkey server + `Trainer` SDK | Poor on 16 GB (`catalog.json` requires 28 GB for `qwen3.5-4b`; `nf4` SFT-only) | Built-in CLI export, but still requires external `llama.cpp` binaries on `PATH` |
| **`Axolotl`**                             | `v0.22.0`, `Apache-2.0`, `12.8k stars`       | `torch>=2.13,<2.16` + `cut-cross-entropy` + `bnb 0.50.2`                                             | YAML-driven `trl==1.19.0` integration                                                                                | Good (`cut-cross-entropy`, QLoRA, sequence packing)                            | Manual post-merge conversion                                                    |
| **`LLaMA-Factory`**                       | `v0.9.5`, `Apache-2.0`, `76.6k stars`        | Compatible with `cu128` PyTorch + `unsloth` backend option                                           | Config/WebUI oriented; less ergonomic for custom multi-tool Rust/CLI RLVR loops                                      | Good when paired with Unsloth backend                                          | Manual export via `llama.cpp`                                                   |

---

## 3. Practical task split and training pipeline

### 3.1 Three-way task split (never train a model where 30 lines of code wins)

1. **Bucket 1 — Keep strictly deterministic (`0` GPU, `<10 ms`, `100%` accurate):**
   - Frontmatter/schema validation, `fmt` + `clippy` + `test` gates, CI polling helpers, SARIF 2.1.0 / `trivy` / `nuclei` JSON parsing & deduplication, regex/alias fast-paths, commit-prefix/ticket linting, and secret redaction.
2. **Bucket 2 — High-ROI RTX 5080 specialist (`1.7B–4B` SFT + GRPO + `llama.cpp` `json_schema` / GBNF):**
   - **Diff -> commit subject + scope ([`git.md`](../standards/git.md)):** Frontier models waste spend and often drift into listing filenames; a **GRPO-tuned `Qwen3.5-4B` / `Qwen3-4B-Instruct-2507`** trained on clean `git log` + penalized deterministically by commit-convention rewards (valid prefix `feat|fix|docs|chore|wip|refactor|test|build|perf`, scope on multi-area repos, action-not-files wording, **zero** invented ticket refs) runs locally at negligible marginal cost.
   - **SARIF / CodeQL alert triage & routing:** Given deterministic extracted SARIF fields + a bounded window of surrounding AST/function context, emit constrained JSON (`{ classification: "true_positive" | "likely_fp" | "needs_reviewer", rationale_code, confidence, target_role }`) under `llama.cpp` `response_format: json_schema`.
   - **Strict tool-call emission & fallback intent routing:** After deterministic regex misses an ambiguous voice/text utterance, run fine-tuned **`Gemma-4-E2B-it`** / **`Qwen3.5-2B`** (or tuned **`FunctionGemma-270M`** on constrained edge) with `llama.cpp` GBNF/`json_schema` constraining `{ "intent": "none" | "<registered>", "slots": {...} }`, then validate fail-closed via deterministic JSON schema and authorization rules (never letting the LLM authorize privileged actions).
   - **Local read-only session digesting & metadata drafts:** Turn redacted diffs/notes into candidate `tags` + `description` drafts for human/validator review.
3. **Bucket 3 — Do NOT offload to `1.7B–4B` models (keep on frontier / reasoning models):**
   - Multi-file taint / auth-bypass fixes, cross-crate concurrency root-cause debugging, adversarial threat modeling, and novel architecture/design specs.

### 3.2 Concrete, secret-safe data -> training -> deployment pipeline

```text
[Verified Git / SARIF / Redacted Session Logs]  (extract + redact BEFORE disk digest)
   ├── Filter ONLY gate-passed trajectories (green CI / reviewed commits)
   ├── Hard reject any snippet matching gitleaks / secret prefixes / internal IPs/hostnames
   └── Build split-by-repo train/val JSONL (held-out repos prevent memorization leakage!)
          │
          ▼  Step 1: Cold-Start SFT on RTX 5080 (Unsloth, Qwen3-4B-2507 or Qwen3.5-4B BF16 LoRA)
   Learn exact tool syntax, commit formatting, & JSON field schemas
          │
          ▼  Step 2: GRPO / RLVR (Unsloth GRPOTrainer, custom deterministic Python reward validators)
   Reward = valid JSON schema + commit-lint + non-hallucinated symbol/file check + pass/fail check
          │
          ▼  Step 3: Export + Provenance Gate + Grammar-Constrained Local Serving
   `model.save_pretrained_gguf` (`q4_k_m` or `q5_k_m`, or `q8_0` via `llama-quantize`)
   Record SHA-256 + base commit + dataset hash (`NIST SP 800-218A` per `cryptography-and-compliance.md`)
   Serve via `llama.cpp` (`llama-server --port ...`) or Ollama with `response_format: json_schema` / `--grammar`
```

**Three critical pipeline safeguards:**

1. **Never train on unverified or raw harness transcripts:** Raw agent transcripts contain tool failures, broken edits, secrets/tokens, and private paths. Run deterministic redaction + secret scanning (`gitleaks`) **first**, and restrict positive SFT targets strictly to runs verified green by CI or code review.
2. **Hold out whole repositories in evaluation:** Never split randomly by commit — split by repo/project so evals test true generalization rather than memorizing file paths.
3. **Verify GGUF provenance (`NIST SP 800-218A`):** Store SHA-256 hashes of exported `.gguf` artifacts alongside training manifest hashes before deploying to edge devices or local `llama-server` instances ([`cryptography-and-compliance.md`](../standards/cryptography-and-compliance.md#nist-ai-and-agent-identity-milestones)).
