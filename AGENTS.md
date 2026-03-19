# Repository Guidelines

## Project Structure & Module Organization

Core Python packages live in `slime/` and `slime_plugins/`. Use `slime/` for framework code such as rollout, Ray actors, router logic, backend adapters, and utilities; use `slime_plugins/` for model, bridge, and rollout-buffer extensions. Entry points are [train.py](/Users/meng/Desktop/github/slime/train.py) and [train_async.py](/Users/meng/Desktop/github/slime/train_async.py). Reusable launch scripts live in `scripts/`, example workflows in `examples/`, conversion and profiling utilities in `tools/`, and Sphinx docs in `docs/en/` and `docs/zh/`. Tests live under `tests/`, including CPU-only contract checks in `tests/plugin_contracts/`.

## Build, Test, and Development Commands

Prefer the published Docker image for local work; it matches the documented environment. For source installs:

```bash
pip install -e . --no-deps
pre-commit install
pre-commit run --all-files --show-diff-on-failure --color=always
python -m pytest tests
```

Use targeted tests while iterating, for example:

```bash
python -m pytest tests/plugin_contracts/test_plugin_rollout_contracts.py
bash docs/build.sh en
bash scripts/run-glm4-9B.sh
```

`pre-commit` runs `ruff`, `autoflake`, `isort`, `black`, and basic YAML/file checks.

## Coding Style & Naming Conventions

Use Python 3.10+ with 4-space indentation and snake_case for modules, functions, variables, and test files. Keep code `black`-compatible with a 119-character target line length; let `isort` manage imports. Prefer small, explicit modules under existing package boundaries instead of large refactors. Shell launch scripts follow the existing `run-<model>.sh` pattern.

## Testing Guidelines

Write tests as `tests/test_<feature>.py`. If a test should be picked up by label-based CI, define a top-level `NUM_GPUS = <N>` constant; use `0` for CPU-only contract tests. Keep unit or contract tests lightweight, and attach clear reproduction steps or benchmarks for performance-sensitive changes. Run changed tests locally before opening a PR.

## Commit & Pull Request Guidelines

Recent history uses short imperative subjects with prefixes such as `feat:`, `fix:`, `[docker]`, and `[release]`. Follow that style and keep each commit focused. PRs should describe the problem, the fix, and how it was verified; link the issue when applicable. For infrastructure or performance work, include benchmark context and request the matching CI label, usually `run-ci-changed` or `run-ci-megatron`. Contributions are expected to stay within the repo’s stated scope: bug fixes, docs, and broadly verifiable RL infrastructure improvements.
