# vllm-cli v0.13.0.1 Release Notes (2026-12-26)

## Overview

Patch release: one schema correction found while verifying the Humming
replacement in vLLM v0.36.0. No CLI behaviour changes; existing profiles are
unaffected unless they set `--linear-backend exllama`.

## Fixed

- **`--linear-backend` choices still listed `exllama`**. vLLM v0.36.0 removed
  `exllama` from `--linear-backend` (PR #73517: `ExllamaLinearKernel` and the
  `gptq_gemm` op are replaced by Humming; CUDA prefers Humming over
  `TritonW4A16`, and `TritonW4A16` now accepts any power-of-two group size ≥ 16
  so ROCm keeps a kernel for group sizes ≥ 512). The schema now matches the
  0.36.0 `LinearBackend` Literal exactly (19 choices, `exllama` gone).

## On the Humming performance numbers

The replacement is **not** a blanket 3.4× speed-up:

- vs Exllama (the replaced kernel, PR #73517): Humming has 3–5× lower
  relative error (3e-4–5e-4 vs 1e-3–4e-3), is faster at M ≤ 1024 in all but
  one case and within ~5% at M = 4096 on H200.
- The 3–4× figures in the Humming launch blog
  (https://vllm.ai/blog/2026-10-21-humming) and README are **kernel
  microbenchmarks vs cuBLAS at small M** (and up to ~5× vs Marlin on B300 for
  grouped MoE); end-to-end throughput gain is **+14–43%** (DeepSeek-V4.1-Flash,
  8×H20, Humming W4A8 vs Marlin W4A16), not 3.4×.
- There is no "Triton sampling 3×" claim in the launch blog (zero mentions
  of Triton); Humming is a CUDA/C++ JIT GEMM library.

## Files Changed

- `src/vllm_cli/schemas/argument_schema.json` — `linear_backend` choices − `exllama`
- `VERSION`, `pyproject.toml`, `CHANGELOG.md`, `README.md`
