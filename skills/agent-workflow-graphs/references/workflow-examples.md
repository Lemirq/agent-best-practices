# Workflow Graphs: Implementation Examples

## Branching Example: Medical Symptom Checker

Check 12 symptoms in parallel instead of one massive LLM call:

```typescript
// Each branch checks one symptom independently
const workflow = createWorkflow({ id: "symptom-checker" });

const symptoms = ["drowsiness", "nausea", "headache", "fever", /* ... */];

// Fan-out: create a step for each symptom
symptoms.forEach(symptom => {
  workflow.step(new Step({
    id: `check-${symptom}`,
    execute: async ({ inputData }) => {
      const result = await generateText({
        model,
        prompt: `Does this medical record indicate ${symptom}? Record: ${inputData.record}`,
        output: Output.object({
          schema: z.object({
            present: z.boolean(),
            confidence: z.number(),
            evidence: z.string(),
          }),
        }),
      });
      return result;
    },
  }));
});

// Fan-in: merge all results
workflow.step(new Step({
  id: "merge-symptoms",
  execute: async ({ context }) => {
    const results = symptoms.map(s => context.getStepResult(`check-${s}`));
    return { symptoms: results.filter(r => r.present) };
  },
}));
```

---

## Chaining Example: Content Pipeline

```typescript
const fetchStep = new Step({
  id: "fetch-data",
  execute: async ({ inputData }) => {
    const data = await fetchFromAPI(inputData.source);
    return { rawData: data };
  },
});

const analyzeStep = new Step({
  id: "analyze",
  execute: async ({ context }) => {
    const { rawData } = context.getStepResult("fetch-data");
    const analysis = await generateText({
      model,
      prompt: `Analyze this data and identify key trends: ${rawData}`,
    });
    return { analysis: analysis.text };
  },
});

const summarizeStep = new Step({
  id: "summarize",
  execute: async ({ context }) => {
    const { analysis } = context.getStepResult("analyze");
    const summary = await generateText({
      model,
      prompt: `Write a 3-bullet executive summary: ${analysis}`,
    });
    return { summary: summary.text };
  },
});

const workflow = createWorkflow({
  id: "content-pipeline",
  steps: [fetchStep, analyzeStep, summarizeStep],
})
  .then(fetchStep)
  .then(analyzeStep)
  .then(summarizeStep)
  .commit();
```

---

## Suspend/Resume Example: Approval Workflow

```typescript
const reviewStep = createStep({
  id: "human-review",
  description: "Pause for human approval",
  inputSchema: z.object({ proposal: z.string() }),
  outputSchema: z.object({ approved: z.boolean(), feedback: z.string() }),
  suspendSchema: z.object({ proposal: z.string() }),
  resumeSchema: z.object({ approved: z.boolean(), feedback: z.string() }),
  execute: async ({ inputData, suspend, getResumeData }) => {
    // Check if we're resuming from a suspension
    const resumeData = getResumeData();
    if (resumeData) {
      return { approved: resumeData.approved, feedback: resumeData.feedback };
    }

    // Suspend and wait for human input
    await suspend({ proposal: inputData.proposal });
  },
});

// Later, when human responds:
const run = await workflow.getWorkflow("approval-flow").createRun();
const result = await run.start({ proposal: "New feature spec..." });

if (result.status === "suspended") {
  // Human reviews and responds
  const resumeResult = await run.resume({
    resumeData: { approved: true, feedback: "Looks good, proceed." },
  });
}
```

---

## Conditions Example

```typescript
workflow.step(
  new Step({
    id: "processData",
    execute: async ({ context }) => {
      // Only runs if fetchData succeeded
      const data = context.getStepResult("fetchData");
      return processData(data);
    },
  }),
  {
    when: {
      "fetchData.status": "success",
    },
  },
);
```

---

## Streaming Example

```
What to stream and when:

1. LLM tokens → as they're generated
2. Step transitions → "Step 1 complete. Starting Step 2..."
3. Tool results → "Found 15 matching records"
4. Partial outputs → Push the chart as soon as it's ready,
                      don't wait for the full report

Implementation approaches:
- Server-Sent Events (SSE) for streaming from backend to frontend
- ElectricSQL for reactive database sync
- WebSockets for bidirectional real-time communication
```

---

## Tracing Setup

### OpenTelemetry Integration

```
Trace: "customer-support-workflow"
├── Span: "parse-input" (12ms)
│   Input: "I need a refund for order #1234"
│   Output: { intent: "refund", orderId: "1234" }
│
├── Span: "lookup-order" (145ms)
│   Input: { orderId: "1234" }
│   Output: { status: "delivered", amount: 49.99 }
│
├── Span: "determine-eligibility" (890ms)
│   Input: { order: {...}, refundPolicy: {...} }
│   Output: { eligible: true, reason: "within 30-day window" }
│
├── Span: "generate-response" (1.2s)
│   Input: { eligible: true, amount: 49.99 }
│   Output: "I can process a refund of $49.99 for order #1234..."
│
└── Span: "validate-output" (45ms)
    Input: { response: "..." }
    Output: { safe: true, onTopic: true }
```

### What to Log

- Every LLM call: prompt, response, model, tokens used, latency
- Every tool call: name, input, output, duration, success/failure
- Step transitions: which step, status, duration
- Errors: full stack trace plus the context that caused the error
