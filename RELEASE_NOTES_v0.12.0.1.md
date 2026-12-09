# vllm-cli v0.12.0.1 Release Notes (2026-12-09)

## Overview

Patch release on top of v0.12.0.0 (vLLM 0.35.0 support). Two field-reported defects in `vllm-cli import` are fixed. No schema or vLLM-support changes.

## Fixes

### 1. Embedded JSON values were corrupted during import

Commands like:

```bash
vllm serve /home/models/Inkling-2-Mini \
  --reasoning-parser inkling \
  --speculative-config '{"method":"dspark","num_speculative_tokens":7,"draft_sample_method":"probabilistic"}'
```

were imported with `speculative_config` stored as the string `{method:dspark,num_speculative_tokens:7,...}` instead of a dict — the quotes were gone, so the profile was unusable for speculative decoding.

**Root cause**: `CommandImporter._tokenize` called `shlex.split(command)` in default POSIX mode. The shell had already removed one layer of quoting when it passed the argument to `vllm-cli`; shlex then removed the JSON's own double quotes a second time. `json.loads` in `_parse_value` failed on the quote-less text and silently kept it as a plain string.

**Fix**: tokenize with `shlex.split(command, posix=False)` (quotes are preserved in tokens) and strip one layer of outer quotes explicitly per token (`_strip_outer_quotes`, applied in `_parse_value` and to the positional model). JSON now reaches `json.loads` intact.

Affected flags: every schema argument whose value is JSON — `--speculative-config`, `--kv-transfer-config`, `--compilation-config`, `--structured-outputs-config`, `--ec-events-config`, etc.

### 2. `--stdin` was advertised but not implemented

The `import` help text suggests `echo 'vllm serve …' | vllm-cli import --stdin`, but the parser never defined `--stdin` (and `handle_import` never read stdin). Added `--stdin` (`action="store_true"`) to the import parser and `sys.stdin.read().strip()` handling in `handle_import`.

Piping via heredoc is now the most quoting-safe import path:

```bash
vllm-cli import --stdin --name Inkling-2-Mini <<'EOF'
vllm serve /home/models/Inkling-2-Mini \
  --reasoning-parser inkling \
  --speculative-config '{"method":"dspark","num_speculative_tokens":7,"draft_sample_method":"probabilistic"}'
EOF
```

## Regression tests

`/tmp/test_import_inkling.py` (6 cases: inline JSON, backslash-continuation multiline, single-quoted JSON, quoted string values, boolean+scalar mix, dot-notation) and `/tmp/test_import_cli.py` (handler-level `--stdin` and `--file` paths) all pass; `.v035-check/consumer_test.py` remains green.

## Files Changed

- `VERSION`, `pyproject.toml` — 0.12.0.1
- `src/vllm_cli/config/command_import.py` — `_tokenize` posix=False + `_strip_outer_quotes`
- `src/vllm_cli/cli/parser.py` — `import --stdin` flag
- `src/vllm_cli/cli/handlers.py` — `--stdin` reads stdin (`import sys`)
- `CHANGELOG.md`, `README.md`, `RELEASE_NOTES_v0.12.0.1.md`
