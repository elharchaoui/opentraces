# OpenTraces Privacy Layer

PII detection, k-anonymity enforcement, and differential privacy for inference telemetry.

## Status

🚧 **Under construction** — MVP in development.

## Components

- **PII Detector**: NER-based (GLiNER), runs on-device, strips personal info before batching
- **k-Anonymity Gate**: Only emits data points representing N+ users
- **DP Noise Injector**: Optional differential privacy for aggregated datasets
