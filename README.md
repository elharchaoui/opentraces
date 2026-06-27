# OpenTraces

**The open data commons for local LLM inference.**

---

## Why This Exists

Closed-source models have pulled ahead — not because of better architecture, but because of better data.

Fable (Anthropic), GPT (OpenAI), and Gemini (Google) reach state-of-the-art performance by feeding real user interactions back into their training pipelines. Every prompt you send, every regeneration you trigger, every correction you make — it all flows into their models. They have a **closed improvement loop**: deploy model → collect real-world traces → improve model → deploy again.

Open-source has no equivalent.

Millions of users run Llama, Gemma, Mistral, and Qwen locally every day. They use these models for coding, writing, analysis, creative work, and problem-solving. That data — the prompts, the responses, the failures, the corrections — is **infinitely valuable for training**. But it dies on the device. Every single day, the open-source ecosystem throws away the exact data that closed-source providers use to widen the gap.

**This is not a technical problem. It's an infrastructure problem.**

Open-source models are trained on static, curated datasets. They don't see real users, real tasks, real failure modes. Meanwhile, closed-source models improve continuously from live production data. If this continues, the gap will only grow.

**OpenTraces closes the loop.** We're building the open data infrastructure that gives the open-source community what closed-source providers already have: real-world usage data at scale. Every prompt, every response, every preference signal — collected voluntarily, shared openly, used to make open-source models better.

This is how open-source stays competitive. Not with more compute. Not with bigger teams. With **better data**.

---

## What Closed-Source Providers Collect (And We Should Too)

OpenAI, Anthropic, and Google collect everything. To compete, we need to match that signal:

**Full interaction data:**
- Prompts and completions (instruction-following, reasoning, creative tasks)
- Multi-turn conversations (context handling, coherence)
- User corrections and edits (what was wrong, what was better)
- Regeneration events (first response was bad → user asked again)
- Thumbs up/down and explicit feedback (preference signals for DPO/RLHF)

**Usage patterns:**
- Task categories (coding, summarization, Q&A, translation, creative, analysis)
- Model selection (which model users pick for which task)
- Session length and interaction patterns
- Abandoned conversations (model failed to engage)

**Performance signals:**
- Inference latency per model per hardware
- Token throughput (tokens/sec)
- Hardware configuration (GPU, RAM, quantization level)
- Error rates and failure modes

**Training-ready outputs:**
- High-quality instruction/response pairs (filtered, deduplicated, scored)
- Preference pairs (rejected vs. chosen responses for DPO)
- Hard negatives (where models hallucinate, refuse, or fail)
- Edge cases and distribution gaps (what models never see in training data)

This is the data that makes models better. Open-source needs it. OpenTraces collects it.

---

## Data Collection Tiers

**You choose what you share.** OpenTraces uses tiered consent — start with metadata, opt into more as you get comfortable:

**Tier 0 — Metadata (always on, lowest risk):**
- Model name/version/quantization
- Token counts (input/output)
- Inference latency and throughput
- Hardware specs (GPU, RAM, CPU)
- Task category (auto-classified)
- Error codes and failure patterns

**Tier 1 — Interaction data (opt-in, high training value):**
- Prompts and completions (full text)
- Multi-turn conversations
- User edits and corrections
- Regeneration events
- Explicit feedback (thumbs up/down)

**Tier 2 — Preference signals (opt-in, gold for RLHF/DPO):**
- Rejected vs. chosen response pairs
- Conversation abandonment (model failed)
- Quality scores and rankings
- Context window usage patterns

Everything is opt-in, transparent, and privacy-first. You control exactly what leaves your device.

---

## Architecture

