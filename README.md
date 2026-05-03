# pi-adapter-worker-python

> **Skeleton — v2 release.** The directory structure mirrors the
> canonical `pi-adapter-template`. `training/scripts/build-dataset.py`
> still contains the template stub — it must be replaced with a Python
> corpus walker before the first release.

LoRA adapter for `mlx-community/Qwen3-Coder-7B-Instruct-4bit` specialized
for **modern Python**: 3.12+ syntax, type hints, async patterns, `uv`
toolchain conventions, pytest. Composes with the worker and manager
roles in [pi-tools](https://github.com/eilidhmae/pi-tools).

The orchestrator does not use this adapter.

## v1 status

Skeleton only. Defer until v1 of `worker-go` and `adversary-general`
have shipped.

## What needs filling in for v1

- `training/scripts/build-dataset.py` — walk Python repos with
  pyproject.toml + tests/, pair functions with their pytest cases.
- `training/prompt-template.md` — modern Python idioms (type hints,
  pathlib, dataclasses, async, no future-imports needed).
- `eval/golden/*.json` — Python-specific prompts.
- `training/scripts/eval.py` — `format_compliance` runs `python -c
  "ast.parse(...)"` or `ruff check`.
- `DATASHEET.md` — corpus sources (cpython stdlib, popular
  permissively-licensed packages), filtering, expected eval targets.

Everything else inherits from `pi-adapter-template`.

## Use with pi (after v1 ships)

```bash
pi --provider local-mlx --model qwen3-coder-7b+python "..."
```

Adapter id: `qwen3-coder-7b+python`. See
[pi-tools/MODELS.md](https://github.com/eilidhmae/pi-tools/blob/main/MODELS.md)
for installation.

## License

MIT. See [`LICENSE`](LICENSE).
