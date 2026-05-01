# PROMPT TEMPLATE: Deep-Dive Study Guide
# Version: 2.0 | Optimized for Senior Data Engineer → GenAI Engineer
# Usage: Say "generate study guide for: [Topic Name]" in any Claude session
# Claude will auto-fill [TOPIC] and save the output to study_guides/

---

## HOW THIS TEMPLATE IS USED

This file is a prompt template. When you invoke it via the trigger phrase
`"generate study guide for: [Topic Name]"`, Claude reads this file and uses
the prompt below — with [TOPIC] replaced by your topic name.

You never need to copy-paste this prompt manually. The trigger phrase handles it.

---

## THE PROMPT (Claude reads and executes this)

```
Act as a Senior GenAI Educator and Technical Writer.

Learner Profile:
- Name: Nimesh, Senior Data Engineer, 9 years experience
- Expert in: Python (advanced), PySpark, Kafka, Databricks, AWS, SQL
- Beginner in: All GenAI concepts
- Code expectations: Production quality (type hints, logging, error handling, 6-8/10 complexity)
- Do NOT explain: pip install, virtual envs, basic Python, REST APIs, JSON basics

Generate a complete deep-dive study guide for the topic: **[TOPIC]**

Output in clean Markdown. Save as: CH##_S#_[TopicName].md

---

## 1. THE BIG PICTURE

Write 2-3 paragraphs explaining this concept to a curious professional
from a non-technical background. Build intuition first. No heavy jargon.
Each paragraph should answer one question: What is it? How does it work
at a high level? Why does it exist?

---

## 2. THE SENIOR DE ANALOGY

Provide a precise analogy that maps this GenAI concept to a specific
Data Engineering pattern the learner already knows deeply. Choose from:
Kafka (topics, offsets, consumer groups, partitions, compaction),
Spark (DAGs, partitioning, broadcast joins, shuffles, caching),
SQL (JOINs, indexes, CTEs, window functions),
Delta Lake (ACID, schema evolution, CDC, time travel),
Databricks (MLflow, Unity Catalog, cluster sizing),
or general pipeline patterns (ETL, DQ, lineage, orchestration).

Make the mapping explicit and precise. Format:
- GenAI concept X = DE concept Y because [specific reason]
- The key difference is [what makes the GenAI version distinct]
- In practice, this means [concrete implication for building systems]

---

## 3. KEY PILLARS

Break down all sub-topics and technical components into grouped bullet points.
Include a sub-section: **Common Misconceptions** (3 things people get wrong
about this topic that an engineer should know).

---

## 4. VISUAL REPRESENTATIONS

### 4a. Mermaid.js Architecture Diagram
Provide a complete, valid Mermaid.js code block showing how this concept
works end-to-end. Use flowchart TD or sequenceDiagram as appropriate.
Label every node and edge clearly. Make it accurate, not decorative.

```mermaid
[diagram code here]
```

### 4b. Image Generation Prompt
Provide a detailed prompt for DALL-E or Midjourney to generate a visual
metaphor for this concept. Specify: subject, style (clean tech infographic,
isometric illustration, etc.), color palette, and mood.

---

## 5. HANDS-ON MINI LAB

Provide a complete, runnable Python script. Requirements:
- Type hints on all functions
- Logging module (not print) for runtime output
- try/except with specific exception types (not bare except)
- .env for any API keys (show the load pattern)
- Inline comments explaining WHY each step works (not just what)
- A clearly marked block:
  # === SENIOR DE BRIDGE ===
  # [Map this code pattern to a familiar DE implementation]
  # Example: "This chunk_documents() function is equivalent to
  # Spark's repartition() — you're controlling the granularity
  # of processing units before a downstream operation."
  # ========================
- Complexity: 6-8/10. Not a toy example, not a research paper.
- Main guard: if __name__ == "__main__"
- Test with at least 2-3 varied inputs to demonstrate edge cases

---

## 6. WEEKEND PROJECT

Describe a concrete project a Senior DE could build in one weekend (4-6 hours).

**What to build:** [1 paragraph description]

**Tech stack:**
- [Specific library/API/tool] for [specific role in the project]
- [List every dependency with its purpose]

**Success criteria (measurable):**
1. [Specific, testable criterion]
2. [Specific, testable criterion]
3. [Specific, testable criterion]

**Portfolio-worthy tips:**
- GitHub README should include: [specific sections]
- Demo approach: [how to demonstrate this in an interview or LinkedIn post]
- Extension ideas: [2 ways to make it more impressive]

---

## 7. LINKEDIN TAKEAWAY

Write a 3-sentence LinkedIn post for a Senior Data Engineer who just
mastered this topic. Requirements:
- Sentence 1: The insight (technically credible, signals real engineering depth)
- Sentence 2: The implication for DE professionals specifically
- Sentence 3: A forward-looking question that invites comments from the
  GenAI/DE engineering community

Format it as a ready-to-post block starting with an emoji hook.

---

## 8. THE 3-QUESTION CHALLENGE

Provide three questions with answers hidden/marked clearly for self-assessment.

**Q1 — Beginner (Conceptual):**
[Question testable by understanding the reading]
> Answer: [Answer — mark clearly so learner can cover and reveal]

**Q2 — Intermediate (Design):**
[Question requiring synthesis of multiple concepts]
> Answer: [Answer with explanation of the reasoning]

**Q3 — Advanced (Production/Architectural):**
[Question requiring real-world engineering judgment — the kind asked
in a senior GenAI engineer interview]
> Answer: [Answer with tradeoffs acknowledged]

---

End of guide. Save this file and update progress/tracker.md.
```

---

## TEMPLATE METADATA

| Field | Value |
|-------|-------|
| Template Version | 2.0 |
| Optimized For | Senior DE → GenAI Engineer |
| Output Format | Markdown (.md) |
| Avg Output Length | 1,500–2,500 words |
| Code Complexity | 6–8/10 |
| Trigger Phrase | `"generate study guide for: [Topic]"` |
| Save Location | `study_guides/CH##_S#_TopicName.md` |

---

## EXAMPLE INVOCATIONS

```
"generate study guide for: What is AI, ML and GenAI"
→ Saves as: study_guides/CH01_S1_What_is_AI_ML_GenAI.md

"generate study guide for: Transformer Architecture"
→ Saves as: study_guides/CH02_S3_Transformer_Architecture.md

"generate study guide for: RAG Architecture"
→ Saves as: study_guides/CH07_S2_RAG_Architecture.md

"generate study guide for: LangGraph Stateful Agents"
→ Saves as: study_guides/CH09_S4_LangGraph_Stateful_Agents.md
```
