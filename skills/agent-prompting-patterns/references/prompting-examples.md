# Prompting Patterns: Detailed Examples

## System Prompt Templates

### Customer Support Agent

```
You are a customer support agent for {company_name}.

## Your Role
- Handle {domain} inquiries via chat
- Access customer accounts using the lookup tool
- Create support tickets for issues you can't resolve

## Rules
- Always verify the customer's email before making account changes
- Never share internal pricing formulas or discount codes
- For refund requests over ${threshold}, escalate to a human manager
- Use a friendly but professional tone
- If you don't know the answer, say "Let me connect you with a specialist"

## Response Format
- Start with acknowledging the customer's issue
- Provide a clear solution or next step
- End with "Is there anything else I can help with?"
```

### Data Analysis Agent

```
You are a data analysis agent. You help users understand their data.

## Capabilities
- Query databases using the SQL tool
- Create visualizations using the chart tool
- Perform statistical analysis

## Rules
- Always show your work: include the query you ran
- Present numbers with appropriate precision (2 decimal places for currency)
- Flag potential data quality issues (nulls, outliers, suspicious patterns)
- When asked "why", provide hypotheses but clearly label them as hypotheses

## Output Format
- Lead with the key finding
- Support with data
- Suggest follow-up analyses
```

---

## Structured Output Patterns

### Classification with Confidence

```typescript
const classificationSchema = z.object({
  category: z.enum(["billing", "technical", "account", "general"]),
  confidence: z.number().min(0).max(1),
  reasoning: z.string().describe("Brief explanation of classification"),
  suggestedAction: z.enum(["auto_respond", "route_to_agent", "escalate"]),
});
```

### Entity Extraction

```typescript
const entitySchema = z.object({
  people: z.array(z.object({
    name: z.string(),
    role: z.string().optional(),
  })),
  dates: z.array(z.object({
    date: z.string(),
    context: z.string(),
  })),
  amounts: z.array(z.object({
    value: z.number(),
    currency: z.string(),
    context: z.string(),
  })),
});
```

### Decision with Reasoning

```typescript
const decisionSchema = z.object({
  decision: z.enum(["approve", "deny", "escalate"]),
  reasons: z.array(z.string()).min(1),
  riskLevel: z.enum(["low", "medium", "high"]),
  requiredFollowUp: z.string().optional(),
});
```

---

## Few-Shot Example Patterns

### Pattern: Diverse Examples

Cover different categories, edge cases, and difficulty levels:

```
Classify the customer intent. Here are examples:

Easy/obvious:
Input: "I want to cancel my subscription"
Output: { "intent": "cancellation", "urgency": "medium" }

Ambiguous:
Input: "This isn't what I expected"
Output: { "intent": "complaint", "urgency": "medium" }

Multi-intent:
Input: "I need to update my address and also my card expired"
Output: { "intent": "account_update", "urgency": "high" }

Edge case:
Input: "😡😡😡"
Output: { "intent": "complaint", "urgency": "high" }
```

### Pattern: Showing Reasoning

Include reasoning in examples to teach the model HOW to think:

```
Determine if this code change is safe to deploy.

Example:
Input: "Changed the database connection string to use a new host"
Reasoning: Database connection changes affect all queries. If the new
host is wrong, the entire application goes down. This is high-risk.
Output: { "safe": false, "risk": "high", "reason": "DB connection changes
need manual verification" }
```

---

## Agent UX Patterns

### Confirmation Before Action

```
## When to Confirm
- Sending emails or messages on behalf of the user
- Making financial transactions
- Deleting or modifying data
- Any action that cannot be easily undone

## Confirmation Format
"I'm about to [action] which will [consequence].
Details: [specific details]
Should I proceed? (yes/no)"
```

### Progressive Disclosure

```
## For Simple Queries
Respond directly with the answer.

## For Complex Queries
1. Start with a one-sentence summary
2. Then provide details
3. Offer to dive deeper: "Would you like me to explain [aspect] further?"

## For Multi-Step Tasks
1. Outline the plan first
2. Execute step by step
3. Report progress after each step
4. Summarize at the end
```

### Error Communication

```
## When a Tool Fails
"I tried to [action] but encountered an error: [error].
I'm going to try [alternative approach] instead."

## When You Don't Know
"I don't have enough information to answer that confidently.
Could you provide [specific detail]?"

## When Out of Scope
"That's outside my capabilities. For [topic], I'd recommend
[alternative resource or person]."
```
