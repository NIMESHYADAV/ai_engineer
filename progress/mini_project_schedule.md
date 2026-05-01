# 🏗️ Mini-Project Schedule — Skills-Driven Design
# Nimesh Yadav | GenAI Engineer Learning Journey
# Logic: Projects fire when skill combinations reach critical mass — not on a fixed calendar

---

## Design Philosophy

A mini-project weekend is NOT triggered by "2 weeks have passed."
It is triggered by: **"I now know enough distinct skills that combining them produces
something genuinely non-trivial and portfolio-worthy."**

Each project must satisfy all four criteria:
1. **Synthesis** — requires 3+ distinct skills working together
2. **Usefulness** — solves a real problem you or a colleague would actually use
3. **Demonstrability** — has a clear demo (CLI, API endpoint, or output artifact)
4. **Progressive** — each project is a superset of the previous one's complexity

Weekend Sundays without a mini-project are designated **Capstone Exercises** —
deeper, harder implementations of the week's hardest topic. Full 2 hours, production
quality, but scoped to one concept, not a synthesis.

---

## Full Project Schedule (Weeks 1–14)

---

### WEEK 2 SUNDAY → 🔬 Capstone Exercise (NOT a Mini-Project)

**Why not a project yet:** You only have Prompt Engineering + basic API calls.
That's one skill category. Not enough to synthesize.

**Capstone Exercise: "Production Prompt Engineering Toolkit"**

Skills applied: Ch.3 (all sections) + Ch.4 (first API calls)

**What to build (2 hours):**
A Python module `prompt_toolkit.py` with:
- A `PromptTemplate` class that holds role, task, format, constraints as separate
  fields and assembles them with a `render(variables: dict) -> str` method
- A `PromptTester` class that runs the same template at 5 temperatures and logs
  variance in output (measures how sensitive your prompt is to temperature)
- 3 pre-built templates: (1) DE code reviewer, (2) log error classifier,
  (3) SQL query explainer
- All outputs written to a structured JSON log file

**Why this matters:** You're not building a "project" — you're building a tool
you will actually reuse in every project that follows.
Save to: `code_labs/W02_D14_prompt_toolkit.py`

---

### WEEK 4 SUNDAY → 🏗️ Mini-Project #1

**Skills accumulated by now:**
- Ch.1–2: LLM intuition, tokenization, transformer understanding
- Ch.3: Full prompt engineering (zero-shot, few-shot, CoT, system prompts)
- Ch.4: Production API client (streaming, retry, cost optimization, multi-turn)
- Ch.5: Multimodal — vision (images) + audio (Whisper)
- Ch.6: Embeddings, semantic search, vector DBs, chunking

**Synthesis trigger:** You can now call APIs, engineer prompts, handle multimodal
inputs, AND do semantic retrieval. First time these combine into something real.

---

**🏗️ Mini-Project #1: "Intelligent Data Pipeline Incident Analyzer"**

**The Problem It Solves:**
You receive a Slack alert at 2am — a Spark job failed. You have: the error log,
a screenshot of the Databricks job graph, and a voice memo you recorded explaining
what you think went wrong. Today you debug manually. This tool automates triage.

**What It Does:**
1. Accepts three inputs: (a) a text error log, (b) a screenshot of the job/graph,
   (c) an audio file of your verbal description (optional)
2. Transcribes the audio (Whisper), analyzes the screenshot (Vision API),
   parses the log (text)
3. Semantically searches a ChromaDB knowledge base of known error patterns
   (pre-loaded with common Spark/Kafka/Databricks failure patterns)
4. Generates a structured incident report: Root Cause (likely/possible),
   Affected Components, Recommended Fix, Similar Past Incidents, Severity Score
5. Outputs to both terminal and a timestamped Markdown file in `incidents/`

**Skills Combined:**
| Skill | From | Role in Project |
|-------|------|----------------|
| System prompt engineering | Ch.3 | Shapes the incident report output format |
| Streaming API response | Ch.4 | Streams the report generation in real-time |
| Error handling + retry | Ch.4 | Production-grade API client |
| Vision API | Ch.5 | Analyzes the job graph screenshot |
| Whisper transcription | Ch.5 | Converts voice memo to text |
| Embeddings + ChromaDB | Ch.6 | Semantic search over known error patterns |
| Chunking strategy | Ch.6 | Chunks the error log intelligently |

**Tech Stack:**
- `anthropic` or `openai` SDK — primary LLM
- `openai.audio.transcriptions` — Whisper for voice memo
- `chromadb` — local vector store for error pattern knowledge base
- `PyMuPDF` or `Pillow` — image handling
- `python-dotenv` — secrets
- `argparse` — CLI interface

**Success Criteria:**
1. Given a real Spark OOM error log, identifies the root cause correctly
2. Given a Databricks job DAG screenshot, describes the pipeline structure accurately
3. Retrieves at least 1 genuinely relevant similar incident from the knowledge base
   (not just keyword match — semantic similarity)
4. Full incident report generated in < 30 seconds

