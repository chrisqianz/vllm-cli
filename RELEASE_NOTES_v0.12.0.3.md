# vllm-cli v0.12.0.3 Release Notes (2026-12-09)

## Overview

vllm-cli v0.12.0.3 is a patch release that fixes the remaining quoting failure mode of
`vllm-cli import` for commands containing JSON values. v0.12.0.2 repaired values that were
*stored* with literal quotes; this release repairs values that were *mangled by the shell
before import even ran* — the case behind "double-quoted import style still won't start,
heredoc works".

## The Problem

When the whole command is wrapped in **double quotes**, bash strips the JSON's inner double
quotes:

```bash
# JSON loses its quotes before vllm-cli sees it:
vllm-cli import "vllm serve model --speculative-config {"method":"dspark"}" --name p
#                                          ↳ importer received {method:dspark}

# Nested single quotes are worse — the JSON also gets split on commas/spaces
# and only the last fragment survives:
vllm-cli import 'vllm serve model --speculative-config '{"method":"dspark","n":7}'' --name p
```

The importer stored those fragments verbatim (`"{"`, `method:dspark`, …), so starting the
profile later still hit:

```text
vllm serve: error: argument --speculative-config/-sc: Value {method:dspark,...} cannot be converted to <function loads at 0x...>.
```

Only the heredoc form (`vllm-cli import --stdin`) was immune because it bypasses shell quoting
entirely.

## The Fix

Three layers in `src/vllm_cli/config/command_import.py` and `src/vllm_cli/config/manager.py`:

1. **Token re-join** (`CommandImporter._collect_value`): if a flag's value starts like JSON but
   isn't balanced after tokenization (shell split it on spaces), consecutive tokens are joined
   back until braces/brackets balance — stopping before any `--flag` and capped at 32 tokens so
   unterminated garbage can never swallow the rest of the command.
2. **Quote repair** (`CommandImporter._fixup_json`): for brace-expanded JSON that lost every
   double quote (`{method:dspark,num_speculative_tokens:7}`), bare keys and string values are
   re-quoted, numbers/`true`/`false`/`null` preserved. Applied only when the text contains no
   `"` at all, so genuinely valid JSON is never rewritten; unrepairable values are kept
   verbatim with a prominent warning pointing at the heredoc form.
3. **Launch-time self-healing** (`ConfigManager._normalize_json_arg`): profiles created by older
   versions get the same repair at server start, so an existing broken profile starts after
   upgrading without re-importing.

All 34 JSON-shaped string arguments benefit (`--speculative-config`, `--kv-transfer-config`,
`--compilation-config`, `--structured-outputs-config`, `--hf-overrides`, `--mm-processor-kwargs`,
`--rope-scaling`, `--attention-config`, `--mamba-config`, `--logging-config`, …).

## Regression Coverage

- `/tmp/test_double_quote_import.py` — 13 checks: README quoting styles through real bash,
  double-quoted styles (escaped / unescaped), fixup unit tests, normal imports unchanged.
- `/tmp/test_json_arg_fix.py` — 13 checks (v0.12.0.2 suite) still green.
- `.v035-check/consumer_test.py` — import of all v0.32–v0.35 flags, ALL PASS.
- `/tmp/test_import_inkling.py` — heredoc path, ALL PASS.

## Recommended Usage

For copy-pasted commands with JSON values the ordering of safety is:

1. `vllm-cli import --stdin --name X <<'EOF' … EOF` (nothing to escape)
2. `vllm-cli import 'vllm serve … --speculative-config {"a":1}' --name X` (single quotes outside)
3. double quotes outside — now works too (bash damage is detected and repaired), but prefer 1/2
   when possible.

## Version

- `VERSION` → `0.12.0.3` (patch bump on the v0.12.0.0 / vLLM 0.35.0 cycle)
- No schema change (still `argument_schema.json` v2.12.0, 365 arguments, synced to vLLM v0.35.0)
- No dependency change (`vllm>=0.16.0,<0.36.0`)
