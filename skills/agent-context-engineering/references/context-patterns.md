# Context Engineering Deep Dives and Examples

## What is Context Engineering?

Coined by Andrej Karpathy in summer 2025, context engineering is both an art and a science. It encompasses:

- **Prompt engineering** (task descriptions, explanations, few-shot examples)
- **RAG** (embedding and retrieval)
- **Tool calling**
- **Agent state and history**

The art comes from human intuition about how LLMs work. The "model whisperers" have a big leg up here.

---

## Structured Context Pattern

One of the most effective patterns from the Pokemon agent benchmark (Google Gemini team). Instead of dumping everything into a flat context, assemble a structured object before each LLM call:

```javascript
const context = {
  goal: " ",           // ~100 tokens - what the agent is trying to do
  returnFormat: "...",  // ~200 tokens - expected output structure
  warnings: ".....",    // ~300 tokens - known pitfalls and constraints
  contextDump: "....."  // ~9,000 tokens - relevant retrieved information
};
```

This approach increased accuracy from 34% to reliably over 90% because:
- The model knows exactly what it's trying to do (goal)
- It knows what format to return (returnFormat)
- It has the relevant pitfalls front-loaded (warnings)
- Only relevant context is included, not everything (contextDump)

---

## Parallelization Decision Tree

```
Should I parallelize this task?

1. Are the subtasks truly independent?
   - No shared state needed?
   - No coordination between subtasks?
   - No ordering dependencies?

   If ALL yes --> Safe to parallelize
   If ANY no  --> Keep sequential (single-threaded linear agent)

2. Can incompatible outputs be detected?
   - Will I know if Subagent A and B conflict?
   - Can I validate before combining?

   If yes --> Parallelize with validation step
   If no  --> Keep sequential

3. Is the time savings worth the quality risk?
   - How much faster is parallel execution?
   - How often do conflicts occur?
   - How costly is a bad merge?
```

---

## Context Sharing Between Subagents

### What to Share

**Minimum (often insufficient):**
- Action taken: "I made a red button"
- Result: "Button component created"

**Better (recommended):**
- Full user request that started the chain
- Research/reasoning the subagent did
- Decisions made and why
- User approval or feedback received
- The output itself

### Implementation Approaches

1. **Sequential with full context pass-through:**
   - Subagent 1 completes, full trace goes to Subagent 2
   - Subagent 2 sees everything Subagent 1 saw and did
   - Most reliable, but slower

2. **Parallel with shared document:**
   - Both subagents write to a shared specification document
   - Parent agent checks for conflicts before combining
   - Faster, but requires conflict detection

3. **Parallel with checkpoint reviews:**
   - Parent agent periodically checks subagent progress
   - Can redirect if outputs are diverging
   - Good balance of speed and quality

---

## Context Failure Mode Prevention Checklist

### Before Each Agent Step
- [ ] Is the context relevant to THIS step? (prevents confusion)
- [ ] Does new context contradict existing context? (prevents clash)
- [ ] Have previous hallucinations been corrected? (prevents poisoning)
- [ ] Is total context under your quality threshold? (prevents rot)
- [ ] Is the signal-to-noise ratio acceptable? (prevents distraction)

### Context Compression Strategies Compared

| Strategy | Pros | Cons | Best For |
|----------|------|------|----------|
| Compress every step | Clean context always | Overhead per step, may lose details | Short, predictable workflows |
| Compress at threshold | Efficient, only when needed | Sudden quality shift at threshold | Long-running tasks |
| Prune oldest | Simple, preserves recent work | Loses early decisions | Tasks where recent context matters most |
| Recursive summarization | Handles very long contexts | Complex, slow, lossy | Research tasks with large data |
| Post-process tool calls | Targets biggest token consumers | Tool-specific logic needed | Agents with search/retrieval tools |
| Agent-boundary summarization | Clean hand-offs | Summarization quality varies | Multi-agent architectures |

### What NOT to Compress
- User's original goal/request
- Key decisions and their rationale
- Error states that haven't been resolved
- Constraints and requirements
- Approved outputs that downstream steps depend on

---

## Error Feeding Best Practices

### The Error Feedback Loop
```
1. Agent generates code
2. Code is executed
3. If error:
   a. Feed error message + code + relevant context back to agent
   b. Agent generates fix
   c. Execute again
   d. Repeat (with retry limit!)
4. If success:
   a. Continue to next step
```

### Common Repeated Error Patterns to Put in Prompts
If you notice your agent hitting the same error pattern repeatedly, add it to the system prompt so it doesn't waste turns rediscovering the fix:

```markdown
## Known Issues
- When using the X API, always include the `api_version` header. Without it, you'll get a 400 error.
- The database uses snake_case column names, not camelCase.
- File paths on this system use forward slashes, even on Windows.
```

### Retry Limits
- Set a maximum number of retries (typically 3-5)
- If the error persists after retries, escalate to the user or try a fundamentally different approach
- Don't let the agent loop indefinitely on the same error