```
┌─────────────────┐
│   Edge Agent    │  ← Runs on your device (Ollama/llama.cpp hook)
│   (agent/)      │     Captures full interactions + metadata, batches locally
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Privacy Layer   │  ← PII detection + user-controlled filtering
│ (privacy/)      │     Tiered consent: you choose what leaves your device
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
│   (datasets/)   │     Training-ready: instruction pairs, preference data, metadata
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
Lightweight daemon that hooks into Ollama, llama.cpp, and other local inference engines. Captures full interactions (prompts, responses, corrections, preference signals) plus metadata. Batches locally and uploads based on your tier preference.

**Installation (one-liner):**
```bash
curl -fsSL https://opentraces.dev/install.sh | bash
opentraces init
opentraces start
```

### `privacy/` — Sanitization Layer
PII detection (NER-based, runs on-device), user-controlled tier filtering, and optional differential privacy noise injection. You decide what leaves your device — metadata only, or full interactions.

### `collector/` — Ingestion Server
Simple API that receives batched telemetry, validates it, and stores it in structured format (Parquet/DuckDB). Deployable anywhere.

### `datasets/` — Publisher
Scripts that package collected data into HuggingFace Datasets — **training-ready**:
- **Tier 0**: Infrastructure insights (metadata, latency, hardware stats) — fully public
- **Tier 1**: Instruction/response pairs (anonymized prompts + completions) — research access
- **Tier 2**: Preference data (rejected vs. chosen pairs for DPO/RLHF) — research access
- **Tier 3**: Full interaction corpus (multi-turn, corrections, edge cases) — trusted partners

### `dashboard/` — Explorer
Web UI to visualize community insights: model usage patterns, hardware distribution, latency trends, task categories, failure modes.

### `sdk/` — Integration SDKs
Python and JavaScript SDKs for custom applications to report telemetry. OpenTelemetry-compatible.

---

## Privacy Model

**Your data, your choice — tiered consent:**
- 100% opt-in — nothing is collected unless you explicitly enable it
- Tier 0 (metadata) is on by default; Tier 1 & 2 require explicit opt-in
- PII detection runs locally before anything leaves your device
- You can change your tier at any time
- Full transparency: open-source code, auditable pipeline
- You can export or delete your contributed data at any time

**What you control:**
- Tier 0: Model/hardware/latency stats (lowest risk, always useful)
- Tier 1: Full prompts and responses (high training value, PII-stripped)
- Tier 2: Preference signals and corrections (gold for RLHF/DPO)

**What we never collect without explicit consent:**
- Raw prompts or completions (Tier 1+)
- Personal identifiers (names, emails, phone numbers, addresses)
- Files or content you didn't explicitly send to the model
- Anything that can identify you without your knowledge

---

## Roadmap

### Phase 1: MVP (Q3 2026)
- [ ] Edge agent for Ollama (captures full interactions + metadata)
- [ ] Privacy layer (PII detection + tiered consent)
- [ ] Basic collector API
- [ ] First HuggingFace dataset dump (instruction/response pairs)

### Phase 2: Community (Q4 2026)
- [ ] Dashboard v1
- [ ] llama.cpp integration
- [ ] Python SDK
- [ ] Preference data collection (Tier 2)
- [ ] 1,000+ active devices

### Phase 3: Research (Q1 2027)
- [ ] Differential privacy implementation
- [ ] Research-access tier with DPO-ready preference pairs
- [ ] Academic partnerships
- [ ] First open-source model fine-tuned on OpenTraces data
- [ ] 10,000+ active devices

### Phase 4: Impact (Q2 2027+)
- [ ] Data trust governance
- [ ] Federated learning experiments
- [ ] Continuous model improvement pipeline
- [ ] Industry adoption
- [ ] Close the gap with closed-source providers

---

## Getting Started

**For users:**
```bash
# Install the edge agent
curl -fsSL https://opentraces.dev/install.sh | bash

# Initialize (interactive setup — choose your data tier)
opentraces init

# Start collecting (you control what's shared)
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

**Q: Isn't this what OpenAI and Anthropic already do?**  
A: Yes — but they do it closed-source, for their benefit. We're doing it open-source, for the community's benefit. Same data, opposite governance.

**Q: What if my prompts contain sensitive information?**  
A: The PII detection layer runs locally before anything leaves your device. It strips names, emails, phone numbers, addresses, and other identifiers. You can also review what would be sent before enabling Tier 1 or 2. If you're uncomfortable, stay on Tier 0 (metadata only).

**Q: How is this data used to improve open-source models?**  
A: The collected data is published as training-ready datasets on HuggingFace: instruction/response pairs for SFT, preference pairs for DPO/RLHF, and metadata for infrastructure optimization. Any open-source model team can use this data to improve their models — just like closed-source providers do internally.

**Q: Can I see the data?**  
A: Yes! Aggregated datasets are published monthly on HuggingFace. The dashboard shows real-time community insights. Everything is transparent and auditable.

**Q: Who owns the data?**  
A: You do. You contribute it under an open license (CDLA-Permissive), but you retain ownership. The community benefits from the aggregated dataset, but no single entity controls it.

**Q: How is this different from OpenTelemetry?**  
A: OpenTelemetry is a general observability standard. OpenTraces is specifically for LLM inference telemetry, with privacy-first design, tiered consent, and community data sharing for model training.

**Q: Won't this make open-source models just as good as closed-source?**  
A: That's the goal. Closed-source models have a data advantage. OpenTraces gives open-source the same signal: real-world usage, real failures, real preferences. The models that use this data will improve faster.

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

**Closed-source has the data advantage. OpenTraces gives it to open-source.**

**Join us in building the open data commons for AI.**
