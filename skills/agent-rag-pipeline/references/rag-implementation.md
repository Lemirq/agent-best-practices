# RAG Pipeline: Implementation Examples

## Complete RAG Pipeline

```typescript
import { Mastra } from "@mastra/core";
import { MDocument, PgVector } from "@mastra/rag";
import { embedMany, embed } from "ai";
import { openai } from "@ai-sdk/openai";

// 1. Initialize
const pgVector = new PgVector(process.env.POSTGRES_CONNECTION_STRING);
const mastra = new Mastra({ vectors: { pgVector } });

// 2. Chunk documents
const doc = MDocument.fromText("Your text content here...");
const chunks = await doc.chunk({
  strategy: "recursive",
  size: 512,
  overlap: 50,
});

// 3. Generate embeddings
const { embeddings } = await embedMany({
  values: chunks.map(chunk => chunk.text),
  model: openai.embedding("text-embedding-3-small"),
});

// 4. Create index and store
await pgVector.createIndex("embeddings", 1536);
await pgVector.upsert(
  "embeddings",
  embeddings,
  chunks.map(chunk => ({ text: chunk.text })),
);

// 5. Query
const query = "Insert user query here";
const { embedding } = await embed({
  value: query,
  model: openai.embedding("text-embedding-3-small"),
});

const results = await pgVector.query("embeddings", embedding);
const relevantContext = results
  .map(result => result?.metadata?.text)
  .join("\n\n");

// 6. Synthesize response
const completion = await openai("gpt-4o").generate(
  `Please answer the following question:
  ${query}

  Based on this context: ${relevantContext}
  If the context lacks sufficient information, please state that explicitly.`
);

console.log(completion.text);
```

---

## Chunking Strategies Compared

| Strategy | How It Works | Best For |
|----------|-------------|----------|
| **Recursive** | Splits by paragraphs, then sentences, then words | General purpose (start here) |
| **Character-based** | Fixed character count splits | Simple, predictable chunks |
| **Token-aware** | Splits by token count | When token budget matters |
| **Markdown** | Splits on headers, code blocks | Documentation, READMEs |
| **HTML** | Splits on tags, sections | Web content |
| **JSON** | Splits on object boundaries | Structured data |
| **LaTeX** | Splits on sections, equations | Academic papers |

### Chunk Size Guidelines

```
Too small (< 128 tokens):
  - Fragments lose context
  - "The revenue was $5M" without knowing which quarter

Right size (256-1024 tokens):
  - Complete thoughts preserved
  - Good retrieval precision
  - Start with 512 and adjust

Too large (> 2048 tokens):
  - Too much noise in each chunk
  - Retrieval becomes imprecise
  - Wastes context window budget
```

### Overlap Window

```
Without overlap:
  Chunk 1: "...the quarterly revenue report showed"
  Chunk 2: "a 15% increase in Q3 compared to Q2."
  (Concept split across chunks -- retrieval may miss the connection)

With 50-token overlap:
  Chunk 1: "...the quarterly revenue report showed a 15% increase"
  Chunk 2: "report showed a 15% increase in Q3 compared to Q2."
  (Both chunks contain the complete concept)
```

---

## Vector Database Comparison

### pgvector (Postgres Extension)

**Pros**: No new infrastructure if you have Postgres; SQL queries + vector search
**Cons**: Performance at very large scale; manual optimization needed
**Best for**: Teams already using Postgres

```sql
-- Setup
CREATE EXTENSION vector;
CREATE TABLE documents (
  id SERIAL PRIMARY KEY,
  content TEXT,
  embedding vector(1536)
);
CREATE INDEX ON documents USING ivfflat (embedding vector_cosine_ops);

-- Query
SELECT content, 1 - (embedding <=> $1) AS similarity
FROM documents
ORDER BY embedding <=> $1
LIMIT 10;
```

### Pinecone (Hosted)

**Pros**: Nice UI, managed service, good docs, metadata filtering
**Cons**: Another service to manage, cost at scale
**Best for**: New projects, teams without existing DB preference

### Chroma (Open Source)

**Pros**: Easy local setup, Python-native, good for prototyping
**Cons**: Not as battle-tested at production scale
**Best for**: Prototyping, local development

---

## Hybrid Queries

Combine vector similarity with metadata filtering:

```typescript
// Vector search + metadata filter
const results = await pgVector.query("embeddings", queryEmbedding, {
  topK: 10,
  filter: {
    category: "technical_docs",
    createdAfter: "2025-01-01",
    language: "en",
  },
});
```

---

## Alternatives Decision Matrix

### Full Context Loading

```
When to use:
  - Corpus < 100K tokens (fits in context)
  - Simplicity is priority
  - Highest reliability needed

Implementation:
  const allContent = await loadAllDocuments();
  const response = await generateText({
    model: "claude-3-opus",
    system: `Answer based on this documentation:\n${allContent}`,
    prompt: userQuery,
  });
```

### Agentic RAG

```
When to use:
  - Data is structured and queryable
  - Agent needs to compute exact answers (not search text)
  - You can build focused tools

Implementation:
  Give agent tools like:
  - queryDatabase(sql) -- run SQL queries
  - calculateMetrics(params) -- compute financial metrics
  - lookupEntity(id) -- fetch specific records

  Agent reasons about which tools to use to answer the question.
```

### ReAG (Reasoning-Augmented Generation)

```
When to use:
  - Need highest retrieval quality
  - Can afford async pre-processing
  - Have complex, interconnected documents

Process:
  1. Take each document chunk
  2. Generate 10x annotations at high temperature
  3. Check for consensus among annotations
  4. Extract entities, relationships, cross-references
  5. Store enriched chunks in vector DB
  6. Regular RAG query now returns richer results
```

---

## RAG Quality Checklist

- [ ] Same embedding model for indexing and querying?
- [ ] Chunk size tested and tuned (not just default)?
- [ ] Overlap window prevents concept splitting?
- [ ] Hybrid queries used where metadata is available?
- [ ] Reranking applied to topK results?
- [ ] "I don't know" response when context is insufficient?
- [ ] Tried simpler alternatives (full context, agentic RAG) first?
- [ ] Eval dataset for retrieval quality?
