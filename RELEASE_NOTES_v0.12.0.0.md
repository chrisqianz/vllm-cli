# vllm-cli v0.12.0.0 Release Notes (2026-12-09)

## Overview

vllm-cli v0.12.0.0 ships **full vLLM v0.35.0 support**. vLLM 0.35.0 itself landed **1,709 commits from 571 contributors (193 new)** since 0.34.0.

The argument schema is synced against `vllm/engine/arg_utils.py` and `vllm/entrypoints/common/cli_args.py` at the v0.35.0 tag: schema **v2.12.0** with **365 arguments** (13 new, 3 more flags gone from the CLI, 7 choice-list updates). This is a major own-version bump 0.11.0.0 → 0.12.0.0 (vLLM minor-version cycle convention).

## Highlights (vLLM 0.35.0)

- **New models**: Kimi K3.1 Pro fully servable on Blackwell + MI355X (specialized decode, DCP, P/D disaggregation, GQA DSpark drafts, #66037/#66532/#65685/#66027/#68701); Tencent HY4 / HY4 Flash with DFly speculative decoding and ROCm MI355X (#68296/#68875/#68839/#70300); Thinking Machines Inkling 2 Small (594B-A17B, 1M context, DSpark) and Mini (#67325/#67880/#69028); NVIDIA Nemotron Shortcut (text/MTP/VLM, #68198); Liquid AI LFM3-Omni (#65829); MiniCPM5-15B-A2.5B (#69127); Granite Docling, ShieldGemma 2 `/classify`, OmniASR, Youtu-LLM; DeepSeek-V4.1 on A100/H100 (#66497)
- **Toolchain moves**: Docker images default to **Python 3.14** (#68457); CUDA build **13.2.1** with FlashInfer 0.7.6.post1 (#55387/#70075/#71868); ROCm **10.1** + AITER v0.1.30.post2 + MORI v1.2.4 (#62536/#69442)
- **Decode throughput**: GLM-5.3-Flash `latency_specialized` default on GB300 (+27.0% E2E, #63102/#67099); DeepSeek-V4.1-Flash TP8 `--monokernel` on gfx942 (2.16× decode step at c=1, #67540); copy-engine zero-SM PP transport default over NVLink (#65896/#66677)
- **Speculative decoding**: DSpine parallel depth-configurable speculation (#67094); anchor-first DFlash/DFlash2 (#68827); `prefill_context_kv_only` for P/D prefillers (#65217); DFly for HY4
- **Scheduling/PP/DBO**: `--async-scheduling-depth` for Model Runner V2 (#64145); dual-batch overlap under pure TP with `--dbo-schedule` (#63483); PP microbatch admission (#68614)
- **LoRA**: `--max-expert-lora-rank` (#70286); embedding/`lm_head` adapters; `--lora-split-k-reduction kernel` for batch invariance (#70197)
- **Fast Start (preload daemon)**: opt-in CUDA `vmm_ipc` backend (#68210); daemon-to-daemon weight mirroring (#64641) — integrates with vllm-cli's Weight Cache Preload menu (added in 0.8.0.0)
- **Security**: 24 PRs — int64 pointer widening (#53131), `--root-path` auth bypass fix (#52794), `PyNvVideoCodec >= 2.2.4` FFmpeg CVEs (#64104), pre-`torch.load` archive checks (#67316)

## Schema Changes (v2.11.0 → v2.12.0)

### New arguments (13) — `new_in: v0.35.0`

| Arg | Type | Default | Notes |
|---|---|---|---|
| `--async-scheduling-depth` | integer | 2 | scheduler look-ahead with async scheduling (MRV2, #64145); ≥2 |
| `--dbo-schedule` | choice | None | `dispatch-combine-overlap` / `all-reduce-overlap`; latter needs TP on one node (#63483) |
| `--pp-microbatch-min-tokens` | integer | 4096 | min tokens per PP microbatch (#68614) |
| `--max-async-kv-loads-per-step` | integer | None | cap async KV loads admitted per step |
| `--data-parallel-coordinator-startup-timeout-seconds` | integer | 120 | frontend wait for DP coordinator ZMQ addrs |
| `--ec-events-config` | string(JSON) | None | encoder-cache events via zmq (`enable_ec_cache_events`, `endpoint` tcp://*:6558, DP-rank port offset, #67030) |
| `--encoder-cache-size` | integer | None | explicit encoder cache bytes |
| `--mm-shm-cache-buffer-name` | string | None | multimodal shm cache buffer name |
| `--masked-token-ids` | list | None | token IDs masked during decoding |
| `--mamba-prefill-backend` | choice | `triton` | `triton` / `flashinfer` / `cpu` (#66938) |
| `--max-expert-lora-rank` | integer | None | separate MoE expert-slot adapter rank cap (#70286) |
| `--enable-lora-embedding-modules` | boolean | False | adapters on embedding / `lm_head` (#69354) |
| `--lora-split-k-reduction` | choice | `atomic` | `kernel` gives batch invariance (#70197) |

### Removed from CLI upstream (marked in schema, hidden from argument browser)

- `--mamba-cache-mode` — no-op since 0.33.0, gone in 0.35.0 (#63830)
- `--log-config-file` — warned through 0.34, gone in 0.35.0 (use `--logging-config` `pylogging_config_file`)
- `--disable-cascade-attn` — cascade attention removed in 0.32.0 (#61126); flag gone in 0.35.0

### Choice-list updates

- `--kv-cache-dtype`: +`mxfp4_mla` (3-bit MLA KV cache)
- `--spec-method`: +`dfly` (HY4, #68296), +`nemotron_shortcut_mtp` (#68198)
- `--tool-call-parser`: −`jamba` (Jamba model removed upstream, #68177)
- `--moe-backend`: +`aiter_triton_mxfp8_mxfp8`, +`rdna3_int4_int8`
- `--all2all-backend`: +`mooncake_ep` (#58375), +`alltoall_batched`, +`auto` (`passthrough` stays runtime-hidden)
- `--tokenizer-mode`: `glm5_next` → `hy_v4`
- `--sparse-indexer-topk-backend`: +`flashinfer_gvr2`
- structured outputs: `lm-format-enforcer` retired (#69564)

## Breaking changes in vLLM v0.35.0 (upstream)

- **Mamba1 removal** (#68177): `MambaForCausalLM`, `FalconMambaForCausalLM`, `JambaForCausalLM`, `MambaMixer`, `MAMBA1` attention backend, `selective_scan_fwd`, Jamba tool parser
- **`lm-format-enforcer` backend removed** (#69564) — pick `auto` / `xgrammar` / `guidance` / `outlines`
- **Flags gone**: `--mamba-cache-mode` (#63830), `--log-config-file`, `indexer_tp_shard_min_rows`, `--disable-cascade-attn`
- **Deprecations**: legacy `grpc_server` / `api_server` / `run_batch` entrypoints (removal in v0.37.0, #66688); `torchao` quantization backend
- **Python 3.14 in Docker images** (#68457) — rebuild custom 3.12 extensions mounted into release containers
- **`--monokernel` and `decode_backend="latency_specialized"` unified** into one switch; `mono/envs.py` removed (#67315/#66184)
- **New defaults**: GLM-5.3-Flash `latency_specialized` on GB300 (#67099) + fused AR+mHC+RMSNorm on Hopper (#69001); copy-engine PP transport over NVLink (#65896); `flashinfer_nvlink_one_sided` all2all default on Blackwell/Rubin

## Dependencies

- `pyproject.toml`: `vllm>=0.20.0,<0.36.0` (was `<0.35.0`)
- vLLM 0.35.0 pins: `transformers >=5.16.1,<5.26.0`, `compressed-tensors==0.20.1`, `xgrammar==0.2.9`, `torchvision==0.29.2`, `torchaudio==2.11.1`, `torchcodec>=0.16`
- vllm-cli keeps Python >= 3.10 for its own code; serving vLLM 0.35 needs Python ≥ 3.11 in the venv (0.32+ requirement; Docker now 3.14)

## Migration guide

1. Re-create the venv for this release: `uv venv --python 3.13 ~/vllm-cli-0.12.0.0/.venv && uv pip install -e .`
2. Profiles carrying `--mamba-cache-mode`, `--log-config-file`, or `--disable-cascade-attn` fail to parse on vLLM 0.35 — the argument browser now hides them; run `vllm-cli config sync --clean-deprecated` or edit profiles to drop the keys
3. Profiles using `--tool-call-parser jamba` or `structured_outputs=lm-format-enforcer` must switch (Jamba models no longer load at all)
4. On Blackwell/Rubin with MoE, review `--all2all-backend`: `flashinfer_nvlink_one_sided` is the new upstream default
5. Mamba-hybrid models: consider `--mamba-prefill-backend flashinfer` after benchmarking; `triton` remains the default
6. Try the new LoRA controls for MoE fine-tuning via `--max-expert-lora-rank` / `--enable-lora-embedding-modules` / `--lora-split-k-reduction kernel`

```bash
vllm-cli import "vllm serve moonshotai/Kimi-K3.1-Pro --tensor-parallel-size 8 \
  --all2all-backend mooncake_ep --speculative-method dfly --mamba-prefill-backend flashinfer"
```

## Files Changed

- `VERSION`, `pyproject.toml` — 0.12.0.0, `vllm<0.36.0`
- `CHANGELOG.md`, `README.md`, `RELEASE_NOTES_v0.12.0.0.md`
- `src/vllm_cli/schemas/argument_schema.json` — v2.12.0 (365 args)
- `src/vllm_cli/config/cli_args_sync.py` — `SUPPORTED_VLLM_VERSIONS` + v0.35.0
- `src/vllm_cli/config/command_import.py` — `BOOLEAN_FLAGS` + `--enable-lora-embedding-modules`
