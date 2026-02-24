# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is **ai-playground**, a collection of standalone Python example scripts demonstrating OpenAI and Anthropic API usage. There is no web server, database, or deployable application — each subdirectory under `openai_examples/` and `anthropic_examples/` contains an independent `main.py` script.

### Running scripts

All scripts are run via Poetry:
```bash
poetry run python openai_examples/01_basic/main.py
```

### Required environment variables

Scripts require API keys set as environment variables (see `README.md` for details):
- `OPENAI_API_KEY` — required by most `openai_examples/` scripts
- `ANTHROPIC_API_KEY` — required by `anthropic_examples/` scripts
- `PROMPTLAYER_API_KEY` — required by scripts using PromptLayer (e.g., `06_promptlayer`, `07_prompt_templates`, `08_scoring`, `14_*`, `15_*`, and `anthropic_examples/`)

### Caveats

- `poetry install --no-root` is needed because `pyproject.toml` sets `packages = []` (no installable root package). Running `poetry install` without `--no-root` produces a non-fatal error but all dependencies are still installed.
- The `promptlayer` and `langchain` packages emit `SyntaxWarning` messages on Python 3.12 due to invalid escape sequences in their source. These are harmless third-party warnings.
- There are no automated tests, linting, or CI/CD configured in this repository.
- `openai_examples/11_evaluations/` appears incomplete (no Python script).
- `openai_examples/12_large_text_summary/` references a local `ants.pdf` that is not included in the repo.
