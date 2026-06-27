# OpenTraces Edge Agent

Lightweight daemon that hooks into local LLM inference engines (Ollama, llama.cpp, etc.) to capture metadata.

## Status

🚧 **Under construction** — MVP in development.

## What it does

- Captures inference metadata: model name, token counts, latency, hardware info, task category
- Batches data locally (no per-request uploads)
- Sanitizes via the privacy layer before transmission
- Uploads periodically to the collector

## What it does NOT do

- Collect raw prompts or responses
- Send data without explicit opt-in
- Identify users or devices
