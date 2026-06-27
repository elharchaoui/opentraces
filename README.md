# OpenTraces

**The open data commons for local LLM inference.**

Open-source LLMs are running on millions of devices worldwide — but all the valuable usage data (what tasks people use, which prompts work, failure modes, performance patterns) dies on the device. Meanwhile, closed-source providers silently collect this data to improve their models.

**OpenTraces changes that.** We're building a community-owned data commons where local LLM users can voluntarily contribute anonymized inference telemetry, creating a shared resource that benefits everyone.

---

## The Problem

When you run Llama 3, Gemma, or Mistral locally:
- No feedback loop exists from real-world usage to model improvement
- Researchers can't study how models actually perform in production
- Users can't see which models work best for their use cases
- The open-source ecosystem has zero telemetry data

Cloud providers have all this data. We're building the open alternative.

---

## What We Collect

**Metadata only — never raw prompts or responses:**
- Model name/version/quantization
- Token counts (input/output)
- Inference latency
- Hardware specs (GPU model, RAM, CPU)
- Task category (coding, summarization, Q&A, creative, etc.)
- Regeneration rates (quality signal)
- Error/failure patterns

Everything is opt-in, transparent, and privacy-first.

---

## Architecture

```
┌─────────────────┐
│   Edge Agent    │  ← Runs on your device (Ollama/llama.cpp hook)
│   (agent/)      │     Captures metadata, batches locally
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Privacy Layer   │  ← PII detection + k-anonymity + differential privacy
│ (privacy/)      │     Ensures no personal data leaves your device
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   Collector     │  ← Ingestion server (FastAPI/Go)
│   (collector/)  │     Validates, deduplicates, stores
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   Datasets      │  ← Monthly dumps to HuggingFace
│   (datasets/)   │     Public, anonymized, research-access tiers
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   Dashboard     │  ← Web explorer for the community
│   (dashboard/)  │     Visualize trends, compare models, explore insights
└─────────────────┘
```

---

## Components

### `agent/` — Edge Collector
Lightweight daemon that hooks into Ollama, llama.cpp, and other local inference engines. Captures metadata locally, batches it, and uploads periodically.

**Installation (one-liner):**
```bash
curl -fsSL https://opentraces.dev/install.sh | bash
opentraces init
opentraces start
```

### `privacy/` — Sanitization Layer
PII detection (NER-based, runs on-device), k-anonymity enforcement, and optional differential privacy noise injection. This is what makes the system trustworthy.

### `collector/` — Ingestion Server
Simple API that receives batched telemetry, validates it, and stores it in structured format (Parquet/DuckDB). Deployable anywhere.

### `datasets/` — Publisher
Scripts that package aggregated data into HuggingFace Datasets with multiple access tiers:
- **Tier 0**: Fully public aggregated statistics
- **Tier 1**: Anonymized traces (research access)
- **Tier 2**: Raw traces (trusted partners, data trust governance)

### `dashboard/` — Explorer
Web UI to visualize community insights: model usage patterns, hardware distribution, latency trends, task categories, failure modes.

### `sdk/` — Integration SDKs
Python and JavaScript SDKs for custom applications to report telemetry. OpenTelemetry-compatible.

---

## Privacy Model

**Your data, your choice:**
- 100% opt-in — nothing is collected unless you explicitly enable it
- No raw prompts or responses — metadata only
- PII detection runs locally before anything leaves your device
- k-anonymity: data is only published when it represents N+ users
- Differential privacy: statistical noise added to aggregated datasets
- Full transparency: open-source code, auditable pipeline

**What we never collect:**
- Raw prompts or completions
- IP addresses or device identifiers
- Personal files or content
- Anything that can identify you

---

## Roadmap

### Phase 1: MVP (Q3 2026)
- [ ] Edge agent for Ollama (captures metadata)
- [ ] Basic collector API
- [ ] First HuggingFace dataset dump
- [ ] Privacy layer (PII detection + k-anonymity)

### Phase 2: Community (Q4 2026)
- [ ] Dashboard v1
- [ ] llama.cpp integration
- [ ] Python SDK
- [ ] 1,000+ active devices

### Phase 3: Research (Q1 2027)
- [ ] Differential privacy implementation
- [ ] Research-access tier
- [ ] Academic partnerships
- [ ] 10,000+ active devices

### Phase 4: Impact (Q2 2027+)
- [ ] Data trust governance
- [ ] Federated learning experiments
- [ ] Model improvement insights
- [ ] Industry adoption

---

## Getting Started

**For users:**
```bash
# Install the edge agent
curl -fsSL https://opentraces.dev/install.sh | bash

# Initialize (interactive setup)
opentraces init

# Start collecting (opt-in, you control what's shared)
opentraces start
```

**For developers:**
```bash
# Clone the repo
git clone https://github.com/elharchaoui/opentraces.git
cd opentraces

# Install dependencies
pip install -e .

# Run the collector locally
python -m collector.server

# Run the dashboard
python -m dashboard.app
```

---

## Contributing

We welcome contributions! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

**Areas we need help with:**
- Edge agent development (Rust/Python)
- Privacy engineering (differential privacy, PII detection)
- Backend infrastructure (FastAPI, data pipelines)
- Frontend/dashboard (React/Astro)
- Documentation and community building

---

## Governance

OpenTraces is a community project. We're exploring data trust governance to ensure the commons remains open and accessible to everyone.

**Principles:**
- Open source (Apache 2.0)
- Open data (CDLA-Permissive for aggregated datasets)
- Community-governed
- No corporate gatekeeping

---

## FAQ

**Q: Is this like telemetry that companies use to spy on users?**  
A: No. This is 100% opt-in, open-source, and community-owned. You see exactly what's collected, and you control what's shared. The goal is to benefit the community, not a corporation.

**Q: What if someone uses my prompts for something bad?**  
A: We never collect raw prompts. Only metadata (model name, token counts, latency, task category). PII detection runs locally before anything leaves your device.

**Q: Can I see the data?**  
A: Yes! Aggregated datasets are published monthly on HuggingFace. The dashboard shows real-time community insights.

**Q: Who owns the data?**  
A: The community. Datasets are published under open licenses (CDLA-Permissive). No single entity controls the data.

**Q: How is this different from OpenTelemetry?**  
A: OpenTelemetry is a general observability standard. OpenTraces is specifically for LLM inference telemetry, with privacy-first design and community data sharing.

---

## License

Code: Apache 2.0  
Datasets: CDLA-Permissive 2.0

---

## Contact

- **GitHub Issues**: For bugs and feature requests
- **Discussions**: For questions and community chat
- **Email**: med.el.harchaoui@gmail.com

---

**Join us in building the open data commons for AI.**
