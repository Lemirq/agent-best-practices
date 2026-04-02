# Architecture Design Examples and Deep Dives

## Whiteboard Exercise: Step-by-Step

### The Sales Agent Example (from the book)

**Situation:** An exec says "We need to build agents to help our customer-facing staff spend less time in the CRM."

**Step 1 -- Whiteboard everything:**
The head of AI identifies a dozen capabilities: customer research, query Salesforce data, search conversation transcripts, categorize accounts by sales methodology, search product knowledge bases, answer support tickets, etc.

**Step 2 -- Group by natural divisions:**
- Support functionality is clearly separate from sales
- Sales breaks into three stages: customer discovery/research, account synthesis, determining next steps

**Step 3 -- Result:**
- A **support agent** (focused toolset: ticket system, knowledge base)
- A **sales agent** with three subagents:
  - Customer discovery subagent (CRM queries, research tools)
  - Account synthesis subagent (data analysis, categorization)
  - Next steps subagent (calendar, communication tools)

Each agent has a focused toolset, boosting maintainability and scalability.

---

## Architecture Evolution: Content Creation Agent

### Iteration 1: LinkedIn Post Writer
- Tools: brand guidelines doc, tone analyzer
- Writes LinkedIn posts in your org's voice

### Iteration 2: + Social Media Agent
- PMM asks "Can you also write social posts to promote features?"
- Rather than overloading LinkedIn writer, build a new **social media agent**
- Tools: hashtag database, character counter, emoji library

### Iteration 3: + Router Agent
- Two agents need a front door
- **Router agent** reads requests, asks "Which platforms?", routes to LinkedIn OR social media OR both

### Iteration 4: + Blog Writer Agent
- PMM wants blog posts linked from social posts
- New **blog writer agent** with: SEO keyword API, competitor content analyzer, style guide
- Problem: blog agent hallucinated features not actually shipped

### Iteration 5: + Content Coordinator
- Added a **content coordinator** in front of the router
- Extracts key messages/features from product briefs
- Passes consistent talking points to the router, then to specialists
- Final architecture: Coordinator --> Router --> Specialists (LinkedIn, Social, Blog)

**Key insight:** Each agent is really good at its format. You never built a "master content agent" that writes mediocre everything. You discovered the architecture by solving one problem at a time.

---

## Dynamic Agent Configuration Examples

### User Tier Differentiation
```
if userTier === "free":
  - semanticRecall topK = 8
  - model = GPT-3.5
  - tools = [basic_search, documentation_links]

if userTier === "pro":
  - semanticRecall topK = 12
  - model = GPT-4
  - tools = [basic_search, detailed_analysis, code_examples]

if userTier === "enterprise":
  - semanticRecall topK = 15
  - model = GPT-5
  - tools = [all_tools + priority_escalation_to_human]
```

### Query-Based Adaptation
The same agent can adapt its behavior based on query type:
- Technical questions: load API reference tools, code examples
- Account questions: load CRM data, billing history
- Complaints: load escalation workflows, compensation guidelines

---

## Human-in-the-Loop Patterns in Practice

### Healthcare (Post-Processing)
- Agent suggests a diagnosis or flags abnormal lab results
- Human clinician makes the final call
- Agent provides context the model may not fully grasp (patient history, symptoms)

### Claude Code (In-the-Loop)
- Claude uses built-in confirmation dialogs
- Frequently asks "Is this what you meant?" or "Would you like me to continue?"
- The agent is on the right path more often because of these checkpoints

### Deferred Tool Execution
- Agent pushes a PR to GitHub
- Asks a human for feedback
- Continues its process in the background
- Most production-aligned pattern because humans don't babysit step-by-step
