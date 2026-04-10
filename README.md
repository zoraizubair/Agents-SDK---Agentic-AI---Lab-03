# Lab 03: Ollama with OpenAI Agents SDK

This lab shows how to run OpenAI Agents SDK workflows locally using Ollama.

You will learn three practical integration patterns:

1. Direct model override (simplest)
2. Custom ModelProvider (reusable)
3. LiteLLM integration (multi-provider)

## Project Structure

```text
.
├── main.py
├── pyproject.toml
├── README.md
└── notebook/
    └── 03_ollama_with_agents_sdk.ipynb
```

## Prerequisites

- Python 3.10+
- Ollama installed and running
- One local model pulled that supports tool calling

Recommended Ollama models:

- `qwen2.5-coder:3b`
- `qwen2.5:7b`
- `llama3.1:8b`

## Setup

Install dependencies from the project root:

```powershell
uv sync
```

If Ollama is not installed yet:

- Download from: https://ollama.com

Pull at least one model:

```powershell
ollama pull qwen2.5:7b
```

Verify Ollama and available models:

```powershell
ollama list
curl http://localhost:11434/v1/models
```

## Run the Lab Notebook

Open and run cells in order:

- `notebook/03_ollama_with_agents_sdk.ipynb`

Important notes while running cells:

- Keep `set_tracing_disabled(True)` enabled for local-only usage.
- Ensure model names exactly match output from `ollama list`.
- In notebooks, use `await Runner.run(...)` instead of sync runner helpers.

## Common Issues

- **Connection refused**
	- Cause: Ollama is not running.
	- Fix: Start Ollama and retry.

- **Model not found**
	- Cause: Model tag mismatch or model not pulled.
	- Fix: Run `ollama list` and use the exact tag.

- **400 Bad Request on tool use**
	- Cause: Model does not support tool calling.
	- Fix: Switch to a tool-capable model (for example `qwen2.5:7b`).

- **OPENAI_API_KEY related error**
	- Cause: Tracing path defaults.
	- Fix: Keep tracing disabled for this local lab.

## What This Lab Demonstrates

- Local Agents SDK execution with Ollama via OpenAI-compatible endpoint
- Reusable model configuration patterns for multi-agent projects
- LiteLLM path for provider flexibility
- A practical structured-output example (resume analyzer)

## Next Step

After finishing this notebook, continue to the next lab focused on tool patterns with the Agents SDK.
