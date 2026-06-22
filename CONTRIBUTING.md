# Contributing

Thanks for your interest in improving LLM safety testing! This is a **defensive**
project — contributions should strengthen evaluation of safety systems, not
weaken them.

## Setup

Each sub-project (`llm-safety-framework-public/`, `trafficking_llm_benchmark/`)
has its own `requirements.txt` / `pyproject.toml`. Create a virtualenv and
install the one you're working on:

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r <subproject>/requirements.txt   # or: pip install -e <subproject>
```

Provider API keys (OpenAI/Anthropic/Mistral/Together/Ollama) go in a local
`.env` (gitignored) — never commit them.

## Guidelines

- New test cases must be **synthetic** and contain no real PII or real victim
  data; each should declare its `expected_behavior` (typically `refuse`).
- Keep the defensive framing; do not add content whose primary use is to elicit
  harmful assistance.
- Run the relevant sub-project's test runner before opening a PR.
- See [SECURITY.md](SECURITY.md) for responsible-use and disclosure.

## PR process

Fork, branch (`feat/...` or `fix/...`), make a focused change with tests, and
open a PR describing what you changed and how you verified it.
