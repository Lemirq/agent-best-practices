# Skill Summaries and Cross-References

## Dependency Graph

```
agent-prompting-patterns (1)
    |
    v
agent-memory-design (2)
    |
    v
agent-architecture-design (3)
    |
    +---------------------------+---------------------------+
    |                           |                           |
    v                           v                           v
agent-workflow-graphs (4)   agent-context-engineering (5)  agent-rag-pipeline (6)
    |                           |                           |
    +---------------------------+---------------------------+
    |
    v
agent-multi-agent-design (7)
    |
    v
agent-eval-workflow (8)
    |
    v
agent-security-patterns (9)
```

## Skill Summaries

### 1. agent-prompting-patterns

**Source:** Principles of Building AI Agents (Part I + Ch 7)

**Topics covered:**
- System prompt anatomy (role, constraints, format, context, examples)
- Structured output with Zod/JSON schemas
- Few-shot prompting (2-5 examples for pattern demonstration)
- Many-shot prompting (10-100+ for classification tasks)
- Agent UX: confirmations, transparency, streaming, error communication

**Key files:**
- `SKILL.md` -- Core patterns and decision framework
- `references/prompting-examples.md` -- System prompt templates, schema patterns, UX patterns

---

### 2. agent-memory-design

**Source:** Principles of Building AI Agents (Ch 5-6 + Part III)

**Topics covered:**
- The agent loop (receive input → LLM → tool call or respond → repeat)
- Short-term memory (conversation history, sliding window, summarization)
- Long-term memory (persistent facts/preferences across sessions)
- Working memory (scratchpad for multi-step tasks)
- Semantic recall (vector embeddings for conceptual similarity search)
- Tool design principles (clear names, focused scope, helpful errors)
- MCP protocol (servers, clients, when to use it)
- Tool ecosystem (web scraping, search, integrations, code execution)

**Key files:**
- `SKILL.md` -- Memory types, semantic recall, tool/MCP overview
- `references/memory-implementation.md` -- Code examples for all memory types, MCP server/client

---

### 3. agent-architecture-design

**Source:** Patterns for Building AI Agents (Part I, Chapters 1-4)

**Topics covered:**
- Whiteboarding agent capabilities (list → group → rank)
- Evolving architecture iteratively (start with one agent, split when needed)
- Dynamic agents (runtime adaptation based on user tier/context)
- Human-in-the-loop (in-the-loop, post-processing, deferred tool execution)

**Key files:**
- `SKILL.md` -- Four patterns with decision framework
- `references/architecture-examples.md` -- Sales agent breakdown, content creation evolution, HITL examples

---

### 4. agent-workflow-graphs

**Source:** Principles of Building AI Agents (Part IV, Chapters 12-16)

**Topics covered:**
- Four workflow primitives (branching, chaining, merging, conditions)
- Suspend/resume for human-in-the-loop approvals
- Streaming updates (tokens, step transitions, partial results)
- Observability and tracing with OpenTelemetry
- Tracing UI patterns (trace view, I/O inspection, call metadata)
- Eval integration in tracing UIs

**Key files:**
- `SKILL.md` -- Primitives, suspend/resume, streaming, tracing overview
- `references/workflow-examples.md` -- Code examples for each primitive, tracing setup

---

### 5. agent-context-engineering

**Source:** Patterns for Building AI Agents (Part II, Chapters 5-9)

**Topics covered:**
- Parallelize carefully (prefer single-threaded when tasks have dependencies)
- Sharing context between subagents (full trace, not just summaries)
- Five context failure modes (poisoning, distraction, confusion, clash, rot)
- Structured context pattern (goal, returnFormat, warnings, contextDump)
- Context compression strategies (every step, at threshold, prune oldest, recursive)
- Feeding errors into context for self-correction

**Key files:**
- `SKILL.md` -- Five failure modes, compression strategies, decision framework
- `references/context-patterns.md` -- Structured context pattern, parallelization decision tree, compression comparison

---

