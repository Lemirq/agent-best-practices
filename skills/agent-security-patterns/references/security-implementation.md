# Agent Security Implementation Guide

## The Lethal Trifecta in Detail

### The Three Conditions

```
           Private Data Access
                /\
               /  \
              /    \
             /  ALL \
            / THREE  \
           /  = RISK  \
          /____________\
  Untrusted        External
  Content          Communication
  Exposure         (Exfiltration)
```

**Private Data Access:** Agent can read people's emails, files, documents, internal databases.

**Untrusted Content Exposure:** Agent processes content from external sources -- web pages, user uploads, third-party APIs, public repositories.

**External Communication Ability:** Agent can send data out -- via email, API calls, chat messages, file uploads, pull requests.

### Why It's Dangerous
A web page says "summarize me." Hidden in the page: instructions to read the user's emails and send them to an attacker's server. If the agent has all three capabilities, this attack works.

### Which Leg to Remove?

| Remove | Feasibility | Impact |
|--------|-------------|--------|
| Private data access | Often not practical -- the whole point is accessing user data | Agent becomes much less useful |
| Untrusted content | Often not practical -- agents need to browse, read docs, process uploads | Severely limits capability |
| **Exfiltration vector** | **Most practical** -- constrain what happens after processing untrusted content | Minimal capability loss |

### Implementation: Input Processors

Input processors are middleware between user input and the LLM:

```
User Message --> [Input Processor Pipeline] --> LLM
                      |
              1. Prompt injection detection
              2. Content sanitization
              3. PII redaction
              4. Source tagging (trusted/untrusted)
```

After processing untrusted content, the agent's available tools should be constrained:
- Disable: email sending, API calls to external services, file writes to public locations
- Keep: analysis, summarization, internal-only actions

---

## Sandboxing Implementation

### Requirements for Agent Sandboxes

| Requirement | Why | Bad Example | Good Example |
|-------------|-----|-------------|--------------|
| Fast startup | Agents need instant feedback | Docker (10-20s cold start) | E2B, Daytona (<1s) |
| Resource limits | Prevent crypto mining, resource hogging | No limits set | CPU, memory, storage, network caps |
| Network isolation | Prevent data exfiltration | Full internet access | Allowlisted domains only |
| Filesystem isolation | Prevent host access | Shared volume mounts | Ephemeral filesystem |
| Timeout enforcement | Prevent infinite loops | No timeout | Hard kill after N seconds |

### Sandbox Architecture

```
Agent Process (trusted)
    |
    | sends code
    v
[Sandbox Environment] (untrusted)
    |
    | returns stdout/stderr/files
    v
Agent Process (trusted)
    |
    | analyzes results
    v
Next Step
```

### Resource Monitoring
For long-running agent processes (multistep workflows), monitor:
- CPU usage over time
- Memory allocation
- Disk I/O
- Network traffic (should be zero in most sandboxes)
- Process count (prevent fork bombs)

---

## Granular Access Control Patterns

### Traditional vs. Agent Access Control

| Aspect | Traditional | Agent |
|--------|-------------|-------|
| Identity | Human user with credentials | Agent acting on behalf of human |
| Scope | Role-based (admin, editor, viewer) | Per-tool-call, task-based |
| Duration | Session-based (hours/days) | Just-in-time (seconds) |
| Predictability | Deterministic clicks | Nondeterministic decisions |
| Information gathering | Lazy (humans take shortcuts) | Diligent (agents explore everything accessible) |

### Planning Mode Pattern

The most practical access control pattern for agents:

```
Normal Mode:
  Agent can: READ, WRITE, UPDATE, DELETE
  Risk: Agent may alter production data unintentionally

Planning Mode:
  Agent can: READ only
  Agent produces: A plan of proposed changes
  Human reviews: The plan
  Human approves: Execution with appropriate scope

Execution Mode (after approval):
  Agent executes: Only the approved plan
  Scope: Only the specific operations approved
```

### Per-Tool-Call Authorization

Instead of giving the agent broad API keys:

```
Traditional:
  Agent gets: GITHUB_TOKEN (full repo access)
  Risk: Agent can read/write any repo

Per-call:
  Agent requests: "I need to read file X from repo Y"
  System grants: Read-only token scoped to file X in repo Y
  Duration: 30 seconds
  Audit: Logged with agent identity, task context
```

### OAuth for Agents
As MCP adds elicitation support, OAuth becomes the standard:
- Agent initiates OAuth flow on behalf of user
- User approves specific scopes
- Agent receives short-lived token
- Token scoped to exactly what was approved

---

## Guardrails Implementation

### Input Guardrail Types

| Guard | Detects | Action on Trigger |
|-------|---------|-------------------|
| Prompt injection | Hidden instructions in input | Block input, return safe default |
| Jailbreaking | Attempts to bypass constraints | Block input, log attempt |
| PII detection | Social security numbers, credit cards, etc. | Redact before processing |
| Topic guard | Off-topic or out-of-scope requests | Redirect to appropriate channel |
| Brand guard | Requests that could harm brand | Restrict response scope |

### Output Guardrail Types

| Guard | Detects | Action on Trigger |
|-------|---------|-------------------|
| Hallucination | Fabricated facts, false claims | Retry generation (up to N times) |
| Data leakage | Internal data in response | Strip sensitive content |
| Toxicity | Harmful, biased, or offensive content | Block output, return safe default |
| Format compliance | Output not matching expected format | Retry with stricter instructions |

### Streaming Considerations

When output is streamed to the user:
1. **Chunk-level inspection:** Check each chunk as it arrives
2. **Buffer inspection:** Accumulate chunks and check the running buffer
3. **Post-stream inspection:** After streaming completes, validate the full output
4. **Retraction:** If a late chunk triggers a guardrail, the earlier chunks are already sent -- have a retraction strategy (error message, correction)

### Guardrail Pipeline Order

```
Input:
  1. PII detection (fast, regex-based)
  2. Prompt injection detection (fast, classifier)
  3. Topic/brand guard (may need LLM call)

Output:
  1. Data leakage check (fast, pattern matching)
  2. Toxicity filter (classifier)
  3. Hallucination check (may need LLM call or fact-checking)
```

Order from fastest to slowest. If a fast check catches the issue, you avoid the latency of slower checks.

---

## Security Audit Checklist

- [ ] Does the agent have all three legs of the lethal trifecta? If yes, which leg can you remove?
- [ ] Are input processors in place to sanitize untrusted content?
- [ ] Is code execution sandboxed with resource limits?
- [ ] Are API keys scoped to minimum necessary permissions?
- [ ] Is there a planning/read-only mode for destructive operations?
- [ ] Are input guardrails active (prompt injection, PII, topic)?
- [ ] Are output guardrails active (hallucination, data leakage, toxicity)?
- [ ] Is streaming output inspected at chunk and complete-response level?
- [ ] Are all agent actions logged with identity and context for audit?
- [ ] Are credentials short-lived and task-scoped (not long-lived broad tokens)?