**Portfolio Value:**
This project demonstrates the complete Phase 1–2 skill stack in one real use case
that every DE hiring manager immediately understands. The README should include:
- Architecture diagram (Mermaid)
- Sample input (anonymized log) + sample output (incident report)
- Performance benchmark (latency, cost per analysis)

Save to: `projects/mini_project_1_incident_analyzer/`

---

### WEEK 6 SUNDAY → 🏗️ Mini-Project #2

**New skills accumulated since Project #1:**
- Ch.7: Advanced RAG (re-ranking, hybrid search, metadata filtering, RAGAS eval)
- Ch.8: AI Agents — tool use, function calling, ReAct loop, MCP basics
- Ch.9 partial: LangChain/LlamaIndex basics

**Synthesis trigger:** You can now build agents that use tools AND do RAG.
That's autonomous behavior with knowledge grounding — a qualitative leap.

---

**🏗️ Mini-Project #2: "Autonomous Data Pipeline Health Agent"**

**The Problem It Solves:**
Instead of you checking dashboards, the agent monitors your pipeline ecosystem,
detects anomalies, retrieves relevant runbooks from a knowledge base, and
proposes remediation — all autonomously.

**What It Does:**
1. Agent has 4 tools: (a) `check_job_status(job_id)` — simulated Databricks API,
   (b) `search_runbooks(query)` — RAG over your runbook documents,
   (c) `get_error_history(job_id, days)` — simulated error log retrieval,
   (d) `generate_incident_report(findings)` — calls Project #1's report generator
2. Given a natural language question like "Why did the customer_360 pipeline fail
   this morning and what should I do?", the agent autonomously calls tools in
   the right sequence, reasons over the results, and produces an answer
3. Uses hybrid search (keyword + semantic) for runbook retrieval
4. Evaluates its own RAG retrieval quality using RAGAS metrics

