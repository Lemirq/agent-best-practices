# Multi-Agent Design: Implementation Examples

## Supervisor Pattern: Content Creation

```typescript
// Define specialist agents as tools

const copywriterTool = defineTool({
  name: "copywriter",
  description: "Writes initial content drafts based on a brief",
  parameters: { brief: z.string() },
  execute: async ({ brief }) => {
    const agent = new Agent({
      name: "Copywriter",
      instructions: "You are a skilled copywriter. Write engaging content based on the brief.",
      model: openai("gpt-4"),
    });
    const result = await agent.generate(brief);
    return result.text;
  },
});

const editorTool = defineTool({
  name: "editor",
  description: "Reviews and refines content for clarity, grammar, and tone",
  parameters: { content: z.string(), guidelines: z.string() },
  execute: async ({ content, guidelines }) => {
    const agent = new Agent({
      name: "Editor",
      instructions: `You are an editor. Review content against these guidelines: ${guidelines}`,
      model: openai("gpt-4"),
    });
    const result = await agent.generate(content);
    return result.text;
  },
});

// Supervisor coordinates the specialists
const publisherAgent = new Agent({
  name: "Publisher",
  instructions: `You are a publisher that coordinates content creation.
    1. First call the copywriter with the content brief
    2. Then use the editor to refine the output
    3. Review the final result and approve or request revisions`,
  model: openai("gpt-4"),
  tools: { copywriterTool, editorTool },
});
```

---

## Multi-Agent Topologies in Practice

### When to Use Each

```
SINGLE AGENT (start here)
  Use case: One focused task, < 10 tools
  Example: Customer support bot
  Complexity: Low
  Debugging: Easy

SUPERVISOR + SPECIALISTS
  Use case: Multiple separable sub-tasks
  Example: Content creation (writer + editor + publisher)
  Complexity: Medium
  Debugging: Medium (trace the delegation chain)

HIERARCHICAL
  Use case: Large, complex organizations
  Example: Full marketing department (social, blog, email, each with sub-specialists)
  Complexity: High
  Debugging: Hard (multiple levels to trace)

NETWORK (PEER)
  Use case: Consensus-based decisions
  Example: Code review (3 reviewers discuss and agree)
  Complexity: High
  Debugging: Very hard (non-linear communication)
```

---

## Control Flow: Plan-Then-Execute

### Code Generation Example (Replit/bolt.new Pattern)

```
Phase 1: Planning Agent
  Input: "Build a todo app with authentication"
  Output: Architecture plan
    - Tech stack: Next.js, Postgres, Clerk
    - Pages: /, /login, /dashboard
    - Models: User, Todo, List
    - API routes: CRUD for todos

  --> User reviews and approves plan

Phase 2: Code Manager Agent
  Input: Approved plan
  Actions:
    - Dispatches to Code Writer agent
    - Code Writer generates files
    - Code runs in sandbox
    - If errors: feeds error back to Code Writer
    - If success: moves to next file

Phase 3: Code Reviewer Agent
  Input: Generated code
  Actions:
    - Reviews for bugs, security issues
    - Suggests improvements
    - Approved code goes to user

Key insight: Each agent has different system prompts,
different tools, and different success criteria.
```

---

## Workflows as Tools

```typescript
// Define deterministic workflows
const dataProcessingWorkflow = createWorkflow({
  id: "data-processing",
  steps: [validateStep, transformStep, loadStep],
})
  .then(validateStep)
  .then(transformStep)
  .then(loadStep)
  .commit();

const reportGenerationWorkflow = createWorkflow({
  id: "report-generation",
  steps: [fetchDataStep, analyzeStep, formatStep],
})
  .then(fetchDataStep)
  .then(analyzeStep)
  .then(formatStep)
  .commit();

// Wrap workflows as tools for the agent
const processDataTool = defineTool({
  name: "process_data",
  description: "Validate, transform, and load data from a source",
  parameters: { source: z.string(), format: z.string() },
  execute: async ({ source, format }) => {
    const run = dataProcessingWorkflow.createRun();
    const result = await run.start({ source, format });
    return result;
  },
});

const generateReportTool = defineTool({
  name: "generate_report",
  description: "Fetch data, analyze it, and produce a formatted report",
  parameters: { topic: z.string(), dateRange: z.string() },
  execute: async ({ topic, dateRange }) => {
    const run = reportGenerationWorkflow.createRun();
    const result = await run.start({ topic, dateRange });
    return result;
  },
});

// Agent uses workflows as tools
const orchestratorAgent = new Agent({
  name: "Orchestrator",
  instructions: "You coordinate data operations. Use the appropriate workflow tool.",
  model: openai("gpt-4"),
  tools: { processDataTool, generateReportTool },
});
```

**Why this works**: The workflow guarantees the step order and structure. The agent just decides *which* workflow to call and *when*. Deterministic where it matters, intelligent where it helps.

---

## A2A Protocol Example

### Agent Card (/.well-known/agent.json)

```json
{
  "name": "Invoice Processing Agent",
  "description": "Processes and validates invoices",
  "url": "https://invoices.example.com/a2a",
  "capabilities": {
    "streaming": true,
    "pushNotifications": false
  },
  "authentication": {
    "schemes": ["oauth2", "apiKey"]
  },
  "skills": [
    {
      "id": "process-invoice",
      "name": "Process Invoice",
      "description": "Extract data from an invoice document"
    }
  ]
}
```

### Task Lifecycle

```
Client                          Server
  |                               |
  |-- POST /a2a (create task) --> |
  |                               | (status: submitted)
  |                               | (status: working)
  |<-- SSE: progress update ----- |
  |                               | (status: input-required)
  |<-- SSE: need more info ------ |
  |-- POST /a2a (provide input) ->|
  |                               | (status: working)
  |<-- SSE: task complete --------|
  |                               | (status: completed)
```

### MCP vs A2A Decision

```
Need to give an agent access to a tool/API?
  --> Use MCP (tool protocol)

Need two agents to collaborate across frameworks?
  --> Use A2A (agent protocol)

Building everything in one framework?
  --> Neither. Use native agent-to-agent calls.
```
