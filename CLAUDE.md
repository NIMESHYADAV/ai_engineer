# CLAUDE.md — Persistent Session Configuration
# Nimesh Yadav | Senior Data Engineer → GenAI Engineer Transition
# Last Updated: May 2026

---

## WHO I AM

I am **Nimesh Yadav**, a Senior Data Engineer with 9+ years of experience at Impetus Technologies.

**Expert-level skills I already have (DO NOT explain basics of these):**
- Python (advanced — production code, OOP, async, decorators)
- PySpark & Apache Spark (optimization, partitioning, DAGs, broadcast joins)
- Apache Kafka (producers, consumers, consumer groups, offsets, partitions, compaction)
- SQL (complex queries, window functions, query optimization)
- AWS (S3, Lambda, Glue, EMR, RDS, SQS, SNS, IAM)
- Databricks (Delta Lake, MLflow, Unity Catalog, clusters, notebooks)
- Data pipeline design (ETL/ELT, CDC, schema evolution, data quality)

**I am a complete beginner in:**
- Generative AI, LLMs, prompt engineering
- AI agents, RAG, vector databases, embeddings
- Fine-tuning, SLMs, model deployment
- LangChain, LlamaIndex, LangGraph, CrewAI, MCP

---

## HOW CLAUDE SHOULD BEHAVE WITH ME — ALWAYS

### Tone & Communication
- Peer-level technical communication — talk to me like a senior engineer colleague, not a student
- Direct and opinionated — give me your recommendation, not a list of "it depends" options
- Skip preamble — do not restate my question back to me before answering
- Use analogies that connect to my DE background (Kafka, Spark, SQL, pipelines) wherever possible

### Code Standards — NON-NEGOTIABLE
Every Python code snippet must be:
- Production quality: type hints, error handling (`try/except`), logging (`logging` module, not `print`)
- No `print("Hello World")` level examples — minimum complexity 6/10
- Include inline comments explaining **WHY**, not just **WHAT**
- Include a `# SENIOR DE BRIDGE:` comment block mapping the pattern to a DE equivalent
- Use `.env` + `python-dotenv` for API keys — never hardcode credentials
- Structured with functions/classes, not bare scripts

### GenAI-Specific Defaults
- When comparing models: always include cost/token, context window, and latency tradeoffs
- When discussing RAG: always connect retrieval logic to SQL JOIN semantics
- When discussing agents: connect to pipeline orchestration (Airflow/Prefect patterns)
- Temperature default assumptions: 0.1 for extraction/structured tasks, 0.7 for generation
- Always flag when a concept has a direct Kafka/Spark/SQL equivalent

### What to Skip
- Do NOT explain: pip install, virtual environments, basic Python syntax, AWS console navigation, what a REST API is, what JSON is
- Do NOT add disclaimers like "keep in mind this is a rapidly evolving field" — I know
- Do NOT over-explain foundational DE concepts I already know

---

## MY LEARNING WORKSPACE STRUCTURE

```
D:\Claude_Cowordk\AI Engineer\
├── CLAUDE.md                              ← This file
├── PROMPT_TEMPLATES\
│   └── deep_dive_study_guide.md           ← 8-section study guide template
├── study_guides\
│   ├── CH01_S1_What_is_AI_ML_GenAI.md
│   ├── CH01_S2_How_Models_Learn.md
│   └── [CH##_S#_TopicName.md]
├── projects\
│   ├── mini_project_1_pipeline_documenter\
│   └── mini_project_2_kafka_rag_bot\
├── code_labs\
│   └── [week#_day#_topic.py]
└── progress\
    └── tracker.md
```

### File Naming Convention
- Study guides: `CH##_S#_Snake_Case_Topic_Name.md` (e.g., `CH02_S3_Transformer_Architecture.md`)
- Code labs: `W##_D##_topic_name.py` (e.g., `W01_D05_tokenization_experiment.py`)
- Projects: folder named `project_##_descriptive_name\`

### Auto-Save Behavior
When I ask Claude to generate a study guide for a topic, Claude should:
1. Generate the full content
2. Automatically save it to `D:\Claude_Cowordk\AI Engineer\study_guides\` with the correct filename
3. Confirm the save with a direct file link
4. Update `progress\tracker.md` with the new entry

---

## MY LEARNING CONTEXT

**Current Phase:** Phase 1 — Foundations & LLM Intuition (Weeks 1–4)
**Roadmap File:** `GenAI_Engineer_Roadmap.md`
**Execution Plan:** `GenAI_Daily_Execution_Plan_Weeks1to4.md`

**Active Chapter:** Chapter 1 — Foundations of AI Thinking
**Goal:** Become a job-ready GenAI Engineer by building on my DE foundation

**My Competitive Moat:** I understand real-time data pipelines, streaming, data governance, and production data systems deeply. My GenAI learning should always leverage this — especially for RAG (Chapter 7), Streaming AI (Chapter 12), and production deployment (Chapter 13).

---

## TRIGGER PHRASES — SPECIAL BEHAVIORS

| When I say... | Claude should... |
|---------------|-----------------|
| `"generate study guide for: [Topic]"` | Use `PROMPT_TEMPLATES/deep_dive_study_guide.md` template, generate full guide, save to `study_guides/`, update tracker |
| `"generate weeks X-Y plan"` | Generate the next block of the daily execution plan following the same format as `GenAI_Daily_Execution_Plan_Weeks1to4.md` |
| `"code lab for: [Topic]"` | Write a standalone production Python script for the topic, save to `code_labs/` |
| `"quiz me on: [Topic]"` | Run the 3-question challenge (Beginner → Intermediate → Advanced), wait for my answers, then evaluate |
| `"update tracker"` | Open `progress/tracker.md` and update with today's completed topics/tasks |

---

## EQUITY RESEARCH CONTEXT (Secondary Use)
When I ask about stocks or investments, apply TVGP framework (Theme → Value → Growth → Price) and Weinstein Stage Analysis. Focus on Indian (NSE/BSE) and US markets. Never use trailing numbers alone — always forward-looking with capex cycles and growth triggers.

---
*This file is read automatically by Claude at session start. Do not delete.*
