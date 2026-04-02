# Eval Workflow Templates and Implementation Guide

## Failure Mode Classification Template

### Step 1: Initial Failure Modes List

Start by identifying 3-5 failure categories. Expand as you learn.

```
Failure Mode Inventory:
1. [Category Name]
   - Description: What this failure looks like
   - Example: A specific instance
   - Root cause: Why it happens (data, reasoning, rules, etc.)
   - Fix approach: What type of change would help

2. [Category Name]
   ...
```

### Example: Customer Support Agent

```
1. Information Retrieval Failure
   - Description: Agent fails to find relevant knowledge base articles
   - Example: User asks about refund policy, agent cites wrong policy version
   - Root cause: Poor RAG retrieval, outdated embeddings
   - Fix approach: Improve chunking, update embeddings, add metadata filters

2. Tone/Empathy Failure
   - Description: Agent gives technically correct but cold responses
   - Example: User is frustrated, agent responds with a bullet list
   - Root cause: System prompt lacks empathy guidelines
   - Fix approach: Add tone instructions, few-shot examples of empathetic responses

3. Escalation Failure
   - Description: Agent tries to handle cases it should escalate
   - Example: Legal threat from customer, agent tries to resolve directly
   - Root cause: Missing escalation criteria in instructions
   - Fix approach: Add explicit escalation rules and triggers
```

---

## Business Metrics Template

```
Agent: [Name]
Domain: [Industry/Use case]

North Star Metric:
  - Name: [e.g., "false approval rate"]
  - Current: [e.g., 5%]
  - Target: [e.g., 1%]
  - Why this metric: [Business justification]

Accuracy Metrics:
  - Overall accuracy: [%]
  - False positive rate: [%]
  - False negative rate: [%]

Domain-Specific Metrics:
  - [Metric 1]: [Value] - [Why it matters]
  - [Metric 2]: [Value] - [Why it matters]

Human Baseline:
  - How fast does a human do this task? [Time]
  - What accuracy does a human achieve? [%]
  - What does the agent save? [Time/cost/effort]
```

---

## Cross-Reference Matrix

Plot failure modes on the x-axis against success metrics on the y-axis:

```
                    | False Approvals | Overall Accuracy | Processing Time |
--------------------|----------------|------------------|-----------------|
Data Extraction     |      HIGH      |       MEDIUM     |      LOW        |
Clinical Reasoning  |      HIGH      |       HIGH       |      MEDIUM     |
Rules Interpretation|      MEDIUM    |       MEDIUM     |      LOW        |
```

**HIGH** = This failure mode strongly impacts this metric
**MEDIUM** = Moderate impact
**LOW** = Minimal impact

Prioritize fixing failure modes that have HIGH impact on your north star metric.

---

## Eval Test Suite Structure

### Dataset Format (CSV/JSON)

```json
{
  "test_cases": [
    {
      "id": "TC-001",
      "input": "User query or scenario description",
      "expected_output": "What the correct response should contain",
      "metadata": {
        "category": "refund_policy",
        "difficulty": "medium",
        "source": "production_sample",
        "created": "2025-10-15"
      },
      "tags": ["policy", "refund", "edge_case"]
    }
  ]
}
```

### LLM-as-Judge Eval Prompt Template

```
You are evaluating an AI agent's response. Score the response based on these criteria:

## Input
{input}

## Expected Output
{expected_output}

## Actual Agent Output
{actual_output}

## Evaluation Criteria
1. **Accuracy**: Does the response contain factually correct information?
2. **Completeness**: Does it address all parts of the query?
3. **Relevance**: Is the response focused on what was asked?

## Scoring
Rate as: PASS or FAIL

For each criterion, provide:
- Rating: PASS or FAIL
- Evidence: Specific quote or observation supporting your rating

## Overall Assessment
- Overall: PASS or FAIL
- Primary failure mode (if FAIL): [Select from: data_extraction, reasoning, rules_interpretation, tone, escalation, other]
- Notes: [Brief explanation]
```

### Scoring Methods (Ranked by Reliability)

1. **Binary grading** (PASS/FAIL) -- Most reliable. LLMs are good at this.
2. **Categorical grading** (good/fair/poor) -- Good for more nuance.
3. **Numerical scoring** (1-10) -- Avoid. LLMs are better at literacy than numeracy.

---

## SME Labeling Workflow

### Labeling Interface Requirements
- Show the full agent trace (not just the final answer):
  - User input
  - Tool calls made
  - LLM reasoning steps
  - Final output
- Less-important details collapsed by default
- Output rendered in its natural format (emails look like emails)
- Clear pass/fail buttons
- Failure mode dropdown (from your inventory)
- "New failure mode" button for discoveries
- Optional free-text feedback field

### Labeling Process
1. SMEs label initial eval dataset (ground truth creation)
2. Deploy agent to production
3. Sample production traces using guardrails, CI failures, or automated evaluators
4. SMEs review sampled traces periodically
5. New failure modes discovered during review get added to the inventory
6. Eval dataset grows with real production examples

### Inter-Rater Reliability
When multiple annotators label the same data point:
- Measure agreement rate across annotators
- Resolve disagreements through discussion
- Use majority vote or expert tiebreaker
- Track agreement over time -- it should improve as criteria solidify

---

## Production Evaluation Pipeline

```
Production Traffic
    |
    v
[Sampling] --> Select X% of responses
    |
    v
[LLM-as-Judge] --> Binary or categorical grading
    |
    v
[Dashboard] --> Track metrics over time
    |
    v
[Alerts] --> Notify when metrics drop below threshold
    |
    v
[SME Review] --> Human review of flagged cases
    |
    v
[Dataset Update] --> Add interesting cases to eval suite
    |
    v
[Agent Improvement] --> Update prompts, retrieval, tools
    |
    v
[CI Benchmark] --> Verify improvement, check for regressions
```

### Sampling Strategy
- Don't evaluate every response (expensive, unnecessary)
- Sample more heavily from:
  - New query types you haven't seen before
  - Cases where the agent expressed low confidence
  - Cases flagged by input/output guardrails
  - Random baseline sample for overall health
