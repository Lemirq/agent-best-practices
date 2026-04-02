# The Complete Guide to Building Skills for Claude

> A comprehensive reference combining Anthropic's official guide and the Agent Skills open standard (agentskills.io). Covers everything from planning to distribution, with tips, tricks, and proven patterns.

---

## Table of Contents

1. [What Are Skills?](#1-what-are-skills)
2. [Fundamentals](#2-fundamentals)
3. [Planning and Design](#3-planning-and-design)
4. [Technical Requirements](#4-technical-requirements)
5. [Writing Effective Descriptions](#5-writing-effective-descriptions)
6. [Writing Effective Instructions](#6-writing-effective-instructions)
7. [Instruction Patterns](#7-instruction-patterns)
8. [Using Scripts in Skills](#8-using-scripts-in-skills)
9. [Testing and Iteration](#9-testing-and-iteration)
10. [Evaluating Skill Output Quality](#10-evaluating-skill-output-quality)
11. [Five Proven Patterns](#11-five-proven-patterns)
12. [Troubleshooting](#12-troubleshooting)
13. [Distribution and Sharing](#13-distribution-and-sharing)
14. [Quick Checklist](#14-quick-checklist)
15. [Resources and References](#15-resources-and-references)

---

## 1. What Are Skills?

A **skill** is a set of instructions -- packaged as a simple folder -- that teaches Claude how to handle specific tasks or workflows. Instead of re-explaining your preferences, processes, and domain expertise in every conversation, skills let you teach Claude once and benefit every time.

Skills are powerful when you have repeatable workflows: generating frontend designs from specs, conducting research with consistent methodology, creating documents that follow your team's style guide, or orchestrating multi-step processes.

### Who skills are for

- **Developers** who want Claude to follow specific workflows consistently
- **Power users** who want Claude to follow specific workflows
- **Teams** looking to standardize how Claude works across their organization
- **MCP builders** who want to add workflow guidance on top of tool access

### The kitchen analogy

- **MCP provides the professional kitchen**: access to tools, ingredients, and equipment
- **Skills provide the recipes**: step-by-step instructions on how to create something valuable
- Together, they enable users to accomplish complex tasks without needing to figure out every step themselves

---

## 2. Fundamentals

### Skill structure

A skill is a folder containing, at minimum, a `SKILL.md` file:

```
your-skill-name/
├── SKILL.md                    # Required - main skill file
├── scripts/                    # Optional - executable code
│   ├── process_data.py
│   └── validate.sh
├── references/                 # Optional - documentation
│   ├── api-guide.md
│   └── examples/
└── assets/                     # Optional - templates, fonts, icons
    └── report-template.md
```

### Core design principles

#### Progressive disclosure

Skills use a three-level system to minimize token usage while maintaining expertise:

| Level | What | When loaded |
|-------|------|-------------|
| **1. YAML frontmatter** | Name + description (~100 tokens) | Always loaded in system prompt for all skills |
| **2. SKILL.md body** | Full instructions (<5,000 tokens recommended) | Loaded when Claude thinks the skill is relevant |
| **3. Linked files** | Scripts, references, assets | Loaded only when needed during execution |

This is critical for efficiency -- you don't want every skill's full content loaded for every conversation.

#### Composability

Claude can load multiple skills simultaneously. Your skill should work well alongside others, not assume it's the only capability available.

#### Portability

Skills work identically across Claude.ai, Claude Code, and API. Create a skill once and it works across all surfaces without modification, provided the environment supports any dependencies the skill requires.

---

## 3. Planning and Design

### Start with use cases

Before writing any code, identify 2-3 concrete use cases your skill should enable.

**Good use case definition:**

```
Use Case: Project Sprint Planning
Trigger: User says "help me plan this sprint" or "create sprint tasks"
Steps:
1. Fetch current project status from Linear (via MCP)
2. Analyze team velocity and capacity
3. Suggest task prioritization
4. Create tasks in Linear with proper labels and estimates
Result: Fully planned sprint with tasks created
```

**Ask yourself:**

- What does a user want to accomplish?
- What multi-step workflows does this require?
- Which tools are needed (built-in or MCP)?
- What domain knowledge or best practices should be embedded?

### Start from real expertise (not LLM generation)

A common pitfall is asking an LLM to generate a skill without domain context. The result is vague, generic procedures ("handle errors appropriately," "follow best practices for authentication") rather than the specific API patterns, edge cases, and project conventions that make a skill valuable.

**Three approaches to grounding skills in expertise:**

#### 1. Extract from a hands-on task

Complete a real task with an agent, noting corrections you made, then extract the reusable pattern. Pay attention to:

- **Steps that worked** -- the sequence of actions that led to success
- **Corrections you made** -- where you steered the agent's approach
- **Input/output formats** -- what the data looked like going in and coming out
- **Context you provided** -- project-specific facts the agent didn't know

#### 2. Synthesize from project artifacts

Feed domain-specific context into an LLM and ask it to synthesize a skill. A data-pipeline skill from your team's actual incident reports will outperform one from generic "best practices" articles.

Good source material:

- Internal documentation, runbooks, and style guides
- API specifications, schemas, and configuration files
- Code review comments and issue trackers
- Version control history (especially patches and fixes)
- Real-world failure cases and their resolutions

#### 3. Refine with real execution

Run the skill against real tasks, then feed all results back into the creation process. Even a single pass of execute-then-revise noticeably improves quality.

> **Tip:** Read agent execution traces, not just final outputs. If the agent wastes time on unproductive steps, common causes include instructions that are too vague, instructions that don't apply, or too many options without a clear default.

### Three skill categories

| Category | Used for | Key techniques | Example |
|----------|----------|---------------|---------|
| **Document & Asset Creation** | Consistent, high-quality output (documents, apps, designs, code) | Embedded style guides, template structures, quality checklists | Frontend design skill |
| **Workflow Automation** | Multi-step processes with consistent methodology | Step-by-step workflow with validation gates, templates, iterative refinement | skill-creator skill |
| **MCP Enhancement** | Workflow guidance on top of MCP tool access | Multi-MCP coordination, domain expertise, error handling | Sentry code-review skill |

### Define success criteria

#### Quantitative metrics

| Metric | How to measure |
|--------|----------------|
| Skill triggers on 90% of relevant queries | Run 10-20 test queries; track auto vs. manual invocation |
| Completes workflow in X tool calls | Compare with/without skill; count tool calls and tokens |
| 0 failed API calls per workflow | Monitor MCP server logs during test runs |

#### Qualitative metrics

| Metric | How to assess |
|--------|---------------|
| Users don't need to prompt Claude about next steps | During testing, note how often you redirect or clarify |
| Workflows complete without user correction | Run same request 3-5 times; compare consistency |
| Consistent results across sessions | Can a new user accomplish the task on first try? |

---

## 4. Technical Requirements

### Critical naming rules

#### SKILL.md naming

- Must be exactly `SKILL.md` (case-sensitive)
- No variations accepted (SKILL.MD, skill.md, etc.)
- Verify with: `ls -la` should show `SKILL.md`

#### Skill folder naming

| Rule | Example |
|------|---------|
| Use kebab-case | `notion-project-setup` |
| No spaces | ~~`Notion Project Setup`~~ |
| No underscores | ~~`notion_project_setup`~~ |
| No capitals | ~~`NotionProjectSetup`~~ |
| No consecutive hyphens | ~~`my--skill`~~ |
| Don't start/end with hyphen | ~~`-my-skill`~~ |
| Must match `name` field | Folder `my-skill/` needs `name: my-skill` |

#### No README.md

Don't include README.md inside your skill folder. All documentation goes in SKILL.md or references/. (Note: for GitHub distribution, place a repo-level README outside the skill folder.)

### YAML frontmatter format

The frontmatter is how Claude decides whether to load your skill. Get this right.

**Minimal required format:**

```yaml
---
name: your-skill-name
description: What it does. Use when user asks to [specific phrases].
---
```

**Full format with optional fields:**

```yaml
---
name: pdf-processing
description: Extract PDF text, fill forms, merge files. Use when handling PDFs.
license: Apache-2.0
compatibility: Requires Python 3.14+ and uv
metadata:
  author: example-org
  version: "1.0"
  mcp-server: projecthub
allowed-tools: Bash(git:*) Bash(jq:*) Read
---
```

#### Field reference

| Field | Required | Constraints |
|-------|----------|-------------|
| `name` | Yes | 1-64 chars, lowercase + hyphens only, no consecutive hyphens, must match folder name |
| `description` | Yes | 1-1024 chars, must include WHAT + WHEN |
| `license` | No | License name or file reference (e.g., MIT, Apache-2.0) |
| `compatibility` | No | 1-500 chars, environment requirements |
| `metadata` | No | Arbitrary key-value pairs |
| `allowed-tools` | No | Space-delimited pre-approved tools (experimental) |

### Security restrictions

**Forbidden in frontmatter:**

- XML angle brackets (`<` `>`) -- frontmatter appears in system prompt; malicious content could inject instructions
- Skills with "claude" or "anthropic" in the name (reserved)

---

## 5. Writing Effective Descriptions

The description is the single most important field. It carries the entire burden of triggering -- if the description doesn't convey when the skill is useful, the agent won't know to reach for it.

### Description formula

```
[What it does] + [When to use it] + [Key capabilities]
```

### Principles

- **Use imperative phrasing**: "Use this skill when..." not "This skill does..."
- **Focus on user intent, not implementation**: Describe what the user is trying to achieve
- **Err on the side of being pushy**: "even if they don't explicitly mention 'CSV' or 'analysis'"
- **Include specific trigger phrases**: Keywords users would actually say
- **Mention relevant file types** if applicable
- **Keep it concise**: A few sentences to a short paragraph (hard limit: 1024 characters)

### Good examples

```yaml
# Good - specific and actionable
description: Analyzes Figma design files and generates developer handoff
  documentation. Use when user uploads .fig files, asks for "design specs",
  "component documentation", or "design-to-code handoff".

# Good - includes trigger phrases
description: Manages Linear project workflows including sprint planning,
  task creation, and status tracking. Use when user mentions "sprint",
  "Linear tasks", "project planning", or asks to "create tickets".

# Good - clear value proposition
description: End-to-end customer onboarding workflow for PayFlow. Handles
  account creation, payment setup, and subscription management. Use when
  user says "onboard new customer", "set up subscription", or "create
  PayFlow account".

# Good - before/after optimization
description: >
  Analyze CSV and tabular data files -- compute summary statistics,
  add derived columns, generate charts, and clean messy data. Use this
  skill when the user has a CSV, TSV, or Excel file and wants to
  explore, transform, or visualize the data, even if they don't
  explicitly mention "CSV" or "analysis."
```

### Bad examples

```yaml
# Too vague
description: Helps with projects.

# Missing triggers
description: Creates sophisticated multi-page documentation systems.

# Too technical, no user triggers
description: Implements the Project entity model with hierarchical relationships.

# Too short
description: Process CSV files.
```

### Systematic description optimization

For high-stakes skills, use an eval-driven approach:

1. **Create ~20 eval queries** (~10 should-trigger, ~10 should-not-trigger)
2. **Should-trigger queries**: Vary phrasing (formal/casual), explicitness (direct/indirect), detail level, and complexity
3. **Should-not-trigger queries**: Focus on **near-misses** -- queries sharing keywords but needing something different (these are the most valuable)
4. **Use train/validation splits** (60/40) to avoid overfitting the description to specific phrasings
5. **Run each query 3+ times** due to model nondeterminism; compute trigger rates
6. **Iterate**: evaluate > identify failures > revise description > repeat (5 iterations usually enough)

> **Tip:** Near-miss negatives are the most valuable test cases. For a CSV analysis skill, "Write a fibonacci function" tests nothing, but "write a python script that reads a csv and uploads each row to postgres" tests precision.

---

## 6. Writing Effective Instructions

### Recommended SKILL.md structure

```markdown
---
name: your-skill
description: [...]
---

# Your Skill Name

## Instructions

### Step 1: [First Major Step]
Clear explanation of what happens.

Example:
```bash
python scripts/fetch_data.py --project-id PROJECT_ID
Expected output: [describe what success looks like]
```

(Add more steps as needed)

## Examples

### Example 1: [common scenario]
User says: "Set up a new marketing campaign"
Actions:
1. Fetch existing campaigns via MCP
2. Create new campaign with provided parameters
Result: Campaign created with confirmation link

## Common Issues

### Error: [Common error message]
Cause: [Why it happens]
Solution: [How to fix]

## Performance Notes
- Take your time to do this thoroughly
- Quality is more important than speed
- Do not skip validation steps
```

### Best practices for instructions

#### Be specific and actionable

```markdown
# Good
Run `python scripts/validate.py --input {filename}` to check data format.
If validation fails, common issues include:
- Missing required fields (add them to the CSV)
- Invalid date formats (use YYYY-MM-DD)

# Bad
Validate the data before proceeding.
```

#### Add what the agent lacks, omit what it knows

Don't explain what a PDF is or how HTTP works. Jump straight to project-specific conventions and non-obvious edge cases.

```markdown
<!-- Too verbose -->
PDF (Portable Document Format) files are a common file format that
contains text, images, and other content...

<!-- Better -->
Use pdfplumber for text extraction. For scanned documents, fall back
to pdf2image with pytesseract.
```

**Test:** For each piece of content, ask "Would the agent get this wrong without this instruction?" If no, cut it.

#### Reference bundled resources clearly

```markdown
Before writing queries, consult `references/api-patterns.md` for:
- Rate limiting guidance
- Pagination patterns
- Error codes and handling
```

#### Include error handling

```markdown
## Common Issues

### MCP Connection Failed
If you see "Connection refused":
1. Verify MCP server is running: Check Settings > Extensions
2. Confirm API key is valid
3. Try reconnecting: Settings > Extensions > [Your Service] > Reconnect
```

#### Use progressive disclosure

Keep SKILL.md focused on core instructions. Move detailed documentation to `references/` and link to it with explicit load conditions.

```markdown
Read `references/api-errors.md` if the API returns a non-200 status code.
```

#### Keep SKILL.md under 500 lines / 5,000 tokens

---

## 7. Instruction Patterns

These are reusable techniques for structuring skill content. Use the ones that fit your task.

### Gotchas sections (highest-value content)

Environment-specific facts that defy reasonable assumptions:

```markdown
## Gotchas

- The `users` table uses soft deletes. Queries must include
  `WHERE deleted_at IS NULL` or results will include deactivated accounts.
- The user ID is `user_id` in the database, `uid` in the auth service,
  and `accountId` in the billing API. All three refer to the same value.
- The `/health` endpoint returns 200 as long as the web server is running,
  even if the database connection is down. Use `/ready` to check full
  service health.
```

> **Tip:** When an agent makes a mistake you have to correct, add the correction to the gotchas section. This is one of the most direct ways to improve a skill.

### Templates for output format

Agents pattern-match well against concrete structures:

```markdown
## Report structure

Use this template, adapting sections as needed:

# [Analysis Title]

## Executive summary
[One-paragraph overview of key findings]

## Key findings
- Finding 1 with supporting data
- Finding 2 with supporting data

## Recommendations
1. Specific actionable recommendation
2. Specific actionable recommendation
```

### Checklists for multi-step workflows

```markdown
## Form processing workflow

Progress:
- [ ] Step 1: Analyze the form (run `scripts/analyze_form.py`)
- [ ] Step 2: Create field mapping (edit `fields.json`)
- [ ] Step 3: Validate mapping (run `scripts/validate_fields.py`)
- [ ] Step 4: Fill the form (run `scripts/fill_form.py`)
- [ ] Step 5: Verify output (run `scripts/verify_output.py`)
```

### Validation loops

```markdown
## Editing workflow

1. Make your edits
2. Run validation: `python scripts/validate.py output/`
3. If validation fails:
   - Review the error message
   - Fix the issues
   - Run validation again
4. Only proceed when validation passes
```

### Plan-validate-execute

For batch or destructive operations, create an intermediate plan, validate against source of truth, then execute:

```markdown
## PDF form filling

1. Extract form fields: `python scripts/analyze_form.py input.pdf` -> `form_fields.json`
2. Create `field_values.json` mapping each field name to its intended value
3. Validate: `python scripts/validate_fields.py form_fields.json field_values.json`
4. If validation fails, revise `field_values.json` and re-validate
5. Fill the form: `python scripts/fill_form.py input.pdf field_values.json output.pdf`
```

### Calibrating control

**Match specificity to fragility:**

- **Give freedom** when multiple approaches are valid. Explain *why* rather than prescribing exact steps
- **Be prescriptive** when operations are fragile, consistency matters, or a specific sequence must be followed

**Provide defaults, not menus:**

```markdown
<!-- Too many options -->
You can use pypdf, pdfplumber, PyMuPDF, or pdf2image...

<!-- Clear default with escape hatch -->
Use pdfplumber for text extraction. For scanned PDFs requiring OCR,
use pdf2image with pytesseract instead.
```

**Favor procedures over declarations:**

```markdown
<!-- Specific answer -- only useful for this exact task -->
Join the `orders` table to `customers` on `customer_id`...

<!-- Reusable method -- works for any analytical query -->
1. Read the schema from `references/schema.yaml` to find relevant tables
2. Join tables using the `_id` foreign key convention
3. Apply any filters from the user's request as WHERE clauses
4. Aggregate numeric columns as needed
```

---

## 8. Using Scripts in Skills

### One-off commands

When an existing package does what you need, reference it directly without a `scripts/` directory:

| Tool | Example | Comes with |
|------|---------|------------|
| `uvx` | `uvx ruff@0.8.0 check .` | uv |
| `npx` | `npx eslint@9 --fix .` | Node.js |
| `bunx` | `bunx eslint@9 --fix .` | Bun |
| `deno run` | `deno run npm:create-vite@6 my-app` | Deno |
| `go run` | `go run golang.org/x/tools/cmd/goimports@v0.28.0 .` | Go |

**Tips for one-off commands:**

- Pin versions (`npx eslint@9.0.0`) for reproducibility
- State prerequisites in SKILL.md or `compatibility` field
- Move complex commands into scripts

### Self-contained scripts (inline dependencies)

**Python (PEP 723) -- recommended with `uv run`:**

```python
# scripts/extract.py
# /// script
# dependencies = [
#   "beautifulsoup4",
# ]
# ///

from bs4 import BeautifulSoup
# ... script logic
```

Run: `uv run scripts/extract.py`

**Deno (npm: specifiers):**

```typescript
// scripts/extract.ts
import * as cheerio from "npm:cheerio@1.0.0";
// ... script logic
```

Run: `deno run scripts/extract.ts`

### Designing scripts for agentic use

#### Hard requirements

- **No interactive prompts** -- agents run in non-interactive shells. Accept all input via CLI flags, env vars, or stdin
- **Document usage with `--help`** -- this is how agents learn your script's interface

#### Output design

- **Use structured output** (JSON/CSV to stdout, diagnostics to stderr)
- **Write helpful error messages** -- say what went wrong, what was expected, what to try
- **Control output size** -- agent harnesses truncate at ~10-30K chars; default to summaries

```
# Bad error message
Error: invalid input

# Good error message
Error: --format must be one of: json, csv, table.
       Received: "xml"
```

#### Safety and reliability

- **Make scripts idempotent** -- "create if not exists" not "create and fail on duplicate"
- **Use meaningful exit codes** and document them
- **Support `--dry-run`** for destructive operations
- **Use safe defaults** -- destructive operations should require `--confirm` or `--force`

#### Bundling signal

If every test run independently reinvents the same logic (building charts, parsing a format, validating output), write a tested script once and bundle it in `scripts/`.

---

## 9. Testing and Iteration

### Three testing approaches

| Approach | Best for |
|----------|----------|
| **Manual testing in Claude.ai** | Fast iteration, no setup required |
| **Scripted testing in Claude Code** | Repeatable validation across changes |
| **Programmatic testing via skills API** | Systematic evaluation against defined test sets |

### Pro tip: iterate on a single task first

The most effective skill creators iterate on a single challenging task until Claude succeeds, then extract the winning approach into a skill. This leverages Claude's in-context learning and provides faster signal than broad testing.

### Three testing areas

#### 1. Triggering tests

**Goal:** Ensure your skill loads at the right times.

| Test type | Should pass |
|-----------|-------------|
| Triggers on obvious tasks | "Help me set up a new ProjectHub workspace" |
| Triggers on paraphrased requests | "I need to create a project in ProjectHub" |
| Doesn't trigger on unrelated topics | "What's the weather in San Francisco?" |

#### 2. Functional tests

**Goal:** Verify the skill produces correct outputs.

- Valid outputs generated
- API calls succeed
- Error handling works
- Edge cases covered

**Example test case:**

```
Test: Create project with 5 tasks
Given: Project name "Q4 Planning", 5 task descriptions
When: Skill executes workflow
Then:
  - Project created in ProjectHub
  - 5 tasks created with correct properties
  - All tasks linked to project
  - No API errors
```

#### 3. Performance comparison

**Goal:** Prove the skill improves results vs. baseline.

```
Without skill:                    With skill:
- User provides instructions      - Automatic workflow execution
  each time                       - 2 clarifying questions only
- 15 back-and-forth messages      - 0 failed API calls
- 3 failed API calls              - 6,000 tokens consumed
- 12,000 tokens consumed
```

### Iteration based on feedback

Skills are living documents. Plan to iterate based on:

| Signal | Diagnosis | Solution |
|--------|-----------|----------|
| Skill doesn't load when it should | Description too narrow | Add more detail/keywords to description |
| Users manually enabling it | Missing trigger phrases | Include keywords for technical terms |
| Support questions about when to use | Unclear scope | Clarify in description |
| Skill loads for irrelevant queries | Description too broad | Add negative triggers, be more specific |
| Users disabling it | Overtriggering | Clarify scope boundaries |
| Inconsistent results | Ambiguous instructions | Improve instructions, add error handling |
| API call failures | Missing error handling | Add error handling patterns |

---

## 10. Evaluating Skill Output Quality

### Test case structure

```json
{
  "skill_name": "csv-analyzer",
  "evals": [
    {
      "id": 1,
      "prompt": "I have a CSV of monthly sales data in data/sales_2025.csv. Can you find the top 3 months by revenue and make a bar chart?",
      "expected_output": "A bar chart image showing the top 3 months by revenue, with labeled axes and values.",
      "files": ["evals/files/sales_2025.csv"],
      "assertions": [
        "The output includes a bar chart image file",
        "The chart shows exactly 3 months",
        "Both axes are labeled",
        "The chart title or caption mentions revenue"
      ]
    }
  ]
}
```

### Writing good assertions

**Good assertions (verifiable):**

- "The output file is valid JSON"
- "The bar chart has labeled axes"
- "The report includes at least 3 recommendations"

**Weak assertions (avoid):**

- "The output is good" -- too vague
- "The output uses exactly the phrase 'Total Revenue: $X'" -- too brittle

### The eval loop

1. **Run each test case twice**: once with the skill, once without (baseline)
2. **Grade each assertion**: PASS or FAIL with specific evidence
3. **Aggregate into benchmark.json**: track pass rate, time, and tokens
4. **Analyze patterns**:
   - Remove assertions that always pass in both configurations (inflate metrics)
   - Investigate assertions that always fail in both (broken assertions or impossible tasks)
   - Study assertions that pass with skill but fail without (where skill adds value)
5. **Iterate**: execute > grade > analyze > revise skill > repeat

### Grading principles

- **Require concrete evidence for a PASS** -- don't give benefit of the doubt
- **Review the assertions themselves** -- notice when they're too easy, too hard, or unverifiable
- **Use blind comparison** for comparing versions: present both outputs without revealing which is which

### When to stop iterating

- Results are consistently satisfactory
- Human feedback is consistently empty
- No meaningful improvement between iterations

---

## 11. Five Proven Patterns

### Choosing your approach: Problem-first vs. Tool-first

- **Problem-first**: "I need to set up a project workspace" -- your skill orchestrates the right calls in the right sequence; the skill handles the tools
- **Tool-first**: "I have Notion MCP connected" -- your skill teaches Claude optimal workflows and best practices; users have access, the skill provides expertise

### Pattern 1: Sequential Workflow Orchestration

**Use when:** Multi-step processes in a specific order.

```markdown
## Workflow: Onboard New Customer

### Step 1: Create Account
Call MCP tool: `create_customer`
Parameters: name, email, company

### Step 2: Setup Payment
Call MCP tool: `setup_payment_method`
Wait for: payment method verification

### Step 3: Create Subscription
Call MCP tool: `create_subscription`
Parameters: plan_id, customer_id (from Step 1)

### Step 4: Send Welcome Email
Call MCP tool: `send_email`
Template: welcome_email_template
```

**Key techniques:** Explicit step ordering, dependencies between steps, validation at each stage, rollback instructions for failures.

### Pattern 2: Multi-MCP Coordination

**Use when:** Workflows span multiple services.

```markdown
### Phase 1: Design Export (Figma MCP)
1. Export design assets from Figma
2. Generate design specifications
3. Create asset manifest

### Phase 2: Asset Storage (Drive MCP)
1. Create project folder in Drive
2. Upload all assets
3. Generate shareable links

### Phase 3: Task Creation (Linear MCP)
1. Create development tasks
2. Attach asset links to tasks
3. Assign to engineering team

### Phase 4: Notification (Slack MCP)
1. Post handoff summary to #engineering
2. Include asset links and task references
```

**Key techniques:** Clear phase separation, data passing between MCPs, validation before moving to next phase, centralized error handling.

### Pattern 3: Iterative Refinement

**Use when:** Output quality improves with iteration.

```markdown
## Iterative Report Creation

### Initial Draft
1. Fetch data via MCP
2. Generate first draft report
3. Save to temporary file

### Quality Check
1. Run validation script: `scripts/check_report.py`
2. Identify issues:
   - Missing sections
   - Inconsistent formatting
   - Data validation errors

### Refinement Loop
1. Address each identified issue
2. Regenerate affected sections
3. Re-validate
4. Repeat until quality threshold met

### Finalization
1. Apply final formatting
2. Generate summary
3. Save final version
```

**Key techniques:** Explicit quality criteria, iterative improvement, validation scripts, know when to stop iterating.

### Pattern 4: Context-Aware Tool Selection

**Use when:** Same outcome, different tools depending on context.

```markdown
## Smart File Storage

### Decision Tree
1. Check file type and size
2. Determine best storage location:
   - Large files (>10MB): Use cloud storage MCP
   - Collaborative docs: Use Notion/Docs MCP
   - Code files: Use GitHub MCP
   - Temporary files: Use local storage

### Execute Storage
Based on decision:
- Call appropriate MCP tool
- Apply service-specific metadata
- Generate access link

### Provide Context to User
Explain why that storage was chosen
```

**Key techniques:** Clear decision criteria, fallback options, transparency about choices.

### Pattern 5: Domain-Specific Intelligence

**Use when:** Your skill adds specialized knowledge beyond tool access.

```markdown
## Payment Processing with Compliance

### Before Processing (Compliance Check)
1. Fetch transaction details via MCP
2. Apply compliance rules:
   - Check sanctions lists
   - Verify jurisdiction allowances
   - Assess risk level
3. Document compliance decision

### Processing
IF compliance passed:
  - Call payment processing MCP tool
  - Apply appropriate fraud checks
  - Process transaction
ELSE:
  - Flag for review
  - Create compliance case

### Audit Trail
- Log all compliance checks
- Record processing decisions
- Generate audit report
```

**Key techniques:** Domain expertise embedded in logic, compliance before action, comprehensive documentation, clear governance.

---

## 12. Troubleshooting

### Skill won't upload

| Error | Cause | Solution |
|-------|-------|----------|
| "Could not find SKILL.md in uploaded folder" | File not named exactly SKILL.md | Rename to SKILL.md (case-sensitive); verify with `ls -la` |
| "Invalid frontmatter" | YAML formatting issue | Ensure `---` delimiters exist; check for unclosed quotes; validate YAML syntax |
| "Invalid skill name" | Name has spaces or capitals | Use kebab-case only: `my-cool-skill` not `My Cool Skill` |

### Skill doesn't trigger

**Symptom:** Skill never loads automatically.

**Quick checklist:**

- Is the description too generic? ("Helps with projects" won't trigger)
- Does it include trigger phrases users would actually say?
- Does it mention relevant file types if applicable?

**Debugging approach:** Ask Claude: "When would you use the [skill name] skill?" Claude will quote the description back. Adjust based on what's missing.

### Skill triggers too often

**Symptom:** Skill loads for irrelevant queries.

**Solutions:**

1. **Add negative triggers:**
   ```yaml
   description: Advanced data analysis for CSV files. Use for statistical
     modeling, regression, clustering. Do NOT use for simple data exploration
     (use data-viz skill instead).
   ```

2. **Be more specific:**
   ```yaml
   # Too broad
   description: Processes documents

   # More specific
   description: Processes PDF legal documents for contract review
   ```

3. **Clarify scope:**
   ```yaml
   description: PayFlow payment processing for e-commerce. Use specifically
     for online payment workflows, not for general financial queries.
   ```

### Instructions not followed

**Symptom:** Skill loads but Claude doesn't follow instructions.

| Cause | Solution |
|-------|----------|
| Instructions too verbose | Keep concise; use bullet points, numbered lists |
| Instructions buried | Put critical instructions at top; use `## Important` or `## Critical` headers; repeat key points |
| Ambiguous language | Be explicit: "CRITICAL: Before calling create_project, verify: Project name is non-empty" |
| Model "laziness" | Add "Take your time," "Quality is more important than speed" (more effective in user prompts than SKILL.md) |

**Advanced technique:** For critical validations, bundle a script that checks programmatically rather than relying on language instructions. Code is deterministic; language interpretation isn't.

### MCP connection issues

**Symptom:** Skill loads but MCP calls fail.

1. **Verify MCP server is connected** -- Settings > Extensions > should show "Connected"
2. **Check authentication** -- API keys valid, proper permissions, OAuth tokens refreshed
3. **Test MCP independently** -- "Use [Service] MCP to fetch my projects" (if this fails, issue is MCP, not skill)
4. **Verify tool names** -- Skill references must match MCP server's tool names (case-sensitive)

### Large context issues

**Symptom:** Skill seems slow or responses degraded.

**Solutions:**

1. **Optimize SKILL.md size** -- Move detailed docs to references/; link instead of inline; keep under 5,000 words
2. **Reduce enabled skills** -- If you have 20-50+ skills enabled simultaneously, consider selective enablement or skill "packs"

---

## 13. Distribution and Sharing

### Install paths

**For individual users:**

1. Download the skill folder
2. Zip the folder (if needed)
3. Upload to Claude.ai via Settings > Capabilities > Skills
4. Or place in Claude Code skills directory

**For organizations:**

- Admins can deploy skills workspace-wide (shipped December 2025)
- Automatic updates
- Centralized management

### Using skills via API

| Use case | Best surface |
|----------|-------------|
| End users interacting with skills directly | Claude.ai / Claude Code |
| Manual testing and iteration | Claude.ai / Claude Code |
| Individual, ad-hoc workflows | Claude.ai / Claude Code |
| Applications using skills programmatically | API |
| Production deployments at scale | API |
| Automated pipelines and agent systems | API |

Key API capabilities:

- `/v1/skills` endpoint for listing and managing skills
- Add skills to Messages API via `container.skills` parameter
- Version control through the Claude Console
- Works with the Claude Agent SDK

### Recommended distribution approach

1. **Host on GitHub** with public repo, clear README, and example usage
2. **Document in your MCP repo** -- link to skills, explain value of both together
3. **Create an installation guide** with step-by-step instructions

### Positioning your skill

**Focus on outcomes, not features.**

```
# Good
"The ProjectHub skill enables teams to set up complete project workspaces
in seconds -- including pages, databases, and templates -- instead of
spending 30 minutes on manual setup."

# Bad
"The ProjectHub skill is a folder containing YAML frontmatter and Markdown
instructions that calls our MCP server tools."
```

**Highlight the MCP + skills story:**

```
"Our MCP server gives Claude access to your Linear projects.
Our skills teach Claude your team's sprint planning workflow.
Together, they enable AI-powered project management."
```

### Open standard

Skills are published as an open standard (agentskills.io). The same skill should work whether you're using Claude or other AI platforms. Authors can note platform-specific capabilities in the `compatibility` field.

---

## 14. Quick Checklist

### Before you start

- [ ] Identified 2-3 concrete use cases
- [ ] Tools identified (built-in or MCP)
- [ ] Reviewed this guide and example skills
- [ ] Planned folder structure

### During development

- [ ] Folder named in kebab-case
- [ ] SKILL.md file exists (exact spelling)
- [ ] YAML frontmatter has `---` delimiters
- [ ] `name` field: kebab-case, no spaces, no capitals
- [ ] `description` includes WHAT and WHEN
- [ ] No XML tags (`<` `>`) anywhere in frontmatter
- [ ] Instructions are clear and actionable
- [ ] Error handling included
- [ ] Examples provided
- [ ] References clearly linked
- [ ] SKILL.md under 500 lines / 5,000 tokens

### Before upload

- [ ] Tested triggering on obvious tasks
- [ ] Tested triggering on paraphrased requests
- [ ] Verified doesn't trigger on unrelated topics
- [ ] Functional tests pass
- [ ] Tool integration works (if applicable)
- [ ] Compressed as .zip file (if uploading to Claude.ai)

### After upload

- [ ] Test in real conversations
- [ ] Monitor for under/over-triggering
- [ ] Collect user feedback
- [ ] Iterate on description and instructions
- [ ] Update version in metadata

---

## 15. Resources and References

### Official documentation

- [Best Practices Guide](https://docs.anthropic.com/en/docs/agents-and-tools/claude-code/skills#best-practices)
- [Skills Documentation](https://docs.anthropic.com/en/docs/agents-and-tools/claude-code/skills)
- [API Reference](https://docs.anthropic.com/en/docs/api)
- [MCP Documentation](https://docs.anthropic.com/en/docs/agents-and-tools/mcp)

### Open standard

- [Agent Skills Specification](https://agentskills.io/specification)
- [Best Practices (agentskills.io)](https://agentskills.io/skill-creation/best-practices)
- [Optimizing Descriptions](https://agentskills.io/skill-creation/optimizing-descriptions)
- [Evaluating Skills](https://agentskills.io/skill-creation/evaluating-skills)
- [Using Scripts](https://agentskills.io/skill-creation/using-scripts)

### Tools and utilities

- **skill-creator skill**: Built into Claude.ai and available for Claude Code. Generate skills from descriptions, review and suggest improvements. Use: "Help me build a skill using skill-creator"
- **skills-ref**: Reference library for validating skills (`skills-ref validate ./my-skill`)

### Example skills

- GitHub: [anthropics/skills](https://github.com/anthropics/skills) -- Anthropic-created skills you can customize

### Community

- General questions: [Claude Developers Discord](https://discord.gg/anthropic)
- Bug reports: [anthropics/skills/issues](https://github.com/anthropics/skills/issues)

---

*Sources: "The Complete Guide to Building Skills for Claude" (Anthropic, 2026) and agentskills.io open standard documentation.*
