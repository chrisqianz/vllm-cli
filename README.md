# vLLM CLI

[![CI](https://github.com/Chen-zexi/vllm-cli/actions/workflows/ci.yml/badge.svg)](https://github.com/Chen-zexi/vllm-cli/actions/workflows/ci.yml)
[![Release](https://github.com/Chen-zexi/vllm-cli/actions/workflows/python-publish.yml/badge.svg)](https://github.com/Chen-zexi/vllm-cli/actions/workflows/python-publish.yml)
[![PyPI version](https://badge.fury.io/py/vllm-cli.svg)](https://badge.fury.io/py/vllm-cli)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![PyPI Downloads](https://static.pepy.tech/badge/vllm-cli)](https://pepy.tech/projects/vllm-cli)

A command-line interface tool for serving Large Language Models using vLLM. Provides both interactive and command-line modes with features for configuration profiles, model management, and server monitoring.

![vLLM CLI Welcome Screen](asset/welcome-screen.png)
*Interactive terminal interface with GPU status and system overview*<br>
*Tip: You can customize the GPU stats bar in settings*

## Features

- **🎯 Interactive Mode** - Rich terminal interface with menu-driven navigation
- **⚡ Command-Line Mode** - Direct CLI commands for automation and scripting
- **🤖 Model Management** - Automatic discovery of local models with HuggingFace and Ollama support
- **🔧 Configuration Profiles** - Pre-configured and custom server profiles for different use cases
- **📊 Server Monitoring** - Real-time monitoring of active vLLM servers
- **🖥️ System Information** - GPU, memory, and CUDA compatibility checking
- **📝 Advanced Configuration** - Full control over vLLM parameters with validation
- **🔄 CLI Argument Sync** - Automatic synchronization with vLLM source code
- **📦 Official Recipes** - Import optimized profiles from vLLM community
- **📋 One-Click Import** - Parse raw `vllm serve` commands into profiles instantly

**Quick Links:** [📖 Docs](#documentation) | [🚀 Quick Start](#quick-start) | [📸 Screenshots](docs/screenshots.md) | [📘 Usage Guide](docs/usage-guide.md) | [❓ Troubleshooting](docs/troubleshooting.md) | [🗺️ Roadmap](docs/roadmap.md)

## What's New in v0.13.0.1

### 🔧 Schema fix

- `--linear-backend` no longer offers `exllama` — vLLM 0.36.0 removed it (Humming now replaces `gptq_gemm` / `ExllamaLinearKernel`, #73517). Choices now match the upstream `LinearBackend` Literal exactly.

## What's New in v0.13.0.0

### 🚀 vLLM 0.36.0 Full Support

- **7 new CLI arguments**: `--all2all-timeout-seconds`, `--enable-prefill-hold` + `--prefill-hold-ttft-weight` / `--prefill-hold-max-wait`, `--mm-encoder-fp8-scale-save-every-wrap`, `--release-weight-page-cache`, `--model-share-config` (Fast Start, weight sharing between live engines)
- **Parser registries**: `ergo` and `qwen4` added to both `--tool-call-parser` and `--reasoning-parser`
- **Offload arguments un-deprecated**: `--offload-backend`, `--offload-group-size`, `--offload-num-in-group`, `--offload-prefetch-step`, `--kv-offloading-size` and `--kv-offloading-backend` were wrongly still flagged as removed in v0.22.0 — they are live again, and `--offload-backend` now offers `auto`.
- Schema **v2.13.0: 372 arguments** (7 new), 64 tool parsers, 47 reasoning parsers. No CLI removals in v0.36.0.

## What's New in v0.12.0.3

### 🩹 Double-quoted `import` commands with JSON now work too

- **The last quoting hole in `vllm-cli import` is closed**: wrapping the whole command in double quotes (`vllm-cli import "vllm serve model --speculative-config {\"method\":…}"`) let bash strip the JSON's inner quotes before the importer saw it, storing fragments like `{method:dspark}` or `"{"`. The importer now re-joins values split by the shell and re-quotes shell-stripped JSON, and server startup repairs profiles created by earlier versions, so they launch without re-importing.
- Prefer the quoting-safe heredoc for copy-pasted commands: `vllm-cli import --stdin --name X <<'EOF' … EOF`.

## What's New in v0.12.0.2

### 🩹 Quoted JSON arguments no longer break server startup

- **`Value '{"method":"dspark",...}' cannot be converted to <function loads>` is fixed**: profiles whose JSON arguments (`--speculative-config`, `--kv-transfer-config`, `--compilation-config`, `--hf-overrides`, …) had been pasted or hand-edited with an extra layer of quotes (`'{...}'`) were forwarded to vLLM verbatim and rejected by its `json.loads` parser. `build_cli_args` now repairs JSON-looking values (strips one layer of stray quotes, re-serializes) for both profile launches and multi-model proxy launches.
- Non-JSON strings are still passed through untouched, and genuinely malformed JSON is left to vLLM so its error stays authoritative.

## What's New in v0.12.0.1

### 🩹 Import now survives JSON values

- **`vllm-cli import` fixed for `--speculative-config '{...}'` style commands**: the tokenizer was double-unquoting, so embedded JSON lost its quotes and landed in the profile as a corrupted string instead of a real config dict. Values now keep their quoting until parsed (`posix=False` + explicit unquote), covering `--speculative-config`, `--kv-transfer-config`, `--compilation-config`, …
- **`--stdin` actually works**: the help text advertised `echo '…' | vllm-cli import --stdin`, but the flag was never wired up. Piping is now the safest way to import commands containing quotes:

```bash
vllm-cli import --stdin --name Inkling-2-Mini <<'EOF'
vllm serve /home/models/Inkling-2-Mini \
  --reasoning-parser inkling \
  --speculative-config '{"method":"dspark","num_speculative_tokens":7,"draft_sample_method":"probabilistic"}'
EOF
```

## What's New in v0.12.0.0

### 🚀 vLLM 0.35.0 Full Support

**Major version bump** from vLLM 0.34.0 support to vLLM 0.35.0 (1,709 commits from 571 contributors, 193 new).

**vLLM 0.35 Highlights:**
- **New flagship models** — Kimi K3.1 Pro fully servable on Blackwell and MI355X (specialized decode, DCP, P/D disaggregation, GQA DSpark drafts); Tencent HY4 / HY4 Flash with DFly speculative decoding; Thinking Machines Inkling 2 Small (594B-A17B, 1M context); NVIDIA Nemotron Shortcut; Liquid AI LFM3-Omni; MiniCPM5-15B-A2.5B
- **Python 3.14, CUDA 13.2.1, ROCm 10.1** — all release Docker images move from Python 3.12 to 3.14; default CUDA build is now 13.2.1 with FlashInfer 0.7.6.post1; ROCm images upgrade to 10.1 with AITER v0.1.30.post2 and MORI v1.2.4
- **Faster decode** — GLM-5.3-Flash `latency_specialized` on by default on GB300 (+27.0% E2E throughput); DeepSeek-V4.1-Flash TP8 `--monokernel` on gfx942 (2.16× decode step at c=1 on 8× MI300X); copy-engine zero-SM PP transport now default over NVLink
- **Speculative decoding** — DSpine parallel depth-configurable speculation (#67094), anchor-first DFlash/DFlash2 (`sample_from_anchor`), `prefill_context_kv_only` for P/D prefillers, Tencent HY `dfly` method
- **LoRA** — `--max-expert-lora-rank` for separate MoE expert slot ranks (#70286), embedding / `lm_head` adapters, `--lora-split-k-reduction kernel` for batch invariance
- **Security hardening** — 24 PRs: int64 pointer widening in CUDA kernels (#53131), `--root-path` auth bypass fix (#52794), FFmpeg CVE fixes via `PyNvVideoCodec >= 2.2.4`, pre-`torch.load` zip bomb checks (#67316)

**New args** (13): `--async-scheduling-depth`, `--dbo-schedule`, `--pp-microbatch-min-tokens`, `--max-async-kv-loads-per-step`, `--data-parallel-coordinator-startup-timeout-seconds`, `--ec-events-config`, `--encoder-cache-size`, `--mm-shm-cache-buffer-name`, `--masked-token-ids`, `--mamba-prefill-backend`, `--max-expert-lora-rank`, `--enable-lora-embedding-modules`, `--lora-split-k-reduction`

**Breaking**: Mamba1 models removed (`MambaForCausalLM`, `FalconMambaForCausalLM`, `JambaForCausalLM`, the `MAMBA1` attention backend, and the Jamba tool parser) so `--tool-call-parser jamba` no longer works (#68177); the `lm-format-enforcer` structured-outputs backend is removed (#69564); `--mamba-cache-mode`, `--log-config-file` and `--disable-cascade-attn` are gone from the CLI; legacy `grpc_server` / `api_server` / `run_batch` entrypoints are deprecated (removal in v0.37.0) and the `torchao` quantization backend is deprecated; Docker images move to Python 3.14.

**Schema v2.12.0:** 365 arguments (13 new), 61 tool parsers (`jamba` removed), 44 reasoning parsers; `--spec-method` gains `dfly` + `nemotron_shortcut_mtp`, `--kv-cache-dtype` gains `mxfp4_mla`, `--moe-backend` gains `aiter_triton_mxfp8_mxfp8` + `rdna3_int4_int8`, `--all2all-backend` gains `mooncake_ep` + `alltoall_batched` + `auto`, `--tokenizer-mode` swaps `glm5_next` → `hy_v4`, `--sparse-indexer-topk-backend` gains `flashinfer_gvr2`

## What's New in v0.11.0.0

### 🚀 vLLM 0.34.0 Full Support

**Major version bump** from vLLM 0.33.0 support to vLLM 0.34.0 (1,061 commits from 412 contributors, 120 new).

**vLLM 0.34 Highlights:**
- **Extensible KV cache, on by default** — the KV cache is sized from memory actually free after warmup, so most models get a bigger cache (MiniMax-M3 on H200: 433k → 672k tokens); in most cases you should now **remove `gpu_memory_utilization`** from your profiles
- **Model Runner V1 is gone** — MRV2 is the only GPU runner (`VLLM_USE_V2_MODEL_RUNNER=0` now fails at startup); suffix decoding and dual-batch overlap moved onto MRV2
- **Big speedups on Blackwell and MI355X** — up to 1.95× decode (Step5 on GB200), 1.6× throughput (GLM-5.3-Flash), 1.24–1.40× faster long-prompt TTFT; breakable CUDA graphs cut decode ITL 3–8.8% on Qwen3.5
- **Checkpoint/restore** — CRIU + `cuda-checkpoint` via `/checkpoint/prepare|status|restore` in both frontends; `--checkpoint-prepare-on-startup` pre-arms the allocator (requires `--enable-sleep-mode`)
- **ROCm consolidation** — images/wheels are ROCm 10.0 only; MoRI EPv2 via `--all2all-backend mori`; HIP GDN prefill backend for gfx1151; TRITON_ATTN default on RDNA3/4
- **10 new models** — Mistral Large 4 (1T/52B, FP8+NVFP4), MiniMax-M3.1-Flash, Nemotron-3.5-Transcribe, and more

**New args**: `--cache-aware-admission-window`, `--cache-aware-admission-threshold`, `--max-num-inflight-kv-loads`, `--checkpoint-prepare-on-startup`, `--enable-extensible-kv-cache`, `--shuffle-safetensors-files`

**Breaking**: default `--block-size` is now 64 (pass `--block-size 16` to keep old behavior); Model Runner V1 removed along with the legacy logits-processor API and the `custom_class` speculative method; ROCm 7.2 artifacts dropped; `huggingface_hub >= 2.0.0` required; extensible KV cache can raise TPOT 6–18% on some H200 models at concurrency 128 (opt out with `--no-enable-extensible-kv-cache`).

**Schema v2.11.0:** 352 arguments (6 new), 62 tool parsers (+granite_toolcall_parser, ripple, zaya, zaya_xml; musespark1x → musespark), 44 reasoning parsers (+ripple, zaya); `--all2all-backend` gains `mori`, `--gdn-prefill-backend` gains `hip`, `--tokenizer-mode` gains `glm5_next`

## What's New in v0.10.0.0

### 🚀 vLLM 0.33.0 Full Support

**Major version bump** from vLLM 0.32.0 support to vLLM 0.33.0 (927 commits from 389 contributors, 122 new).

**vLLM 0.33 Highlights:**
- **Faster speculative decoding** — XPress refiner for DFlash/DSpark block-diffusion drafters; opt-in FLy lossy verification (+1.04–1.31× decode on MI355X/B300); drafts no longer reserve token-budget slots (DeepSeek-V4.1-Flash + DSpark: 1373 → 3390 output tok/s on GB300); quantized draft `lm_head` (+18% decode at concurrency 1)
- **ROCm MonoKernel decode** — `--monokernel` runs eligible decode layers in one persistent kernel: 2.32× P50 interactivity for DeepSeek-V4.1-Flash on MI300X/MI325X, −16.6% TPOT for MiniMax-M3-MXFP4 on MI355X; ROCm 10.0 is the default image
- **New parsers** — `beam`, `muse`/`musespark1x`, `step5` for Reflection Beam-1.0, Muse Spark Open and Step-5 Preview, in both tool and reasoning flavors
- **Operability** — engine/worker watchdog (`--watchdog-config`) dumps stack traces of stuck processes; concurrent worker startup saves ~50 s at TP8; shared Triton JIT pool speeds cold warmup 9–28%
- **Pluggable sleep mode** — `--sleep-mode-backend` swaps the default `cumem` allocator for plugin-registered CUDA checkpoint / CRIU backends
- **Reasoning-effort compatibility** — `--reasoning-effort-map` rewrites efforts the chat template doesn't recognize instead of silently falling back
- **Platform** — PyTorch 2.14.0 + Triton 3.8.0; CUDA 12.9 wheels dropped (CUDA 13.0 only); new AWS EFA image; `vllm/vllm` image alias

**New args**: `--monokernel`, `--sleep-mode-backend`, `--watchdog-config`, `--reasoning-effort-map`

**Breaking**: Medusa and the MLP speculator removed; legacy Ray compiled-graph executor removed; `--mamba-cache-mode` now a no-op; requests during paused generation return HTTP 503; NIXL connector needs NIXL ≥ 1.5; `--ir-op-priority` deprecated.

**Schema v2.10.0:** 346 arguments (4 new), 58 tool parsers (+beam, muse, musespark1x, step5), 42 reasoning parsers (+same); `--kv-cache-dtype` gains 3 `octave_*` (ROCM_OCTAVE) and drops 4 `turboquant_*`

## What's New in v0.9.0.0

### 🚀 vLLM 0.32.0 Full Support

**Major version bump** from vLLM 0.31.0 support to vLLM 0.32.0 (814 commits from 363 contributors, 121 new).

**vLLM 0.32 Highlights:**
- **Generic `hf` parsers** — `--tool-call-parser hf` / `--reasoning-parser hf` read the checkpoint's `response_template`, so conforming checkpoints need no model-specific parser; works in both the Python and Rust frontends
- **Structured decisions** — new `POST /v1/systemone` endpoint answers `choice` / `noul` / `score` questions over a structured state, served by default
- **Low-precision KV everywhere** — NVFP4 KV now runs on SM8x, SM90 and SM12x; GLM-5.x defaults to FP8 KV on SM100; ROCm gains 4-bit `ultraquant_4bit` (~2× FP8 density)
- **Sleep mode gets deeper** — releases workspace scratch (up to 4.5 GiB) and KV-init state (~4.6 GiB) per GPU; new `--sleep-mode-offload-cudagraph` pages CUDA graphs out to CPU
- **Faster startup** — `vllm download-kernels`, `vllm preload --preload-autotune`, and a shared-memory tensor arena for large multimodal tensors
- **Security hardening** — CORS no longer defaults to `*` (set `--allowed-origins`), three GHSA fixes, raster-only untrusted image formats, HMAC-signed shared-memory handles

**New args**: `--custom-histogram-buckets`, `--enable-hc-sp`, `--enable-shm-tensor-arena`, `--sleep-mode-offload-cudagraph`

**Breaking**: Python 3.10 dropped upstream (vLLM now needs 3.11–3.14); `--mamba-cache-mode all` now fails validation; cascade attention removed (`--disable-cascade-attn` only warns); default CORS origins restricted; `transformers>=5.16.1,<5.20.0` and `tokenizers>=0.23.2` required.

**Schema v2.9.0:** 342 arguments (4 new), 54 tool parsers (+hf, plamo3, qwen3_json), 38 reasoning parsers (+hf, minicpmv, plamo3)

## What's New in v0.8.0.0

### 🚀 vLLM 0.31.0 Full Support

**Major version bump** from vLLM 0.30.0 support to vLLM 0.31.0 (717 commits from 307 contributors).

**vLLM 0.31 Highlights:**
- **DeepSeek-V4.1-Flash performance** — FlashMLA mega attention with NVFP4 compressed KV (SM100 default), Mega-Gate kernels, fused TP all-reduce + MoE finalize
- **Fast restarts** — `vllm preload` weight-cache daemon keeps post-quantized weights GPU-resident; experimental CRIU engine snapshots via `vllm snapshot`
- **Speculative decoding on Model Runner V2** — draft models, custom logits processors, LiLiCorr drafter, DSpark adaptive verification
- **Large-scale serving** — MoonEP all2all (`--all2all-backend moonep`), PCP+DP, sharding-aware NCCL weight transfer for RL rollouts
- **Scheduling controls** — `--max-num-active-seqs` admission cap, adaptive long-prefill threshold
- **Granite 4.2 thinking parser** (`granite_thinking_parser`) and per-request `release_kv_cache_memory()` API

**New args**: `--max-num-active-seqs`, `--long-prefill-token-threshold-adaptive`, `--swa-bounded-replay`, `--enable-mamba-shared-prefix-checkpoint`, `--sleep-preserve-parameter-names`, `--aux-output-config`, `--max-lora-cls-labels`, `--logging-config`, `--log-level`

**Breaking**: `--enable-mamba-fine-grained-prefix-cache` renamed to `--enable-mamba-shared-prefix-checkpoint`; per-request multimodal kwargs now gated behind `--trust-request-mm-kwargs`; `tokenizer_mode="slow"` removed.

**Schema v2.8.0:** 338 arguments (9 new), 51 tool parsers (+deepseek_v41, k2_horizon), 35 reasoning parsers (+deepseek_v41, k2_horizon, granite_thinking_parser)

## What's New in v0.7.0.1

### 🩹 Two localization gaps from field testing

- Menu **Back** options now render `← 返回` in Chinese (was hard-coded `← Back`).
- **Model Management submenu** is now in Chinese — its options used legacy translation keys that never existed in the language files; a new repo-wide key audit guarantees no other menu has the same blind spot.

## What's New in v0.7.0.0

### 🀄 Full Chinese Localization (i18n everywhere)

- **Every interactive screen now follows your language setting** — model manager, profiles, custom configurations, model directories, shortcuts, server monitor, log viewer, proxy wizard/monitor, recipes sync, system info, and all CLI messages. Previously only ~12% of UI strings were translated; the whole app is now localized (1,453 new keys, zh/en in lockstep).
- **Unbreakable menus**: option prompts switched to a label→stable-key design (`prompt_choice`), eliminating the class of bugs where a translated label silently kills a menu option (the v0.6.0.1 proxy failure mode).
- **Zero-risk for English users**: `tr()` falls back to the original English text whenever a translation is unavailable; CLI/headless paths are unchanged.

## What's New in v0.6.0.1

### 🐛 Multi-Model Proxy Fixed (no longer experimental)

- **Proxy menu fully working again**: translated menu options were compared against hard-coded English strings, so "配置新代理 / Configure new proxy" and all running-proxy management options silently did nothing (broken since i18n was introduced in v0.2.9.4). All handlers now match the translated labels.
- **Settings → Manage Proxy Configurations** no longer crashes (stale `ui.proxy_control` import fixed; broken since before v0.2.6).
- **Promoted from experimental**: menu label is now "多模型代理" / "Multi-Model Proxy" without the "(实验性)/(Exp)" marker.

## What's New in v0.6.0.0

### 🚀 vLLM 0.30.0 Full Support

Updated to support vLLM v0.30.0 (762 commits from 315 contributors). **Major version bump** from 0.5.0.0 to 0.6.0.0.

**vLLM 0.30 Highlights:**
- **New models**: DeepSeek-V4.1-Flash (KV entirely in MXFP8 via FlashMLA V4.1 on SM100, Mega-mHC, async Engram prefetch + DP sharding), DeepSeek-V4-Flash-Vision-Exp (ROCm + LoRA), GLM-5.3-Flash (EPLB, FlashKDA), K2-Horizon, Cohere Compass, Bailing V3 VL, Nanbeige4.2, DeepSeek-V4 CPU backend
- **Fast Start**: persistent per-GPU weight-cache daemon — engine restarts map weights over CUDA IPC with `--load-format ipc_cache` (FP4 checkpoints & multi-node TP supported)
- **Watermarking**: Gumbel-max watermarked generation/detection (keyed PRF, per-request opt-out, spec-decode compatible) via `--watermark-config`
- **HiSparse**: host-resident KV tier for sparse-MLA decode (`HiSparseConnector`) — spills KV to pinned host memory with a per-request GPU hot buffer
- **Model Runner V2**: dual-batch overlap (eager + FULL CUDA graphs), MTP/EAGLE3/DFlash/DSpark under pipeline parallelism, adaptive verification (online acceptance estimator), graph capture 12s→2s
- **New args**: `--engram-config`, `--watermark-config`, `--kda-decode-backend`, `--sparse-indexer-topk-backend`, `--dp-sync-interval`, `--elastic-ep-max-dp-size`, `--enable-mamba-fine-grained-prefix-cache`, `--enable-nccl-comm-suspend`, `--enable-scale-out`
- **Kimi K3 / Qwen3.8 perf**: KDA mixed-batch without gather/scatter (+5.2-7.7% E2E), FlashInfer KDA kernels, QSA prefill/decode indexer split, fused PLE kernels, FP8 indexer cache
- **Breaking**: scale-out endpoints now gated behind `--enable-scale-out`; GPTQ `g_idx` ordering removed; `all` Mamba cache mode deprecated (falls back to MRV1); YaRN alignment shrinks some `max_model_len` values; default audio resampler PyAV→torchaudio

**Schema v2.7.0:** 329 arguments (9 new), `--spec-method` 40 choices (+`glm5_next_mtp`), `--moe-backend` 22 choices (+`aiter_triton_mxfp4_bf16`, `rdna3`), 51 tool parsers (+`deepseek_v41`, `k2_horizon`), 34 reasoning parsers (+`deepseek_v41`, `k2_horizon`)

> See [Release Notes](RELEASE_NOTES_v0.6.0.0.md) for full details.

## What's New in v0.5.0.0

### 🚀 vLLM 0.29.0 Full Support

Updated to support vLLM v0.29.0 (594 commits from 277 contributors). **Major version bump** from 0.4.0.0 to 0.5.0.0.

**vLLM 0.29 Highlights:**
- **Model Runner V2 default for all models** — MRV1 deprecated, removal targeted v0.32; CUDA graph memory profiling, batch-sharded sampling (logits memory ÷ TP)
- **New models**: Hy4-preview (Tencent 770B/49B MoE, Gated DSA + native MTP), Qwen3.8-Flash-Next (BF16/FP8/NVFP4 + MTP), GraniteSWA/GraniteMoeSWA, NemotronH_Omni_Reasoning_V3, Kimi K3 NVFP4 checkpoints
- **Spec decode**: `--per-request-spec-decode-metrics` acceptance stats, DFlash2 from speculators format, adaptive verification with logprobs
- **Mamba prefix caching**: internal prefill checkpoints → 9%-25% TTFT gain; `--prefix-cache-retention-interval` (default 0)
- **Admission control**: `--max-num-queued-reqs` / `--max-num-queued-tokens`
- **Kimi K3 / DSv4 perf**: fused MXFP4 top-k finalization, 6.6-7.6x K3 Mamba metadata kernel, GEMM-AR, DCP+DSpark, `--dcp-q-replicate`
- **Quantization**: b12x FP4 MoE (SM120/121), FlashInfer TRT-LLM MXFP8 linear, AutoRound block FP8, Humming MXFP4/WNA16
- **API**: `/v1/messages/render`, `/cohere/v2/chat/render`, `--sse-keep-alive-interval`
- **Breaking**: 10 legacy architectures removed, PyAV decoder removed, `VLLM_TEST_FORCE_FP8_MARLIN` removed

**Schema v2.6.0:** 320 arguments (8 new), `--spec-method` 39 choices (+`hy_v4_mtp`, `qwen4_exp_mtp`), `--moe-backend` 20 choices (+`b12x`, +FlashInfer `moe_ep` mega backends), 49 tool parsers (+`hy_v4`, `granite-20b-fc`), 32 reasoning parsers (+`hy_v4`)

> See [Release Notes](RELEASE_NOTES_v0.5.0.0.md) for full details.

## What's New in v0.4.0.0

### 🚀 vLLM 0.28.0 Full Support

Updated to support vLLM v0.28.0 (584 commits from 270 contributors). **Major version bump** from 0.3.0.0 to 0.4.0.0.

**vLLM 0.28 Highlights:**
- **Kimi-K3 Performance Push**: DCP support, fused FlashKDA decode/prefill kernels, SiTU activation for MegaMoE, GEMM-RS sequence parallelism, adaptive speculative token budget (~60% better DSpark TTFT), optional shared-expert sharding (~17 GiB/GPU saved), ROCm V2 model runner
- **DeepSeek V4**: Sparse MLA end-to-end for decode/MTP/DSpark, AMD Quark NVFP4, reasoning-effort prompts, ROCm gfx11/gfx950
- **Speculative Decoding**: DFlash2 (local convolution + candidate selector), DSpark confidence-scheduled verification, async scheduling auto-enabled for draft models
- **Model Runner V2**: E/P/D disaggregation, weight offloading, multi-layer MTP KV cache, encoder CUDA graphs, `thinking_token_budget`
- **Tiered KV Offloading**: Disk offloading, out-of-tree secondary tier managers via `module_path`
- **New Models**: Muse Glimmer, Ling 3.0 Flash (BF16/MTP/FP8/MXFP4), Dots3 NOTE (multimodal), Interns2mobius
- **New Defaults**: `max_num_batched_tokens` 8192→16384, prefix caching on by default for Mamba
- **Breaking**: bitsandbytes moved to out-of-tree plugin, `calculate_kv_scales` and `override_attention_dtype` removed

**New Tool Call Parsers (3 additions, 47 total):**
`dots` (Dots3 NOTE), `ling3` (Ling 3.0 Flash), `muse_glimmer` (Muse Glimmer)

**New Reasoning Parsers (9 additions, 31 total):**
`cohere_command3`, `cohere_command4`, `glm45`, `holo2`, `inkling`, `ling3`, `mimo`, `minimax_m2_append_think`, `muse_glimmer`

**20 New CLI Arguments:**
- **Kimi K3**: `--kda-prefill-backend` (auto/triton/flashkda)
- **Mamba**: `--mamba-ssu-algorithm` (auto/simple/vertical/horizontal), `cpu` backend, `bfloat16` cache dtypes
- **Speculative**: `mlp_speculator`, `draft_model`, `suffix`, `custom_class`, `extract_hidden_states` spec methods
- **Fault Tolerance**: `--enable-fault-tolerance`, `--fault-tolerance-config`
- **Frontend**: `--cohere-format`, `--cohere-is-reasoning-model`, `--fingerprint-mode`, `--uvicorn-log-level`
- **Multimodal**: `--mm-device-do-normalize`, `--mm-hasher-algorithm`, `--mm-processor-device`, `--video-pruning-method`
- **Scheduling/Memory**: `--max-num-scheduled-tokens`, `--prefix-match-unit`, `--replayssm-buffer-len`, `--use-replayssm`
- **Expanded**: `--linear-backend` (21 backends), `--quantization` (30 methods)

> See [Release Notes](RELEASE_NOTES_v0.4.0.0.md) for full details.

## What's New in v0.3.0.0

### 🚀 vLLM 0.27.x Full Support

Updated to support vLLM v0.27.0/v0.27.1 (561 commits from 242 contributors). **Major version bump** from 0.2.9.x to 0.3.0.0.

**vLLM 0.27 Highlights:**
- **Kimi K3 Full Stack**: Core model files, kernels, Python/Rust frontends, AttnRes, DeepGEMM, compressed-tensors, DSpark AR fusion, shared-expert sharding
- **Qwen3.5**: Text-only dense and MoE models with EVS video token pruning
- **PyTorch 2.13.0**: Breaking environment upgrade with torchvision 0.28.0 and Triton 3.7.1
- **FlashAttention 4 Deepened**: FP8 KV cache, headdim-256, JIT warmup, runner-owned Triton kernel warmup
- **DeepSeek-V4 Performance**: Sequence parallelism, ~2x kernel improvement, adaptive topk width, compact MXFP4 indexer
- **Model Runner V2**: Expands to encoder-only, embedding/classification, multimodal on CPU
- **Expanded Quantization**: FP4 Qutlass, CuTeDSL MoE (NVFP4), MXFP8 linear (INC), AutoRound W4A16 MoE, MXFP4 (XPU), TurboQuant KV quant
- **New Models**: K-EXAONE-2.0-750B-A37B, VaultGemma, jina-embeddings-v5-text-nano
- **Hardware**: `sm_107` (NVIDIA Rubin), ROCm gfx1250, NCCL 2.30.7 (DeepEPv2)
- **Models Removed**: Plamo2, Ouro

**New Tool Call Parsers (7 additions):**
`kimi_k3`, `mimo`, `llama4_json`, `llama4_pythonic`, `cohere_command3`, `cohere_command4`, `glm45`

**New Reasoning Parsers (1 addition):**
`kimi_k3`

**Speculative Decoding Fixes:**
- `--speculative-config` deprecation status corrected (was incorrectly marked as removed)
- Added `--spec-tokens` parameter
- Updated `--spec-method` choices: `ngram`, `ngram_gpu`, `medusa`, `eagle`, `eagle3`, `mtp`, `dflash`, `dspark`
- Fixed dict-to-JSON serialization in CLI argument builder

**MoE Backend Expansion:**
- Expanded from 5 to 17 backends: `auto`, `triton`, `batched_triton`, `deep_gemm`, `deep_gemm_mega_moe`, `cutlass`, `flashinfer_trtllm`, `flashinfer_cutlass`, `flashinfer_cutedsl`, `flashinfer_b12x`, `marlin`, `humming`, `triton_unfused`, `aiter`, `flydsl`, `hpc`, `emulation`

### 📋 One-Click Command Import

New `vllm-cli import` command to parse raw `vllm serve` commands into profiles:

```bash
# Import a command directly
vllm-cli import 'vllm serve model --flag value --boolean-flag'

# With custom name
vllm-cli import 'vllm serve model --flag value' --name my-profile

# Preview without saving
vllm-cli import 'vllm serve model --flag value' --preview

# From file
vllm-cli import --file command.txt

# From stdin (no shell quoting to fight with)
echo 'vllm serve model --flag value' | vllm-cli import --stdin
```

#### Quoting commands that contain JSON

Flags such as `--speculative-config`, `--kv-transfer-config` and `--compilation-config`
take a JSON value, so the shell sees nested quotes. Pick whichever quoting style you
prefer — all three reach the parser intact:

```bash
# 1. Single quotes outside (recommended): the whole command becomes one argument,
#    the JSON's double quotes pass through verbatim. Only fails if the JSON itself
#    contains a single quote (then use option 2 or 3).
vllm-cli import 'vllm serve meta-llama/Llama-3.1-8B-Instruct \
  --speculative-config {"method":"dspark","num_speculative_tokens":7}' --name dspark

# 2. Double quotes outside: escape every " inside the JSON as \".
#    Beware: $ and backticks still expand inside double quotes.
vllm-cli import "vllm serve meta-llama/Llama-3.1-8B-Instruct \
  --speculative-config '{\"method\":\"dspark\",\"num_speculative_tokens\":7}'" --name dspark

# 3. Heredoc via --stdin: nothing to escape at all, safest for copy-pasted commands.
vllm-cli import --stdin --name dspark <<'EOF'
vllm serve meta-llama/Llama-3.1-8B-Instruct \
  --speculative-config '{"method":"dspark","num_speculative_tokens":7,"draft_sample_method":"probabilistic"}'
EOF
```

> Anti-pattern to avoid: `'… --speculative-config '{"a":1,"b":2}''` — bash single quotes
> cannot nest, so the JSON closes the quote and gets brace-expanded/split by the shell
> before vllm-cli ever sees it (an argparse "unrecognized arguments" error). The three
> options above are the supported ways.

Supports:
- Standard CLI flags (`--flag value`, `--boolean-flag`)
- Dot-notation config keys (`--speculative_config.method dflash`)
- Auto-generated profile names from model paths
- Type conversion (strings to int/float/boolean)
- Nested config dictionaries

> See [Release Notes](RELEASE_NOTES_v0.3.0.0.md) for full details.

## What's New in v0.2.9.9

### 🚀 vLLM 0.26.0 Full Support

Updated to support vLLM v0.26.0 (411 commits from 212 contributors).

**vLLM 0.26 Highlights:**
- **Inkling Model Family**: Full support stack — base modeling, piecewise CUDA graphs, Hopper FA4 relative attention, MTP=1 speculative decoding, LoRA, and ModelOpt NVFP4 quantization
- **DeepSeek-V4 Performance Push**: Specialized routing kernel (2.94% E2E TPOT), `fused_topk_bias` (1.5-2x kernel), redundant repeat/copy removal (1.8% E2E TPOT)
- **Transformers 5.13.0**: Olmo/Olmo2, MistralLarge3 (AutoWeightsLoader), HunyuanVL native processor
- **Decode Context Parallel (DCP)**: Hybrid attention support, DCP + Eagle for Tokenspeed MLA
- **PD Disaggregation**: NIXL pipeline-parallel prefill in push mode
- **Expanded Quantization**: Humming w[2-7]a[4,8], NVFP4/MXFP4 (`nvfp4_per_token` online MoE), INT2 XPU weight-only
- **API & Frontend**: Rust frontend multimodal video/audio, OpenAI `bad_words`/`logprob_token_ids`/`include_reasoning`, endpoint plugins framework, deepstream video decoding
- **Models Removed**: TeleChat, Persimmon, Fuyu (removed upstream)

**New Tool Call Parsers (13 additions):**
`inkling`, `apertus`, `ernie45`, `functiongemma`, `gigachat3`, `granite4`, `hermes`, `hunyuan_a13b`, `lfm2`, `olmo3`, `poolside_v1`, `pythonic`, `xlam`

**New Reasoning Parsers (5 additions):**
`inkling`, `ernie45`, `hunyuan_a13b`, `olmo3`, `poolside_v1`

**Hardware & Performance:**
- **Blackwell**: FlashInfer fused all-reduce (world_size=16), CuTeDSL/FA4-MLA warmup, B12x backend
- **AMD/ROCm**: torch 2.11 stable ABI, AITER FlashAttention MLA, HybridW4A16 linear kernel
- **Intel XPU**: INT2 weight-only quant, DSpark speculative decoding
- **CPU/RISC-V**: Accelerated unquantized MoE (AArch64), w8a8 int8 MoE, RVV W4A8 INT4 GEMM

> See [Release Notes](RELEASE_NOTES_v0.2.9.9.md) for full details.

## What's New in v0.2.9.8

### 🚀 vLLM 0.25.0 Full Support

Updated to support vLLM v0.25.0. **291 CLI arguments** now supported (276 active + 15 new).

**vLLM 0.25 Highlights:**
- **Model Runner V2 Default**: Now the standard execution path for all dense models with EVS, realtime embeddings, Mamba hybrid prefix caching, multimodal-prefix bidirectional attention, and dynamic speculative decoding
- **PagedAttention Removed**: Legacy attention implementation deleted — V1/MRv2 backends are the only path
- **Transformers Backend Parity**: Now as fast as native vLLM with FP8 MoE support, CUDA graph fixes, and GPTBigCode/Starcoder2/RoBERTa migration
- **New Streaming Parser Engine**: Unified tool-call/reasoning parsing with Kimi k2.5/k2.6/k2.7, seed_oss, and DeepSeek V4 parsers
- **Universal Speculative Decoding**: Heterogeneous vocabulary support (TLI), new DSpark and DFlash drafters
- **New Models**: LLaVA-OneVision-2, Unlimited OCR, MOSS-Transcribe-Diarize, openai/privacy-filter, Hy3, GLM-5 family, MiniMax-M3
- **Hardware**: Blackwell/GB300 FlashInfer tuning, Helion kernels, AMD/ROCm torch 2.11 stable, Intel XPU W8A8 FP8, RISC-V/POWER support

**New CLI Arguments (14 additions):**
- **Backend**: `--backend` (mp, ray, debug engine backend selection)
- **Cache**: `--cache-dtype` (KV cache data type)
- **Monitoring**: `--enable-per-request-metrics`, `--jit-monitor-mode`, `--ray-workers-use-nsight`
- **Quantization**: `--enable-stochastic-rounding`, `--quantization-config`, `--stochastic-rounding-philox-rounds`
- **Multimodal**: `--mm-ipc-gpu-memory-gb`
- **Scheduling**: `--policy`, `--ubatch-size`
- **LoRA**: `--target-modules`
- **Debug**: `--model-class-overrides`, `--method`

**Deprecated (9 arguments):**
`--aggregate-engine-logging`, `--data-parallel-multi-port-external-lb`, `--default-max-num-seqs`, `--fail-on-environ-validation`, `--limit-mm-per-prompt`, `--mamba-cache-philox-rounds`, `--shutdown-timeout`, `--sliding-window`, plus legacy v0.24.0 removals

**New Parsers:**
- Tool call: `cohere_command`, `deepseek_v3`, `minimax_m3`, `rust`
- Reasoning: `cohere_command`, `identity`, `minimax_m3`

### 🔧 Dependency Doctor

New on-demand dependency health checker for diagnosing missing system libraries:

```bash
vllm-cli doctor
```

Detects:
- Missing FFmpeg shared libraries (required by torchcodec in vLLM 0.25.0+)
- torchcodec availability and LD_LIBRARY_PATH issues
- CUDA/PyTorch/vLLM installation status

Runs **only on-demand** (not on every startup), so it has zero impact on performance.

## What's New in v0.2.9.7

### 🚀 vLLM 0.24.0 Full Support

Updated to support vLLM v0.24.0. **276 CLI arguments** now supported (up from 216).

**vLLM 0.24 Highlights:**
- **Streaming Parser Engine**: Unified tool-call/reasoning parsing — parsers are built-in (no plugin files needed)
- **Model Runner V2**: Quantized models by default, GraniteMoE default, DFlash speculative decoding
- **DeepEP v2**: Integrated for expert parallelism
- **Rust Frontend**: API server migrated to Rust with new endpoints
- **Diffusion LLMs**: DiffusionGemma support with CPU path
- **Device Selection (BREAKING)**: `--device-ids` replaces `CUDA_VISIBLE_DEVICES`

**New CLI Arguments (60 additions):**
- **Device**: `--device-ids` (replaces CUDA_VISIBLE_DEVICES)
- **Data Parallel**: `--data-parallel-backend`, `--data-parallel-external-lb`, `--data-parallel-rank`
- **LoRA**: `--lora-dtype`, `--lora-target-modules`, `--fully-sharded-loras`
- **Multimodal**: `--mm-encoder-attn-backend`, `--mm-processor-cache-gb`, `--video-pruning-rate`
- **Model Loading**: `--safetensors-load-strategy`, `--model-weights`
- **Diffusion**: `--diffusion-config`
- **Streaming Parsers**: `glm47`, `glm51`, `glm52`, `nemotron_v3` added to reasoning_parser and tool_call_parser

**Deprecated (13 arguments):**
`--swap-space`, `--cpu-offload-space`, `--num-lookahead-slots`, `--num-speculative-tokens`, `--speculative-model`, `--rope-scaling`, `--rope-theta`, `--guided-decoding-backend`, `--generation-config-override`, `--limit-per-prompt`, `--tq-max-kv-splits-for-cuda-graph`, `--disable-async-output-proc`, `--disable-frontend-multiprocessing`

## What's New in v0.2.9.6

### 🚀 vLLM 0.22.0 / 0.22.1 Full Support

Updated to support vLLM v0.22.0 and v0.22.1. **213 CLI arguments** now supported (up from 161).

**vLLM 0.22 Highlights:**
- **DeepSeek V4 maturity**: Dedicated package with NVFP4 fused MoE, MTP speculative decoding
- **Model Runner V2**: Default for Qwen3 dense models with sleep-mode weight reload
- **Rust frontend**: Experimental Rust front-end with DP Supervisor
- **Batch invariance**: Cutlass FP8 for 28.9% E2E latency improvement
- **Multi-tier KV offloading**: Python filesystem tier, Mooncake disk offloading

**New CLI Arguments (52 additions):**
- **Linear backend**: `--linear-backend` (auto, flashinfer, cutlass, triton, native)
- **Speculative decoding**: `--spec-method` (ngram, eagle, medusa) + `--spec-model`
- **HF auth**: `--hf-token` for private models
- **DP Supervisor**: `--data-parallel-supervisor-port`, `--dp-supervisor-probe-*`
- **Distribution**: `--master-addr`, `--master-port`, `--nnodes`, `--node-rank`
- **FlashAttention**: `--enable-flash-late-interaction`
- **Model loading**: `--load-format`, `--download-dir`, `--convert`, `--code-revision`

**Enhanced CLI Args Sync Tool:**
- Version-specific sync: `--tag v0.22.1`
- Dataclass field extraction for v0.22+ architecture
- Kwargs unpacking detection

> **Note**: vLLM 0.22 restructured its CLI — 103 arguments moved from CLI flags to environment variables/config. All remain available in the schema for backward compatibility.

## What's New in v0.2.9.5

### 🚀 vLLM 0.20.0 Full Support

Updated to support vLLM v0.20.0 with 752 commits from 320 contributors. **161 CLI arguments** now supported (up from 83).

**TurboQuant 2-bit KV Cache:**
- `turboquant_k8v4`: K8V4 compression with 4× KV cache capacity
- `turboquant_4bit_nc`: 4-bit non-compressed KV cache
- `turboquant_k3v4_nc` / `turboquant_3bit_nc`: 3-bit KV cache variants
- New `--kv-cache-dtype-skip-layers` for fine-grained control
- Auto-skip first/last 2 layers for boundary protection

**New KV Cache Options:**
- `fp8_ds_mla`, `int8_per_token_head`, `fp8_per_token_head`, `nvfp4`
- `--kv-cache-memory-bytes` for fine-grain memory control
- `--kv-offloading-size` / `--kv-offloading-backend` for CPU offloading

**New Parallelism Features:**
- Decode/Prefill context parallelism (`--decode-context-parallel-size`, `--prefill-context-parallel-size`)
- Expert parallel load balancing (`--enable-eplb`, `--eplb-config`)
- Dynamic batch optimization (`--enable-dbo`)
- Elastic expert parallelism (`--enable-elastic-ep`)
- NUMA binding for GPU workers (`--numa-bind`)

**New Model Support:**
- DeepSeek V4, Hunyuan v3 (HYV3), Granite 4.1 Vision, EXAONE-4.5
- New reasoning parsers: `hyv3`, `mimo`
- New tool call parsers: `hyv3`, `mimo`

**New Quantization:**
- `humming` quantization kernel support

**PyTorch 2.11 + CUDA 13.0 Default:**
- vLLM now ships on PyTorch 2.11 with CUDA 13.0 as default
- Transformers v5 support
- Python 3.14 added to supported versions

See [Release Notes](RELEASE_NOTES_v0.2.9.5.md) for details.

## What's New in v0.2.9

### 🚀 Official vLLM Recipes Integration

Integrated configurations from official vLLM recipes with 8 new optimized profiles:

**New Models:**
- **DeepSeek-V3.1** - Thinking mode + tool calling
- **Qwen3-Next** - Hybrid attention + MTP support
- **GLM-4.5** - Tool calling + reasoning

**New Hardware:**
- **AMD MI300x/MI325** - ROCm optimizations
- **AMD MI355x** - Advanced Triton kernels

**20+ New Environment Variables** for fine-tuned control

**CLI Argument Sync:**
- Automate sync of vLLM CLI arguments from GitHub source
- Commands:
  - `vllm-cli recipes --sync-args` — Check for new/removed CLI args
  - `vllm-cli recipes --sync-args --apply-args` — Apply changes to local schema
  - `vllm-cli recipes --clean-deprecated` — Remove deprecated args from schema
- New CLI args, deprecated args tracking, and cleanup

See [Release Notes](RELEASE_NOTES_v0.2.9.md) for details.

## What's New in v0.2.8

### ✨ Enhanced Chat Template Configuration

Improved `--chat-template` parameter configuration with interactive file browsing:
- **Interactive File Browser** - Automatically finds `.jinja` template files
- **Smart Discovery** - Searches common locations (./examples/, ~/.cache/huggingface/)
- **File Validation** - Checks if files exist before using
- **Better Guidance** - Clear hints about when to use chat templates

**Why This Matters:** Some models (Qwen3, Llama3.1) require specific chat templates for proper tool calling. Now it's much easier to configure!

See [Release Notes](RELEASE_NOTES_v0.2.8.md) for details.

## What's New in v0.2.6

### 🎯 GPT-OSS-20B Support with Tool Calling

New profiles specifically optimized for OpenAI's GPT-OSS-20B model:
- **`gpt_oss_20b`** - Full performance (~25-30GB VRAM)
- **`gpt_oss_20b_low_memory`** - Memory-optimized (~13-15GB VRAM)

Both profiles include:
- ✓ Pre-configured tool calling with `openai` parser
- ✓ Automatic tool choice enabled
- ✓ MoE optimizations for reduced GPU load
- ✓ Ready to use out of the box

**New Documentation:**
- [GPT-OSS-20B Setup Guide](GPT_OSS_20B_SETUP.md)
- [Memory Optimization Guide](MEMORY_OPTIMIZATION.md)
- [Profile Comparison](GPT_OSS_20B_PROFILES_COMPARISON.md)
- [Environment Variables Reference](ENVIRONMENT_VARIABLES.md)

## What's New in v0.2.5

### Multi-Model Proxy Server (Experimental)

The Multi-Model Proxy is a new experimental feature that enables serving multiple LLMs through a single unified API endpoint. This feature is currently under active development and available for testing.

**What It Does:**
- **Single Endpoint** - All your models accessible through one API
- **Live Management** - Add or remove models without stopping the service
- **Dynamic GPU Management** - Efficient GPU resource distribution through vLLM's sleep/wake functionality
- **Interactive Setup** - User-friendly wizard guides you through configuration

**Note:** This is an experimental feature under active development. Your feedback helps us improve! Please share your experience through [GitHub Issues](https://github.com/Chen-zexi/vllm-cli/issues).

For complete documentation, see the [🌐 Multi-Model Proxy Guide](docs/multi-model-proxy.md).

## What's New in v0.2.4

### 🚀 Hardware-Optimized Profiles for GPT-OSS Models
New built-in profiles specifically optimized for serving GPT-OSS models on different GPU architectures:
- **`gpt_oss_ampere`** - Optimized for NVIDIA A100 GPUs
- **`gpt_oss_hopper`** - Optimized for NVIDIA H100/H200 GPUs
- **`gpt_oss_blackwell`** - Optimized for NVIDIA Blackwell GPUs

Based on official [vLLM GPT recipes](https://docs.vllm.ai/projects/recipes/en/latest/OpenAI/GPT-OSS.html) for maximum performance.

### ⚡ Shortcuts System
Save and quickly launch your favorite model + profile combinations:
```bash
vllm-cli serve --shortcut my-gpt-server
```

### 🦙 Full Ollama Integration
- Automatic discovery of Ollama models
- GGUF format support (experimental)
- System and user directory scanning

### 🔧 Enhanced Configuration
- **Environment Variables** - Universal and profile-specific environment variable management
- **GPU Selection** - Choose specific GPUs for model serving (`--device 0,1`)
- **Enhanced System Info** - vLLM feature detection with attention backend availability

See [CHANGELOG.md](CHANGELOG.md) for detailed release notes.

## Quick Start

### Important: vLLM Installation Notes
⚠️ **Binary Compatibility Warning**: vLLM contains pre-compiled CUDA kernels that must match your PyTorch version exactly. Installing mismatched versions will cause errors.

vLLM-CLI will not install vLLM or Pytorch by default.

### Installation

#### Option 1: Install vLLM seperately and then install vLLM CLI (Recommended)
```bash
# Install vLLM -- Skip this step if you have vllm installed in your environment
uv venv --python 3.12 --seed
source .venv/bin/activate
uv pip install vllm --torch-backend=auto
# Or specify a backend: uv pip install vllm --torch-backend=cu128

# Install vLLM CLI
uv pip install --upgrade vllm-cli
uv run vllm-cli

# If you are using conda:
# Activate the environment you have vllm installed in
pip install vllm-cli
vllm-cli
```
#### Option 2: Install vLLM CLI + vLLM

```bash
# Install vLLM CLI + vLLM
pip install vllm-cli[vllm]
vllm-cli
```

#### Option 3: Build from source (You still need to install vLLM seperately)
```bash
git clone https://github.com/Chen-zexi/vllm-cli.git
cd vllm-cli
pip install -e .
```

#### Option 4: For Isolated Installation (pipx/system packages)

⚠️ **Compatibility Note:** pipx creates isolated environments which may have compatibility issues with vLLM's CUDA dependencies. Consider using uv or conda (see above) for better PyTorch/CUDA compatibility.

```bash
# If you do not want to use virtual environment and want to install vLLM along with vLLM CLI
pipx install "vllm-cli[vllm]"

# If you want to install pre-release version
pipx install --pip-args="--pre" "vllm-cli[vllm]"
```

### Prerequisites
- Python 3.10+
- CUDA-compatible GPU (recommended)
- vLLM package installed
- For dependency issues, see [Troubleshooting Guide](docs/troubleshooting.md#dependency-conflicts)

### Basic Usage

```bash
# Interactive mode - menu-driven interface
vllm-cl
# Serve a model
vllm-cli serve --model openai/gpt-oss-20b

# Use a shortcut
vllm-cli serve --shortcut my-model
```

For detailed usage instructions, see the [📘 Usage Guide](docs/usage-guide.md) and [🌐 Multi-Model Proxy Guide](docs/multi-model-proxy.md).

## Configuration

### Built-in Profiles

vLLM CLI includes 40+ optimized profiles for different use cases:

**General Purpose:**
- `standard` - Minimal configuration with smart defaults
- `high_throughput` - Maximum performance configuration
- `low_memory` - Memory-constrained environments
- `moe_optimized` - Optimized for Mixture of Experts models

**Hardware-Specific (GPT-OSS):**
- `gpt_oss_ampere` - NVIDIA A100 GPUs
- `gpt_oss_hopper` - NVIDIA H100/H200 GPUs
- `gpt_oss_blackwell` - NVIDIA Blackwell GPUs
- `gpt_oss_20b` - OpenAI GPT-OSS-20B with tool calling (~25-30GB VRAM)
- `gpt_oss_20b_low_memory` - GPT-OSS-20B optimized for low memory (~13-15GB VRAM)

See [**📋 Profiles Guide**](docs/profiles.md) for detailed information.

### Configuration Files
- **Main Config**: `~/.config/vllm-cli/config.yaml`
- **User Profiles**: `~/.config/vllm-cli/user_profiles.json`
- **Shortcuts**: `~/.config/vllm-cli/shortcuts.json`


## Documentation

- [**📘 Usage Guide**](docs/usage-guide.md) - Complete usage instructions
- [**🌐 Multi-Model Proxy**](docs/multi-model-proxy.md) - Serve multiple models simultaneously
- [**📋 Profiles Guide**](docs/profiles.md) - Built-in profiles details
- [**❓ Troubleshooting**](docs/troubleshooting.md) - Common issues and solutions
- [**📸 Screenshots**](docs/screenshots.md) - Visual feature overview
- [**🔍 Model Discovery**](docs/MODEL_DISCOVERY_QUICK_REF.md) - Model management guide
- [**🦙 Ollama Integration**](docs/ollama-integration.md) - Using Ollama models
- [**⚙️ Custom Models**](docs/custom-model-serving.md) - Serving custom models
- [**🗺️ Roadmap**](docs/roadmap.md) - Future development plans

## Integration with hf-model-tool

vLLM CLI uses [hf-model-tool](https://github.com/Chen-zexi/hf-model-tool) for model discovery:
- Comprehensive model scanning
- Ollama model support
- Shared configuration

## Development

### Project Structure
```
src/vllm_cli/
├── cli/           # CLI command handling
├── config/        # Configuration management (profiles, sync, import)
├── models/        # Model management
├── server/        # Server lifecycle
├── ui/            # Terminal interface
├── schemas/       # JSON schemas
└── validation/    # Configuration validation
```

### Contributing
Contributions are welcome! Please feel free to open an issue or submit a pull request.

## License

MIT License - see [LICENSE](LICENSE) file for details.
