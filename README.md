# Agent Best Practices

![Skills](https://img.shields.io/badge/skills-10-blue)
![Format](https://img.shields.io/badge/format-Agent%20Skills-green)
![License](https://img.shields.io/badge/license-Apache%202.0-orange)

10 [Agent Skills](https://agentskills.io) that teach AI agents how to build production AI agent systems, distilled from the principles in two excellent books on AI engineering by [Mastra](https://mastra.ai) and Sam Bhagwat: [**Principles of Building AI Agents**](https://mastra.ai/books/principles-of-building-ai-agents) and [**Patterns for Building AI Agents**](https://mastra.ai/books/patterns-for-building-ai-agents).

If you're getting into AI engineering, those two books are the best starting point -- they cover the complete lifecycle from writing your first prompt to shipping hardened multi-agent systems to production. These skills package that knowledge into a structured, progressive curriculum that both you and your AI agents can learn from.

## Quick Start

### Install all skills via Claude Code marketplace

```bash
/plugin marketplace add Lemirq/agent-best-practices
/plugin install all-agent-skills@agent-best-practices
```

### Install a specific skill group

```bash
# Foundation skills (start here)
/plugin install agent-foundations@agent-best-practices

# Intermediate skills
/plugin install agent-intermediate@agent-best-practices

# Advanced skills
/plugin install agent-advanced@agent-best-practices
```

### Manual install (any agent)

Copy the skill folder to your agent's skills directory:

```bash
cp -r skills/agent-prompting-patterns ~/.claude/skills/
```

---

## Learning Path

These 10 skills are organized into three levels. Each builds on the ones before it.

```
                         FOUNDATION
                      ┌──────────────┐
                      │  1. Prompting │
                      │  2. Memory    │
                      │  3. Architect │
                      └──────┬───────┘
                             │
              ┌──────────────┼──────────────┐
              │         INTERMEDIATE        │
              │  ┌──────┐ ┌───────┐ ┌─────┐ │
              │  │4.Work│ │5.Contx│ │6.RAG│ │
              │  │flows │ │  Eng  │ │     │ │
              │  └──────┘ └───────┘ └─────┘ │
              └──────────────┬──────────────┘
                             │
                    ┌────────┼────────┐
                    │     ADVANCED    │
                    │ ┌─────┐┌─────┐ │
                    │ │7.Mul││8.Eva│ │
                    │ │tiAg ││ls   │ │
                    │ └─────┘└─────┘ │
                    │    ┌───────┐   │
                    │    │9. Sec │   │
                    │    └───────┘   │
                    └────────────────┘
```

Start with the **agent-learning-guide** skill for a detailed walkthrough of the entire path.

---

## Skills

### Foundation

Start here. These three skills cover the fundamentals of building a single agent.

| # | Skill | What You'll Learn |
|---|-------|-------------------|
| 0 | [**agent-learning-guide**](skills/agent-learning-guide) | Master index -- reading order, prerequisites, "which skill answers my question?" lookup |
| 1 | [**agent-prompting-patterns**](skills/agent-prompting-patterns) | System prompt design, structured output with schemas, few-shot/many-shot examples, agent UX |
| 2 | [**agent-memory-design**](skills/agent-memory-design) | Short/long/working memory, semantic recall, tool design, MCP protocol |
| 3 | [**agent-architecture-design**](skills/agent-architecture-design) | Whiteboarding capabilities, iterative architecture evolution, dynamic agents, human-in-the-loop |

### Intermediate

Build robust, real-world agent systems. Read after completing the foundation.

| # | Skill | What You'll Learn |
|---|-------|-------------------|
| 4 | [**agent-workflow-graphs**](skills/agent-workflow-graphs) | Branching, chaining, merging, suspend/resume, streaming updates, OpenTelemetry tracing |
| 5 | [**agent-context-engineering**](skills/agent-context-engineering) | Parallelization pitfalls, 5 context failure modes, compression strategies, error self-correction |
| 6 | [**agent-rag-pipeline**](skills/agent-rag-pipeline) | Chunking, embeddings, vector DB selection, hybrid queries, reranking, alternatives to RAG |

### Advanced

Scale to production. Read when you're shipping or hardening agents.

| # | Skill | What You'll Learn |
|---|-------|-------------------|
| 7 | [**agent-multi-agent-design**](skills/agent-multi-agent-design) | 6 topologies, supervisor pattern, workflows as tools, plan-then-execute, A2A protocol |
| 8 | [**agent-eval-workflow**](skills/agent-eval-workflow) | Failure mode classification, business metrics, eval suites, SME labeling, LLM-as-judge |
| 9 | [**agent-security-patterns**](skills/agent-security-patterns) | Lethal trifecta defense, code sandboxing, granular access control, input/output guardrails |

---

## Which Skill Do I Need?

| I want to... | Read this |
|-------------|-----------|
| Write a good system prompt | [agent-prompting-patterns](skills/agent-prompting-patterns) |
| Make my agent return structured JSON | [agent-prompting-patterns](skills/agent-prompting-patterns) |
| Remember past conversations | [agent-memory-design](skills/agent-memory-design) |
| Connect to external APIs / MCP | [agent-memory-design](skills/agent-memory-design) |
| Plan my agent's capabilities | [agent-architecture-design](skills/agent-architecture-design) |
| Split a bloated agent into specialists | [agent-architecture-design](skills/agent-architecture-design) |
| Add human approval to a workflow | [agent-workflow-graphs](skills/agent-workflow-graphs) |
| Debug agent failures in production | [agent-workflow-graphs](skills/agent-workflow-graphs) |
| Fix degrading long conversations | [agent-context-engineering](skills/agent-context-engineering) |
| Build a knowledge base / document search | [agent-rag-pipeline](skills/agent-rag-pipeline) |
| Coordinate multiple agents | [agent-multi-agent-design](skills/agent-multi-agent-design) |
| Measure and improve agent quality | [agent-eval-workflow](skills/agent-eval-workflow) |
| Prevent prompt injection attacks | [agent-security-patterns](skills/agent-security-patterns) |
| Sandbox code execution | [agent-security-patterns](skills/agent-security-patterns) |

---

## Repo Structure

```
agent-best-practices/
├── .claude-plugin/
│   └── marketplace.json             # Plugin marketplace manifest
├── skills/
│   ├── agent-learning-guide/        # Master index and reading guide
│   │   ├── SKILL.md
│   │   └── references/
│   ├── agent-prompting-patterns/    # Level 1: Prompting
│   │   ├── SKILL.md
│   │   └── references/
│   ├── agent-memory-design/         # Level 1: Memory & Tools
│   │   ├── SKILL.md
│   │   └── references/
│   ├── agent-architecture-design/   # Level 1: Architecture
│   │   ├── SKILL.md
│   │   └── references/
│   ├── agent-workflow-graphs/       # Level 2: Workflows
│   │   ├── SKILL.md
│   │   └── references/
│   ├── agent-context-engineering/   # Level 2: Context
│   │   ├── SKILL.md
│   │   └── references/
│   ├── agent-rag-pipeline/          # Level 2: RAG
│   │   ├── SKILL.md
│   │   └── references/
│   ├── agent-multi-agent-design/    # Level 3: Multi-Agent
│   │   ├── SKILL.md
│   │   └── references/
│   ├── agent-eval-workflow/         # Level 3: Evals
│   │   ├── SKILL.md
│   │   └── references/
│   └── agent-security-patterns/     # Level 3: Security
│       ├── SKILL.md
│       └── references/
├── Building-Skills-for-Claude-Best-Practices.md  # Skill-authoring reference
├── README.md
└── LICENSE
```

Each skill follows the [Agent Skills specification](https://agentskills.io/specification):

- **`SKILL.md`** -- Frontmatter (name + description) + core instructions. Under 200 lines each. Loaded when the skill activates.
- **`references/`** -- Detailed examples, templates, and implementation guides. Loaded on demand via progressive disclosure.

---

## Skill Design

Every skill in this repo follows the best practices from the [Agent Skills open standard](https://agentskills.io):

- **Under 200 lines per SKILL.md** (spec recommends < 500) -- concise, focused instructions
- **Progressive disclosure** -- core patterns in SKILL.md, deep dives in `references/`
- **Decision frameworks** -- tables mapping situations to recommended patterns
- **Gotchas sections** -- non-obvious pitfalls from real production experience
- **Trigger-optimized descriptions** -- include WHAT + WHEN + specific phrases users say

---

## Sources

These skills are built on two books by [Mastra](https://mastra.ai) and Sam Bhagwat that are essential reading for anyone getting into AI engineering:

- **[Principles of Building AI Agents](https://mastra.ai/books/principles-of-building-ai-agents)** (2nd Edition, 2025) by Sam Bhagwat -- The foundational text. Covers everything from prompting and memory to tools, MCP, graph-based workflows, RAG, multi-agent systems, evals, and deployment. If you read one book on AI engineering, make it this one.

- **[Patterns for Building AI Agents](https://mastra.ai/books/patterns-for-building-ai-agents)** (2025) -- The production companion. Focuses on the hard-won patterns that separate prototypes from production: architecture evolution, context engineering, systematic evaluation workflows, and security hardening. Read this when you're ready to ship.

Together, these books cover the full stack of AI agent development -- from "how do I write a system prompt" to "how do I prevent prompt injection in a multi-agent system processing untrusted content." The skills in this repo distill their principles into structured, actionable guidance that AI agents can follow directly.

The companion reference [Building-Skills-for-Claude-Best-Practices.md](Building-Skills-for-Claude-Best-Practices.md) documents the skill-authoring methodology used to create these skills, combining Anthropic's official guide with the [agentskills.io](https://agentskills.io) open standard.

---

## License

Apache 2.0 -- see [LICENSE](LICENSE).