**New Skills Combined (on top of Project #1):**
| New Skill | From | Role in Project |
|-----------|------|----------------|
| Function/tool calling | Ch.8 | Agent's 4 tools |
| ReAct reasoning loop | Ch.8 | Agent decides which tool to call next |
| Advanced RAG (hybrid) | Ch.7 | Runbook retrieval with re-ranking |
| RAGAS evaluation | Ch.7 | Self-measuring retrieval quality |
| MCP server concept | Ch.8 | Structure the tool server properly |

Save to: `projects/mini_project_2_pipeline_health_agent/`

---

### WEEK 8 SUNDAY → 🏗️ Mini-Project #3

**New skills accumulated since Project #2:**
- Ch.9: LangGraph (stateful workflows), CrewAI (multi-agent), framework patterns
- Ch.10: Fine-tuning concepts, LoRA/QLoRA, Hugging Face fine-tune run
- Ch.11: SLMs, Ollama local deployment, quantization, privacy-first AI

**Synthesis trigger:** You can now orchestrate multi-agent systems AND run
local models. This unlocks privacy-sensitive enterprise use cases.

---

**🏗️ Mini-Project #3: "Multi-Agent Code Review System (Local + Private)"**

**The Problem It Solves:**
Your company can't send proprietary PySpark code to OpenAI's API for review.
This system runs entirely locally using SLMs — zero data leaves your machine.

**What It Does:**
A LangGraph-orchestrated multi-agent system with 3 specialized local agents:
1. `SecurityAgent` — reviews code for injection risks, credential exposure,
   insecure patterns. Runs on local Llama 3.2 via Ollama.
2. `PerformanceAgent` — reviews for Spark anti-patterns (`.collect()` on large
   datasets, missing partitioning, cartesian joins). Runs on local Phi-4.
3. `DocumentationAgent` — generates docstrings and inline comments.
   Runs on local Mistral 7B.
LangGraph orchestrates the workflow: all 3 agents run in parallel on the same
code, their outputs are merged by a `SynthesizerAgent`, and a final review
report is produced with severity ratings and fix suggestions.

**New Skills Combined:**
| New Skill | From | Role in Project |
|-----------|------|----------------|
| LangGraph state machine | Ch.9 | Orchestrates the 3-agent workflow |
| Multi-agent coordination | Ch.9 | Parallel agent execution + synthesis |
| Ollama local deployment | Ch.11 | All models run locally |
| SLM selection | Ch.11 | Right model for right agent task |
| Fine-tuning intuition | Ch.10 | Understanding why Phi-4 is better for reasoning |

Save to: `projects/mini_project_3_local_code_reviewer/`

---

### WEEK 10 SUNDAY → 🏗️ Mini-Project #4

**New skills accumulated since Project #3:**
- Ch.12: Kafka → AI pipelines, streaming embeddings, CDC for vector DB updates,
  data governance, PII handling, EU AI Act basics

**Synthesis trigger:** Real-time data engineering meets GenAI. This is your
unique moat as a DE — nobody from a software background can build this as
naturally as you can.

---

**🏗️ Mini-Project #4: "Real-Time Knowledge Base Updater"**

**The Problem It Solves:**
Your RAG system from Project #2 goes stale — runbooks change, new incidents
happen, documentation gets updated. This pipeline keeps the vector DB current
in near-real-time without manual re-indexing.

**What It Does:**
1. A Kafka producer simulates document update events (new runbook, updated
   procedure, resolved incident) publishing to a `doc_updates` topic
2. A Kafka consumer reads events, chunks and embeds new/updated documents,
   and upserts them into ChromaDB (handling document versioning correctly)
3. A change detection layer identifies when a document has meaningfully
   changed (semantic diff using cosine distance) vs trivially changed
   (typo fix) — only re-embeds on meaningful changes
4. A governance layer: detects and masks PII before embedding,
   logs all ingestion events with lineage metadata,
   flags documents that contain sensitive patterns for human review

**New Skills Combined:**
| New Skill | From | Role in Project |
|-----------|------|----------------|
| Kafka consumer pipeline | Ch.12 | Real-time document ingestion |
| Streaming embeddings | Ch.12 | Embed on arrival, not in batches |
| CDC patterns for vector DB | Ch.12 | Handle updates/deletes correctly |
| PII detection + masking | Ch.12 | Governance layer before embedding |
| Data lineage logging | Ch.12 | Audit trail for every vector upsert |

Save to: `projects/mini_project_4_realtime_kb_updater/`

---

### WEEK 12 SUNDAY → 🏗️ Mini-Project #5

**New skills accumulated since Project #4:**
- Ch.13: System design, latency/accuracy tradeoffs, caching, observability
- Ch.14: RAGAS evaluation, LangSmith/Braintrust, prompt injection security,
  hallucination reduction, EU AI Act compliance

**Synthesis trigger:** You can now evaluate, monitor, and harden your systems.
Time to revisit your best project and make it production-grade.

---

**🏗️ Mini-Project #5: "Production Hardening of Project #2"**

**The Problem It Solves:**
Project #2 (Pipeline Health Agent) was a great prototype. This weekend you
make it production-ready: evaluated, monitored, secured, and cost-tracked.

**What It Does (additions on top of Project #2):**
1. **Evaluation layer:** Run RAGAS on the runbook retrieval — faithfulness,
   answer relevance, context precision metrics logged to a JSON report
2. **Observability:** Integrate LangSmith (or a local equivalent) — every
   agent step, tool call, and LLM response is traced with latency + cost
3. **Security hardening:** Add prompt injection detection before any user
   input reaches the agent. Test with 10 adversarial inputs.
4. **Caching layer:** Semantic caching — if a new query is > 0.92 cosine
   similar to a cached query, return cached answer (saves API cost)
5. **Cost dashboard:** A simple CLI report showing: total tokens consumed
   this week, cost by model, most expensive query types, cache hit rate

**New Skills Combined:**
| New Skill | From | Role in Project |
|-----------|------|----------------|
| RAGAS evaluation | Ch.14 | Measures RAG quality quantitatively |
| LangSmith tracing | Ch.14 | Full observability on agent behavior |
| Prompt injection defense | Ch.14 | Security hardening |
| Semantic caching | Ch.13 | Cost optimization |
| Cost tracking | Ch.13 | Production cost visibility |

Save to: `projects/mini_project_5_production_hardening/`

---

### WEEKS 13–14 → 🎯 Capstone Project (Not a Mini-Project)

This is the full-portfolio culmination — all 14 weeks combined.
Details in `GenAI_Engineer_Roadmap.md` Chapter 15.

---

## Summary Table

| Weekend | Week | Type | Project Name | Skills Synthesized |
|---------|------|------|-------------|-------------------|
| Wk 2 Sun | 2 | Capstone Exercise | Prompt Toolkit | Ch.3 + Ch.4 basics |
| Wk 4 Sun | 4 | 🏗️ Mini-Project #1 | Incident Analyzer | Ch.3+4+5+6 |
| Wk 6 Sun | 6 | 🏗️ Mini-Project #2 | Pipeline Health Agent | Ch.7+8+9 partial |
| Wk 8 Sun | 8 | 🏗️ Mini-Project #3 | Local Code Reviewer | Ch.9+10+11 |
| Wk 10 Sun | 10 | 🏗️ Mini-Project #4 | Real-Time KB Updater | Ch.12 + all prior |
| Wk 12 Sun | 12 | 🏗️ Mini-Project #5 | Production Hardening | Ch.13+14 on P#2 |
| Wk 13–14 | 14 | 🎯 Capstone | Full Portfolio System | Everything |

---

## The Progressive Architecture

Notice that Projects #1 through #5 are not independent — they form a system:

```
Project #1: Incident Analyzer (core multimodal + RAG engine)
     ↓
Project #2: Adds agent orchestration + tool use on top of P#1
     ↓
Project #3: Goes fully local/private — different architecture branch
     ↓
Project #4: Adds real-time data pipeline feeding Project #2's knowledge base
     ↓
Project #5: Hardens Project #2 with eval, monitoring, security, caching
     ↓
Capstone:   All five integrated into one deployable system
```

By Week 14, your "5 projects" are actually one cohesive, production-grade
AI system built incrementally. That's a far stronger portfolio story than
5 disconnected demos.

---
*Last updated: May 2026*
