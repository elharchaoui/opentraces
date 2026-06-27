# OpenTraces Collector

Ingestion server that receives batched telemetry from edge agents.

## Status

🚧 **Under construction** — MVP in development.

## What it does

- Receives batched, privacy-sanitized telemetry
- Validates schema and deduplicates
- Stores in structured format (Parquet/DuckDB)
- Feeds the dataset publisher
