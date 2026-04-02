# Memory Design: Implementation Examples

## Short-Term Memory Strategies

### Sliding Window

Keep the most recent N messages:

```typescript
const MAX_MESSAGES = 20;

function getRecentMessages(history: Message[]): Message[] {
  if (history.length <= MAX_MESSAGES) return history;
  // Always keep the system message + last N messages
  return [history[0], ...history.slice(-MAX_MESSAGES)];
}
```

### Summarization

When context gets long, summarize older messages:

```typescript
async function compressHistory(messages: Message[]): Message[] {
  if (tokenCount(messages) < THRESHOLD) return messages;

  const oldMessages = messages.slice(0, -KEEP_RECENT);
  const recentMessages = messages.slice(-KEEP_RECENT);

  const summary = await generateText({
    model,
    prompt: `Summarize this conversation, preserving key facts,
             decisions, and user preferences:\n${formatMessages(oldMessages)}`,
  });

  return [
    { role: "system", content: `Previous conversation summary: ${summary}` },
    ...recentMessages,
  ];
}
```

---

## Long-Term Memory Implementation

### What to Store

```typescript
interface UserMemory {
  userId: string;
  preferences: {
    communicationStyle: "formal" | "casual";
    timezone: string;
    language: string;
  };
  facts: Array<{
    fact: string;
    source: "user_stated" | "inferred";
    confidence: number;
    timestamp: Date;
  }>;
  pastDecisions: Array<{
    decision: string;
    context: string;
    timestamp: Date;
  }>;
}
```

### Injection Pattern

```typescript
async function buildContext(userId: string, currentQuery: string) {
  const memory = await db.getUserMemory(userId);

  const systemPrompt = `
    ${BASE_SYSTEM_PROMPT}

    ## User Context
    - Communication preference: ${memory.preferences.communicationStyle}
    - Timezone: ${memory.preferences.timezone}

    ## Known Facts About This User
    ${memory.facts.map(f => `- ${f.fact}`).join("\n")}

    ## Relevant Past Decisions
    ${memory.pastDecisions.slice(-5).map(d => `- ${d.decision}`).join("\n")}
  `;

  return systemPrompt;
}
```

---

## Semantic Recall Implementation

### Full Pipeline

```typescript
import { embed, embedMany } from "ai";
import { PgVector } from "@mastra/rag";

// 1. Setup
const pgVector = new PgVector(process.env.POSTGRES_CONNECTION_STRING);
await pgVector.createIndex("conversations", 1536);

// 2. Store messages (after each conversation turn)
async function storeMessage(message: string, metadata: object) {
  const { embedding } = await embed({
    value: message,
    model: openai.embedding("text-embedding-3-small"),
  });

  await pgVector.upsert("conversations", {
    embeddings: [embedding],
    metadata: [{ text: message, ...metadata }],
  });
}

// 3. Recall similar messages (before each LLM call)
async function recall(query: string, topK = 10) {
  const { embedding } = await embed({
    value: query,
    model: openai.embedding("text-embedding-3-small"),
  });

  const results = await pgVector.query("conversations", embedding, { topK });
  return results.map(r => r.metadata.text);
}

// 4. Use in agent
async function agentResponse(userMessage: string) {
  const relevantMemories = await recall(userMessage);

  const response = await generateText({
    model,
    system: `${systemPrompt}\n\nRelevant past interactions:\n${relevantMemories.join("\n")}`,
    messages: currentConversation,
  });

  await storeMessage(userMessage, { role: "user", timestamp: new Date() });
  await storeMessage(response.text, { role: "assistant", timestamp: new Date() });

  return response;
}
```

### Tuning Parameters

| Parameter | Default | Effect |
|-----------|---------|--------|
| topK | 10 | More = broader recall, more tokens used |
| threshold | 0.7 | Higher = stricter matching, fewer but more relevant results |
| recencyWeight | 0.2 | Higher = prefer recent memories over old ones |

---

## MCP Tool Design

### Good Tool Definition

```typescript
const customerLookupTool = defineTool({
  name: "customer_lookup",
  description: "Look up a customer by email address. Returns account details including subscription status, billing history, and support tier.",
  parameters: {
    email: { type: "string", description: "Customer's email address" },
  },
  async execute({ email }) {
    const customer = await db.customers.findByEmail(email);
    if (!customer) {
      return { error: "No customer found with that email. Please verify the email address." };
    }
    return {
      name: customer.name,
      plan: customer.plan,
      status: customer.status,
      supportTier: customer.supportTier,
    };
  },
});
```

### Bad Tool Definition (Avoid)

```typescript
// Too vague - agent won't know when to call it
const tool = defineTool({
  name: "do_stuff",
  description: "Does things",
  parameters: { input: { type: "string" } },
  // ...
});
```

### MCP Server Example

```typescript
import { MCPServer } from "@mastra/mcp";

const server = new MCPServer({
  name: "Customer Service",
  version: "1.0.0",
  tools: {
    customerLookupTool,
    createTicketTool,
    updateSubscriptionTool,
  },
});

await server.startStdio();
```

### MCP Client Example

```typescript
import { MCPClient } from "@mastra/mcp";

const mcp = new MCPClient({
  servers: {
    customerService: {
      url: new URL("http://localhost:1234/sse"),
    },
  },
  timeout: 30000,
});

const agent = new Agent({
  name: "Support Agent",
  instructions: "You help customers with their accounts.",
  model: openai("gpt-4"),
  tools: await mcp.getTools(),
});
```