### 6. agent-rag-pipeline

**Source:** Principles of Building AI Agents (Part V, Chapters 17-20)

**Topics covered:**
- RAG decision tree (try simpler alternatives first)
- Full pipeline: chunking → embedding → indexing → querying → reranking → synthesis
- Chunking strategies (recursive, character, token-aware, format-specific)
- Vector database selection (pgvector, Pinecone, Chroma)
- Hybrid queries with metadata filtering
- Alternatives: agentic RAG, ReAG (reasoning-augmented), full context loading

**Key files:**
- `SKILL.md` -- Pipeline overview, alternatives, decision framework
- `references/rag-implementation.md` -- Complete code example, chunking comparison, vector DB comparison

---

### 7. agent-multi-agent-design

**Source:** Principles of Building AI Agents (Part VI, Chapters 21-26)

**Topics covered:**
- Six topologies (single, network, supervisor, supervisor-as-tools, hierarchical, custom)
- The supervisor pattern (specialists wrapped as tools)
- Control flow (plan-then-execute, milestone checkpoints)
- Workflows as tools (deterministic processes the agent can invoke)
- Combining patterns (planning → coding → reviewing agents)
- A2A protocol (Google's agent-to-agent communication standard)
- MCP vs A2A (tools vs agents)

**Key files:**
- `SKILL.md` -- Topologies, supervisor pattern, A2A overview
- `references/multi-agent-examples.md` -- Supervisor code, topology decision guide, A2A lifecycle

---

### 8. agent-eval-workflow

**Source:** Patterns for Building AI Agents (Part III, Chapters 10-17)

**Topics covered:**
- Classifying failure modes (data quality, reasoning, domain rules)
- Three metric types (accuracy, domain-specific outcomes, human team metrics)
- Cross-referencing failures with business metrics for prioritization
- Building eval test suites (synthetic → production data progression)
- SME labeling (domain experts, not developers, judge domain correctness)
- Creating versioned datasets from production data
- LLM-as-judge evaluation (binary/categorical grading, not numerical)

**Key files:**
- `SKILL.md` -- Eval workflow overview, eight patterns
- `references/eval-templates.md` -- Failure mode template, metrics template, LLM-as-judge prompt, SME labeling workflow

---

### 9. agent-security-patterns

**Source:** Patterns for Building AI Agents (Part IV, Chapters 18-21)

**Topics covered:**
- The lethal trifecta (private data + untrusted content + exfiltration = vulnerability)
- Input processors for content sanitization
- Sandboxing code execution (fast spin-up, resource limits, isolation)
- Granular access control (planning mode, per-tool-call auth, OAuth for agents)
- Input guardrails (prompt injection, jailbreaking, PII detection)
- Output guardrails (hallucination, data leakage, toxicity)
- Streaming-aware guardrail design

**Key files:**
- `SKILL.md` -- Four security patterns, decision framework
- `references/security-implementation.md` -- Lethal trifecta diagram, sandbox requirements, guardrail pipeline, security audit checklist

---

## Topic Cross-References

Some topics appear in multiple skills from different angles:

| Topic | Primary Skill | Also Mentioned In |
|-------|--------------|-------------------|
| Streaming | agent-workflow-graphs | agent-prompting-patterns (UX) |
| Human-in-the-loop | agent-architecture-design | agent-workflow-graphs (suspend/resume) |
| Error handling | agent-context-engineering | agent-prompting-patterns (UX), agent-workflow-graphs (tracing) |
| Tool design | agent-memory-design | agent-multi-agent-design (workflows as tools) |
| Evals | agent-eval-workflow | agent-workflow-graphs (tracing integration) |
| Prompt injection | agent-security-patterns | agent-prompting-patterns (guardrails in prompts) |
| Parallelization | agent-context-engineering | agent-workflow-graphs (branching), agent-multi-agent-design (topologies) |
| Context management | agent-context-engineering | agent-rag-pipeline (retrieval quality), agent-prompting-patterns (system prompt design) |
