# vllm-cli v0.13.0.0 Release Notes (2026-12-26)

## Overview

vllm-cli v0.13.0.0 adds full support for **vLLM v0.36.0** (1,055 commits from 427 contributors, 107 new; published 2026-12-25). Argument schema updated to **v2.13.0** with **372 arguments** (7 new) and synced against `vllm/engine/arg_utils.py` at tag v0.36.0.

The serve-flag diff 0.35.0 → 0.36.0 is exactly **7 new flags and 0 removals**. Two further checks confirmed nothing else moved: a config-class field diff shows several new fields, but none of them are referenced by `arg_utils.py` (JSON-config only); a `Literal`-type diff shows only one new `Literal` (`flashinfer_paged_backend`), also not CLI-exposed. No parser names were removed; no `Literal` choices changed.

This is a **major version bump** (0.12.0.3 → 0.13.0.0), matching the vLLM minor-version increment to 0.36.0. This release also carries the schema 2.12.1 fix (6 offload arguments un-deprecated, commit `3391f81`).

## Highlights

### 🔁 Prefill Hold for Data-Parallel MoE

New `--enable-prefill-hold` with `--prefill-hold-ttft-weight` (default 1.0) and `--prefill-hold-max-wait` (default 1.0 s). Prefills are held across DP MoE ranks and released together, trading TTFT against decode stall (ITL); higher weight holds less. Requires DP on a MoE model; cannot be combined with `--prefill-schedule-interval`. Upstream, scheduling work also includes adaptive verification for HY4 Flash DFly (#71287) and Qwen3 DFlash/DSpark fused QK-norm/RoPE/KV writes (#72349).

### 🚀 Fast Start: Model Sharing Between Live Engines

New `--model-share-config` (JSON): instead of reading checkpoint files from disk, a fresh engine copies weights from live peer vLLM engines (#73272). Fields: `peers` (host:base_port list), `ranks_per_node`, `export`, `port` (default 29700), `token_file` (mode 0600 recommended), `token`, `fallback` (default `true`). `token` and `token_file` are mutually exclusive. The same release adds `--release-weight-page-cache` to drop checkpoint files from the OS page cache after all workers loaded the weights, freeing host memory.

### 🧠 Qwen4 MoE & New Models

Qwen4 MoE across CUDA, XPU and ROCm with NVFP4, SlimQuant W8A8 and DGX Spark presets (#71659, #71866, #60650, #74366, #73519); Amazon-FMR Ergo on NVIDIA and AMD MI350X/MI355X (#71117, #71232); Alpamayo 2 Edge (#67585); Inkling 2 Small on ROCm (#67685); Kanana-2-v-decide (#68878); ZAYA1.5-8B-Diffusion self-speculative decoding (#73426). Qwen4 and Ergo both gain dedicated tool-call and reasoning parsers (`qwen4`, `ergo`).

### ⚡ Attention & KV Cache

Native FP8-KV attention on Hopper SM90 via FlashAttention 4 (#63139); `--attention-backend CAKE` (FlashInfer Cake FMHA, #71023); NVFP4 KV cache for full attention + FP8 for sliding-window layers (#69031) and Qwen4Exp NVFP4 KV cache across SM80–SM12x and XPU (#72087, #73459, #71939).

### 🧩 Quantization

Compressed-tensors MXFP6 MoE experts via Humming (#73950); ModelOpt `W8A16_FP8` (#71875); pre-processed AutoRound MXFP8 weights (#71237); FP8 W8A16 dequant linear kernel and compressed-tensors MXFP4A16 weight-only on ROCm and CPU (#72164, #72165, #72418); unified MXFP4 oracle migration completed for packed MXFP4 methods and compressed-tensors MXFP4 W4A16 MoE (#56523, #71570, #73179).

### 🌐 Large Scale Serving

`--all2all-timeout-seconds` (min 1, max 86400) bounds the GPU-kernel timeout for all2all dispatch/combine; `nixl_ep` masks the peer at 30 s, `deepep_v2` / `flashinfer_nvlink_one_sided` trap and crash the admitted prompt. MoE LoRA with data parallelism (#73030), per-bucket kernel sizing (#73980), absorbed MLA `kv_b_proj` routed through Punica (#69435), LoRA for Kimi K2.5/K2.6 (#73274).

## Schema Changes (v2.12.1 → v2.13.0)

### New CLI Arguments (7)

| Argument | Type | Notes |
|---|---|---|
| `--all2all-timeout-seconds` | int (1–86400) | all2all dispatch/combine kernel timeout; `nixl_ep` masks peer at 30 s, `deepep_v2`/`flashinfer_nvlink_one_sided` trap and crash the admitted prompt |
| `--enable-prefill-hold` | bool | Hold prefills across DP MoE ranks, release together (DP MoE only; no `--prefill-schedule-interval`) |
| `--prefill-hold-ttft-weight` | float (1.0) | Higher holds less (TTFT), lower holds longer (ITL) |
| `--prefill-hold-max-wait` | float (1.0 s) | Backstop for hold duration |
| `--mm-encoder-fp8-scale-save-every-wrap` | bool | Rewrite FP8 scale file on every amax-history wrap (needs `--mm-encoder-fp8-scale-save-path`) |
| `--release-weight-page-cache` | bool | `posix_fadvise(POSIX_FADV_DONTNEED)` on checkpoint files after load (local files only) |
| `--model-share-config` | JSON string | Fast Start: copy weights from live peer engines (`peers`, `ranks_per_node`, `export`, `port` 29700, `token_file`, `token`, `fallback`) |

### New Parsers

- **Tool call parsers** (62 → 64): `ergo`, `qwen4`
- **Reasoning parsers** (45 → 47): `ergo`, `qwen4`

### Un-deprecated (schema 2.12.1, commit `3391f81`)

The following had been wrongly flagged `deprecated: true` / `removed_from_cli_in: v0.22.0` since the pre-reintroduction audit. They are live `add_argument` calls in v0.36.0:

- `--offload-backend` — choices now include `auto` (upstream default)
- `--offload-group-size`, `--offload-num-in-group`, `--offload-prefetch-step`
- `--kv-offloading-size`, `--kv-offloading-backend`

### Unchanged

- `kv_cache_dtype` (19), `moe_backend` (27), `all2all_backend` (17), `tokenizer_mode` (10), `sparse_indexer_topk_backend` (10) — no CLI-visible choice changes this cycle.
- `--chat-template` (LLM-only deprecation, #73329) and `--video-pruning-rate` (positive values now refused by the Rust frontend, #73036) are still registered.

## Breaking Changes & Deprecations (upstream vLLM)

- Legacy `gptq_gemm` and `ExllamaLinearKernel` replaced by Humming (#73517)
- gRPC `Render` service removed from the Rust frontend (#71801)
- Combining EPLB and LoRA now fails fast at startup (#72374)
- `prefix_cache_retention_interval` restricted to `0` or `None` for Mamba models (#72081)
- `LLM(chat_template=...)` deprecated in favour of `ChatTemplateConfig` (#73329) — the `vllm serve --chat-template` CLI flag is unaffected
- `oss-harmony` dropped in favour of the native Rust Harmony parser (#71095); `nixl-cu12` dropped from CUDA 13 release images (#71639)
- Mixed page sizes in a multi-group layer-compact KV layout are refused (#73321); unreachable media URLs now return HTTP 422 after retries (#63916)

## Dependencies

- Requires `vllm>=0.20.0,<0.37.0` (updated from `<0.36.0`)
- Python >= 3.10

## Migration Guide

### For Users Upgrading from v0.12.0.3

1. Profiles are forward-compatible; no profile migration required.
2. The 6 un-deprecated offload arguments reappear in the argument browser. If a profile used `--offload-backend auto` it now validates against the choices list.
3. If you combine EPLB with LoRA, split the setup or drop one — vLLM 0.36.0 refuses the combination at startup.
4. `import` of commands with the new flags works out of the box (including the 3 new boolean flags, which no longer swallow the following flag).

```bash
# Fast Start: second engine copies weights from a live peer instead of disk
vllm-cli serve --model Qwen/Qwen4-MoE \
  --model-share-config '{"peers": ["10.0.0.1:8000"], "ranks_per_node": 2, "token_file": "/etc/vllm/token"}' \
  --release-weight-page-cache

# DP MoE prefill hold: favour ITL over TTFT with a low weight
vllm-cli serve --model Qwen/Qwen4-MoE --tensor-parallel-size 2 --data-parallel-size 2 \
  --enable-prefill-hold --prefill-hold-ttft-weight 0.5 --prefill-hold-max-wait 2.0
```

## Files Changed

- `src/vllm_cli/schemas/argument_schema.json` — v2.13.0, 372 args, last_synced v0.36.0, new_in_v036_count 7
- `src/vllm_cli/config/cli_args_sync.py` — SUPPORTED_VLLM_VERSIONS + v0.36.0 (21 entries)
- `src/vllm_cli/config/parser_sync.py` — TOOL/REASONING_PARSER_NAME_MAP + `ergo`, `qwen4`
- `src/vllm_cli/config/command_import.py` — BOOLEAN_FLAGS + `--enable-prefill-hold`, `--mm-encoder-fp8-scale-save-every-wrap`, `--release-weight-page-cache`
- `VERSION`, `pyproject.toml`, `CHANGELOG.md`, `README.md`
