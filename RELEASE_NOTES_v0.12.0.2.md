# vllm-cli v0.12.0.2 Release Notes (2026-12-09)

## Overview

Patch release on top of v0.12.0.1. One field-reported defect in server startup is fixed: JSON-valued arguments whose stored value carried a stray layer of quotes were forwarded to vLLM verbatim and rejected by its `json.loads`-based argparse type. No schema or vLLM-support changes.

## Fix

### `Value '{...}' cannot be converted to <function loads>` on `--speculative-config`

A profile configured with

```json
"speculative_config": "'{\"method\":\"dspark\",\"num_speculative_tokens\":7,\"draft_sample_method\":\"probabilistic\"}'"
```

(or the same value with double quotes on the outside) failed at launch with:

```
vllm serve: error: argument --speculative-config/-sc: Value '{"method":"dspark","num_speculative_tokens":7,"draft_sample_method":"probabilistic"}' cannot be converted to <function loads at 0x...>.
```

**Root cause**: vLLM declares `--speculative-config` with `type = optional_type(json.loads)` (`vllm/engine/arg_utils.py:1903`), while vllm-cli's local schema types these arguments as `string`. `ConfigManager.build_cli_args()` serialized dicts with `json.dumps` but forwarded plain strings with `str(value)` — no validation, no unquoting. A value that had been pasted from a shell (keeping the literal `'{...}'` you type when copying a `vllm serve` line) or hand-written into `~/.config/vllm-cli/user_profiles.json` with an extra quote layer therefore reached vLLM unchanged, and `json.loads` failed on the surrounding quote characters.

Two diagnostics pinned the source precisely: the reported value contained **no `", "` spaces**, so it could not have been a `json.dumps` product, and `json.loads` on the same text without the surrounding quotes succeeds. Only the string-passthrough branch can produce that argv. The importer path was ruled out — v0.12.0.1 added `_strip_outer_quotes` + `json.loads` there, so imported values are always real dicts.

**Fix**: `ConfigManager._normalize_json_arg()` now repairs JSON-looking scalar values in the `string`/`choice`, `list`, and `dict` branches of `build_cli_args`:

- strip one layer of matching outer `'` or `"` quotes,
- if the remainder starts with `{` or `[` and parses, re-serialize with `json.dumps(value, separators=(",", ":"))`,
- otherwise forward verbatim and log a warning, so genuinely malformed input still produces vLLM's own (authoritative) error rather than a silent rewrite.

`server/manager.py:226` is the only `build_cli_args` consumer, so profile launches, quick serve, and multi-model proxy launches (`ProxyManager._build_vllm_config` → `VLLMServer`) are all covered by the single choke point.

Affected arguments: every schema entry that carries JSON — `--speculative-config`, `--kv-transfer-config`, `--compilation-config`, `--structured-outputs-config`, `--ec-events-config`, `--hf-overrides`, `--mm-processor-kwargs`, `--rope-scaling`, `--attention-config`, `--mamba-config`, `--logging-config`, `--aux-output-config`, and the rest of the ~34 JSON-shaped string arguments.

## Regression tests

- `/tmp/test_json_arg_fix.py` — 13 cases: dict, clean JSON string, literal single-quoted (the reported failure), literal double-quoted, double-encoded, whitespace + quotes, `--kv-transfer-config`/`--hf-overrides` quoted, plus pass-through guarantees for plain strings, file paths, `{not json`, and non-JSON scalars, and a quoted JSON array on a `list` argument. **13 passed, 0 failed.**
- `/tmp/e2e_user_case.py` — full `VLLMServer._build_command()` output fed through a replica of vLLM's `optional_type(json.loads)`; all three storage forms now yield a parsed dict. **PASS.**
- `.v035-check/consumer_test.py` and `.v035-check/verify.py` remain green; LSP diagnostics on `src/vllm_cli/config/manager.py` are clean.

## Files Changed

- `VERSION`, `pyproject.toml` — 0.12.0.2
- `src/vllm_cli/config/manager.py` — `_normalize_json_arg()` + three `build_cli_args` branches
- `CHANGELOG.md`, `README.md`, `RELEASE_NOTES_v0.12.0.2.md`
