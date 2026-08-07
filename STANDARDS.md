# Prompt Engineering Standards v0.4.0

> **Why does Prompt need a Syntax?**
> 
> We are writing code in natural language—but without a compiler or linter.
> Undefined variables, ambiguous instructions, hallucinations—these are all **syntax errors**.
> This document is the **Language Specification** for treating prompts as executable code.
> 
> **Prompt as Code** — Join us in opening that door.

> **Status**: Pre-release (v0.x.x). This document is under active development. v1.0.0 will be released upon community adoption and stabilization.

---

## 📋 Table of Contents

1.  [Core Principles](#core-principles)
2.  [Standard Variable Declaration](#standard-variable-declaration)
3.  [Delimiters Usage](#delimiters-usage)
4.  [Global Standards](#global-standards)
5.  [Structuring Patterns](#structuring-patterns)
6.  [Structured Reasoning](#structured-reasoning)
7.  [Prompt Chaining & Context Management](#prompt-chaining--context-management)
8.  [Information Management (RAG & Memory)](#information-management-rag--memory)
9.  [LLMOps (Operations Management)](#llmops-operations-management)
10. [Anti-patterns](#anti-patterns)
11. [Debugging Best Practices](#debugging-best-practices)
12. [Context Engineering](#context-engineering)
13. [Security Considerations](#-security-considerations)
14. [Language Policy](#-language-policy)
15. [Terminology](#-terminology)

---

## Core Principles

### 1. Markdown-Native Syntax
-   Prompts should be written in **Markdown**. This is the industry standard.
-   Use Headers (`#`), Bullet points (`-`), and Code blocks (` ``` `) effectively.
-   Structured information is significantly easier for LLMs to parse and understand.

### 2. Principle of Explicitness
-   Avoid implicit instructions. State everything explicitly.
-   Clearly define variable names, delimiters, and step numbers.
-   Never assume the AI will "read between the lines."

### 3. Reproducibility
-   Design prompts to yield consistent results across different runs.
-   Avoid external dependencies (e.g., "as mentioned in the previous chat") unless explicitly managing context.

---

## Standard Variable Declaration

### ✅ Recommended: `{variable_name}:` + `"""` Format

```markdown
{variable_name}:
"""
Variable content goes here.
Multi-line supported.
"""
```

**Why this works:**
-   `{variable_name}` is recognized as a placeholder in many programming contexts.
-   `:` signifies assignment (common in Python, YAML).
-   `"""` clearly marks the start and end of the value (Python docstring syntax).

### ✅ Examples

```markdown
{target_audience}:
"""
Mid-level Sales Professional
Annual Income: $80,000
Location: New York City
"""

{pain_points}:
"""
Struggling with public speaking in English
Handling negotiations with international clients
"""
```

### ❌ Syntax to Avoid

#### Pattern 1: Using Headers as Variables
```markdown
# Target Audience
Mid-level Sales Professional
```
**Issue:** `#` denotes a Header in Markdown, not a variable. The AI interprets this as document structure rather than data assignment.

#### Pattern 2: No Delimiters
```markdown
{target_audience}: Mid-level Sales Professional, $80k, NYC
```
**Issue:** Boundaries are unclear, especially if the content contains commas or spans multiple lines.

---

## Delimiters Usage

Delimiters tell the AI: "This is data, not instruction." Proper use is crucial for **mitigating prompt injection risks** and ensuring correct parsing.

### Level 1: Triple Quotes (The Standard)

**Usage:** General text data, multi-line content.

Choose the quote style based on the content to avoid escaping issues:

#### Pattern A: Triple Double-Quotes `"""`
**Usage:** Most common. For standard text.

```markdown
{service_overview}:
"""
This service is an AI-powered language learning platform.
It automatically analyzes user weaknesses and suggests optimal study plans.
"""
```

#### Pattern B: Triple Single-Quotes `'''`
**Usage:** When the data contains double quotes `"`.

```markdown
{code_snippet}:
'''
print("Hello, World!")
result = get_data("user_id")
'''
```

#### Pattern C: Triple Backticks ` ``` `
**Usage:** When the data contains code blocks or Markdown.

````markdown
{markdown_example}:
```text
# Header
- List item
`code`
```
````

**Benefits:**
-   Widely recognized (Python docstring style).
-   Visually distinct.
-   Robust across most LLMs (GPT-5.6, Claude Opus/Fable/Sonnet 5, Gemini 3.x).

### Level 2: XML Tags (For Nested Data)

**Usage:** When data contains triple quotes or has a hierarchical structure.

```markdown
{prompt_example}:
<prompt>
"""
Please generate 3 ideas based on the following:
- Condition 1
- Condition 2
"""
</prompt>
```

**Benefits:**
-   Explicit start `<tag>` and end `</tag>` boundaries.
-   **Highly recommended by Anthropic (Claude).**
-   Supports nesting.

### Level 3: YAML Format (For Structured Data)

> [!WARNING]
> **YAML Indentation Risk**: YAML relies on whitespace for hierarchy. When copying prompts between systems (chat UIs, Notion, Google Docs), indentation can be corrupted, causing structural collapse and parsing errors.
> 
> **Robustness Priority**: If cross-platform stability is critical, consider using JSON or XML instead for maximum robustness.

**Usage:** Structured data with many key-value pairs.

```markdown
{persona}:
```yaml
name: John Doe
age: 35
occupation: Sales
annual_income: 80000
location: New York, NY
pain_points:
  - Lack of time
  - Difficulty maintaining habits
  - Unclear ROI
```
```

**Benefits:**
-   Intuitively represents hierarchy.
-   Easily parsable programmatically.
-   Standard in frameworks like LangChain.
-   **Trade-off**: Human readability vs. robustness (see warning above).

### Selection Criteria

| Data Type | Recommended Delimiter | Reason |
| :--- | :--- | :--- |
| Simple Text | `"""` | Simple and high visibility. |
| Contains Code/Prompts | XML Tags | Handles nesting robustly. |
| Structured Data | YAML | Clear key-value association. |
| Tabular Data | Markdown Table | Renders natively as a table. |

### 💡 Pro Tip: The Hybrid Approach (Markdown + XML)

**"Markdown for Instructions, XML for Data"**

Is it "unorthodox" to mix them? **No, it is a robust best practice.**

While Markdown (`"""`) is great for simple text, it fails if the input text *itself* contains triple quotes (e.g., Python code). XML tags (`<data>...</data>`) provide a much safer boundary for complex or untrusted inputs.

**Recommended Pattern:**
-   Use **Markdown** for the prompt structure (Headers, Lists).
-   Use **XML Tags** for variables that might contain code or complex formatting.

```markdown
# Instructions
Analyze the code provided in the <source_code> tag.

<source_code>
def my_function():
    """
    This docstring uses triple quotes, which would break a Markdown delimiter.
    """
    return True
</source_code>
```

---

## Global Standards

### OpenAI Recommended Patterns

Based on the OpenAI Cookbook.

#### 1. Separating System and User Prompts

```markdown
# System
You are an expert marketing consultant.
You always provide proposals based on specific data and metrics.

# User
{request}:
"""
Create a social media strategy for a new service.
"""
```

#### 2. Few-shot Prompting

```markdown
Use the following examples as a reference to answer in a similar format.

# Example 1
Input: "English Learning App"
Output: "Learn fast and often: '15-Minute Sprint English'"

# Example 2
Input: "Fitness Service"
Output: "Workout from home: '5-Minute Muscle Habit'"

# Your Task
Input: {service_category}
```

### CO-STAR Framework

The CO-STAR framework, developed by GovTech Singapore's Data Science & AI team and widely popularized through their GPT-4 Prompt Engineering Competition (2023), is a widely adopted structured approach for prompt design in enterprise and public sector applications.

#### The 6 Elements of CO-STAR

| Element | Description | Enterprise Example |
|:--------|:------------|:-------------------|
| **C** - Context | Background information for the task | "You are a data analyst at a major telecom carrier, analyzing Q3 churn rate data." |
| **O** - Objective | Specific goal to achieve | "Identify the top 3 churn factors and propose countermeasures for each." |
| **S** - Style | Writing style and approach | "Use McKinsey-style MECE (Mutually Exclusive, Collectively Exhaustive) structure." |
| **T** - Tone | Attitude and emotion | "Objective and assertive, yet cautious about uncertainties." |
| **A** - Audience | Target reader | "C-Suite executives without technical background." |
| **R** - Response | Output format | "JSON format with keys 'summary', 'factors', 'recommendations'." |

#### Why CO-STAR Works in Enterprise

It **separates Style and Tone from Objective**. Many failures occur when the model achieves the goal but the output is "too casual" or "too jargon-heavy" for business use.

#### CO-STAR Format Example

```markdown
# Context
{context}:
"""
Our semiconductor company is experiencing production delays due to recent supply chain disruptions.
Q3 revenue decreased by 15% year-over-year.
"""

# Objective
{objective}:
"""
Create a strategic proposal to mitigate supply chain risks.
"""

# Style
{style}:
"""
McKinsey-style business report.
MECE structure with data-driven argumentation.
"""

# Tone
{tone}:
"""
Professional and objective.
Frank about risks, but not overly pessimistic.
"""

# Audience
{audience}:
"""
Board members (no technical background)
"""

# Response
{response_format}:
"""
1. Executive Summary (under 200 words)
2. Current State Analysis (3 major risks)
3. Recommended Actions (5, ordered by priority)
4. Next Steps
"""
```

### Anthropic Claude Recommended Patterns

#### 1. Using XML Tags

```markdown
<role>
You are an experienced English teacher.
</role>

<context>
The student is a 9th grader aiming to pass the TOEFL Junior test.
</context>

<task>
Please correct the following essay.
</task>

<input>
{student_essay}:
"""
I went to shopping yesterday.
"""
</input>
```

#### 2. Think Step by Step

```markdown
When solving the following problem, please show your thinking process step-by-step.

<thinking>
Step 1: Analyze the problem
Step 2: Choose a method
Step 3: Execute calculation
Step 4: Verify
</thinking>

<answer>
(Final answer here)
</answer>
```

---

## Structuring Patterns

A prompt should be designed as a structured "instruction manual," not just a stream of consciousness. Combining the following 8 components allows the AI to understand "Context" and "Goal" as deeply as a human would.

### The 8 Core Components

#### 1. Role 👤
**Also known as:** Persona, System Prompt
**Purpose:** Defines the AI's perspective, tone, and expertise.
**Standard:** "Act as [Specific Role]"

```markdown
# Role
You are a Human Resources Director at a global tech company with over 10 years of experience.
You specialize in recruiting top-tier engineers and business professionals internationally.
```

#### 2. Context 🗺️
**Also known as:** Background, Scene Setting
**Purpose:** Explains *why* the task is needed and the situation.

```markdown
# Context
- Our company is expanding globally, and hiring international talent is urgent.
- We want to draft a personalized scout email to a candidate found on LinkedIn, not a generic job board posting.
```

#### 3. Goal 🎯
**Also known as:** Objective, Desired Outcome
**Purpose:** Clearly states what you want to achieve.

```markdown
# Goal
To create an attractive, personalized scout email in English that makes the candidate want to reply.
```

#### 4. Constraints ⚠️
**Also known as:** Rules, Boundaries
**Purpose:** Sets specific rules the AI must follow.

```markdown
# Constraints
- Include all information listed in the job description.
- Use a natural, polite business tone appropriate for the US market.
- Do not use slang or overly casual expressions.
```

#### 5. Execution Instructions 🚀
**Also known as:** Steps, Procedure
**Purpose:** Breaks down the task into actionable steps.

```markdown
# Instructions
[Step 1] Extract 3 key points from the {article}.
[Step 2] Explain each point in simple terms suitable for a 5th grader.
[Step 3] Summarize the entire content within 300 words.
```

**💡 Why `[Step 1]` instead of `Step 1` or `1.`?**

Bracketed notation provides structural benefits for prompt engineering workflows:

| Notation | Example | Consideration |
|:---------|:--------|:--------------|
| **Plain Text** | `Step 1: Analyze the data` | Works, but harder to reference in downstream prompts. |
| **Numbered List** | `1. Analyze the data` | Works, but Markdown renderers may reformat numbering. |
| **Bracketed** | `[Step 1] Analyze the data` | ✅ **Recommended.** Explicit identifiers that can be referenced across prompt chains. |

**Recommended Notation:**
*   `[Step 1]`, `[Step 2]`, etc. for general-purpose prompts.
*   `[C1]`, `[C2]`, etc. (Command 1, 2...) for prompts where you want to emphasize that these are **executable commands**, not suggestions.

**Why bracketed notation is recommended:**
*   **Task decomposition:** Each bracketed step becomes a discrete unit the LLM can focus on individually.
*   **HITL (Human-in-the-Loop):** Bracketed steps serve as natural checkpoints for human review between stages.
*   **Cross-referencing:** Downstream prompts can reference `[Step 2]` output unambiguously—essential in prompt chaining.
*   **Output separation:** Results from each step can be extracted and processed independently.

```markdown
✅ Recommended:
[Step 1] Analyze the {data} and output as {analysis}.
[Step 2] Using {analysis}, generate a summary.
```

#### 6. Few-shot Prompting (Examples) 💡
**Purpose:** Shows the AI *how* to answer by providing examples. "Show, don't tell."

```markdown
# Examples
Input: "English Learning App"
Output: "15-Minute Sprint English"

Input: "Fitness Service"
Output: "5-Minute Muscle Habit"
```

#### 7. Output Format 📄
**Purpose:** Specifies the structure of the response.

```markdown
# Output Format
- Bullet points
- Format: "Title: Description"
- Total length: Under 500 words
```

#### 8. Variables (Input Data) 📝
**Purpose:** Provides the raw data for the task.

```markdown
{article}:
"""
(Paste the full text of the news article or report here)
"""
```

### Componentizing Prompts with Placeholders 🧩

**Purpose:** To make prompts reusable as templates.

```markdown
# Goal
Summarize the content of {article} for a primary school student.

# Constraints
- No jargon.
- Under 300 words.

# Variables
{article}:
"""
(Paste text here)
"""
```

---

## Structured Reasoning

> **Important**: Enterprise business processes (legal document analysis, financial risk assessment, etc.) are not simple tasks that can be completed with a single instruction. Here, the design of **reasoning processes (Process Flow)**—how to make the model "think"—becomes critical.

### Structured Chain of Thought (SCoT)

The instruction "Think step-by-step" (Chain of Thought: CoT) is widely known. Some frontier models (Claude with extended thinking, OpenAI o-series) now perform chain-of-thought reasoning internally when enabled, while others (Claude Opus/Fable/Sonnet 5 in standard mode, GPT-5.6 Sol, Gemini 3.1 Pro) do so only when prompted. Regardless, the value of SCoT has **not** diminished—it has shifted. The point is no longer to *make* the model think, but to **structure, observe, and audit** how it thinks. In enterprise systems, this thought process needs to be **captured as structured data**.

> **Note:** User-defined `<thinking>` tags in prompts and provider-native extended thinking (e.g., Claude's `thinking` API parameter, OpenAI reasoning tokens) are distinct mechanisms. The former is a prompt technique that structures visible output; the latter is a model feature controlled via API parameters that may return summaries rather than full reasoning. This section covers the prompt technique.

#### Recommended Pattern: Separation with XML Tags

Anthropic's guidelines recommend using XML tags to clearly separate the thinking process from the final answer.

```markdown
# Instructions
Analyze the following problem and output your thought process and final answer separately.

<thinking>
[Output reasoning steps, evidence, and intermediate calculations here]
1. Analyzing user intent...
2. Extracting relevant data...
3. Verifying logical consistency...
</thinking>

<answer>
[Output only the final answer here]
</answer>
```

**Benefits:**
- System can present only the `<answer>` tag contents to end users
- `<thinking>` tag contents can be logged for auditing and debugging
- "Glass Box" approach that prevents AI decision-making from being a black box

### Chain of Verification (CoVe)

For domains requiring high accuracy (medical, legal, compliance), the **Chain of Verification (CoVe)** pattern is a recommended technique for structured self-checking.

#### CoVe Standard Flow

```markdown
# Process for Generating Verified Answers

[C1] Draft (Initial Generation)
Generate an initial answer to {question}.

{draft}:
"""
(Initial answer)
"""

[C2] Plan Verification
Identify claims in {draft} that need fact-checking and create verification questions.

{verification_questions}:
"""
1. Verification question 1: ...
2. Verification question 2: ...
3. Verification question 3: ...
"""

[C3] Execute Verification
Answer {verification_questions} using external knowledge or your knowledge base.

{verification_results}:
"""
1. Answer 1: ... (Accurate/Needs correction)
2. Answer 2: ... (Accurate/Needs correction)
3. Answer 3: ... (Accurate/Needs correction)
"""

[C4] Revise
Based on {verification_results}, revise {draft} and generate the final answer.

{final_answer}:
"""
(Verified final answer)
"""
```

**Use Cases:**
- Medical information accuracy verification
- Legal document compliance checking
- Technical documentation fact-checking

### Chain of Density (CoD)

For summarization tasks, **Chain of Density (CoD)** is an effective method for preventing information loss while maintaining conciseness.

#### CoD Standard Flow

```markdown
# Iterative Summary Refinement

[C1] Initial Summary
Summarize {article} in approximately 100 words.

{summary_v1}:
"""
(Initial summary)
"""

[C2] Entity Addition (Round 1)
Add 1-2 important entities (proper nouns, numbers, dates) from {article} to {summary_v1},
and rewrite it at the same length (approximately 100 words).

{summary_v2}:
"""
(Entity-enhanced version)
"""

[C3] Entity Addition (Round 2)
Add 1-2 more important entities to {summary_v2},
and rewrite it at the same length.

{summary_v3}:
"""
(Further refined summary)
"""

[C4] Final Adjustment
Review {summary_v3} and adjust the balance between information density and readability.

{final_summary}:
"""
(Final summary)
"""
```

**Benefits:**
- Better information coverage than single-pass summarization
- Prevents omission of important numbers and proper nouns
- Particularly effective for news monitoring and meeting minutes

### Reasoning Pattern Selection Criteria

| Pattern | Purpose | Use Case |
|:--------|:--------|:---------|
| **SCoT** | Visualize thought process | Complex decision-making, debugging needed |
| **CoVe** | Verify facts | Medical, legal, compliance scenarios |
| **CoD** | Optimize information density | Summarization, report creation, meeting minutes |

---

## Prompt Chaining & Context Management

> **Important**: Real-world AI applications often require sequences of prompts ("chains") or multi-turn conversations. This section covers how to manage data flow, prevent context pollution, and trace dependencies.

### Terminology Mapping

| Term | Definition |
| :--- | :--- |
| **Prompt Chaining** | Executing multiple prompts sequentially to solve complex tasks. |
| **Multi-turn Conversation** | Maintaining context across multiple user-AI interactions. |
| **Context Pollution** | The accumulation of irrelevant or conflicting information in the context window. |

### Core Principles of Multi-turn Dialog

#### 1. Explicitly Reset Context
When switching topics or moving from testing to production, explicitly instruct the AI to ignore previous context.

```markdown
# Turn 2: Production Phase
【IMPORTANT】 Ignore all previous conversation history. Use ONLY the following {production_data}.

{production_data}:
"""
(Real data)
"""
```

#### 2. Define Variable Scope
Clearly state which variables are active for the current turn.

```markdown
# Turn 1: Testing
{test_data}: "Sample 123"

# Turn 2: Production
【IMPORTANT】 Discard {test_data}. Use {live_data} below.
{live_data}: "Real 456"
```

### Chaining Design Patterns

#### Pattern 1: Sequential Chain (Linear)
**Flow:** Step 1 → Step 2 → Step 3

**Best Practice:** Explicitly output variables in Step 1 to be used in Step 2.

```markdown
# Turn 1: Analysis
[Step 1] Analyze the {student_response} and extract the following:

{analysis_result}:
"""
(Analysis here)
"""

{skill_level}:
"""
(Beginner/Intermediate/Advanced)
"""

---

# Turn 2: Evaluation
Using the {analysis_result} and {skill_level} from the previous turn, propose 3 specific improvements.
```

#### Pattern 2: Feedback Loop (Human-in-the-Loop)
**Flow:** AI → Human Review → AI → Human Review

```markdown
[Step 1] Generate the analysis.

【IMPORTANT】 Stop here. Wait for user confirmation.
Do not proceed to the next step until approved.

---

# Turn 2 (After User Approval)
[Step 2] Compare with the model answer.
```

### Data Dependency Tracing

When reviewing prompt chains, verify the data flow:

1.  **Is the input defined?**
    *   ❌ `Summarize the article.` (Which article?)
    *   ✅ `{article}: """...""" Summarize {article}.`
2.  **Is the previous output captured?**
    *   ❌ `Analyze it.` -> `Use the result.` (Ambiguous)
    *   ✅ `Output as {analysis}.` -> `Use {analysis}.`
3.  **Is the context clean?**
    *   Ensure test data isn't leaking into production prompts.

---

## Information Management (RAG & Memory)

> **Rule:** "Pass only what is needed" > "Pass everything"
>
> **Scope Note (2026):** This section covers classical RAG (retrieve → inject) patterns. With the rise of agentic AI (Claude Code, Codex, etc.) that can directly read files, search the web, and traverse codebases, the boundary between "retrieval" and "agent tool use" is blurring. The principles below—filtering, ranking, and passing only what is needed—remain valid regardless of retrieval method.

### RAG (Retrieval-Augmented Generation) Best Practices

**❌ Anti-pattern: Dumping all search results**
```python
results = search(query, k=100) # Too many
context = "\n".join(results)   # Noise overload
```

**✅ Best Practice: Filter and Rank**
```python
results = search(query, k=10)
filtered = [r for r in results if r.score > 0.7]
context = "\n".join([str(r) for r in filtered[:3]])
```

**Benefits:**
-   Reduces hallucinations.
-   Lowers token costs.
-   Improves response latency.

---

## LLMOps (Operations Management)

> **Important**: In enterprise systems, prompts are not "write once and forget" assets—they need to be continuously managed and monitored. This section covers standardized management practices from an LLMOps (Large Language Model Operations) perspective.

### Prompt Version Control

Prompt versioning with semantic versioning (v0.1.0, v0.2.0, etc.) in an external prompt registry, rather than hardcoding prompts in source code, is a best practice.

#### Version Control Best Practices

```markdown
# Prompt Header Example
# PROMPT_ID: review-prompt-v0.3.0
# CREATED: 2025-12-01
# UPDATED: 2025-12-08
# AUTHOR: team-name
# DESCRIPTION: System prompt for reviewing student prompts

# Role
You are an experienced prompt engineer.
...
```

#### Semantic Versioning for Prompts

| Version Change | Example | Content Changed |
|:---------------|:--------|:----------------|
| **Major (Breaking)** | v0.x → v1.0.0 | Stable release, public API contract established |
| **Minor (Feature)** | v1.0.0 → v1.1.0 | New sections added, constraints added (backward-compatible) |
| **Patch (Bug fix)** | v1.1.0 → v1.1.1 | Typo fixes, minor wording adjustments |

> **Note:** During initial development (`0.y.z`), any version bump may include breaking changes. SemVer stability guarantees apply from `v1.0.0` onward.

#### Registry Management Example

```python
# Prompt registry implementation example
prompt_registry = {
    "review-prompt": {
        "latest": "v0.3.0",
        "versions": {
            "v0.3.0": "prompts/review-prompt-v0.3.0.md",
            "v0.2.0": "prompts/review-prompt-v0.2.0.md",
            "v0.1.0": "prompts/review-prompt-v0.1.0.md",
        }
    }
}

# Usage
prompt = load_prompt("review-prompt", version="v0.3.0")
# or
prompt = load_prompt("review-prompt", version="latest")
```

**Benefits:**
- Non-engineers (domain experts) can modify prompts
- Governance: approval workflows before production deployment
- Automated performance evaluation before/after changes to prevent regression

### Observability

A "Glass Box" approach to transparentize AI decision-making is essential for meeting enterprise compliance requirements.

#### Observability Checklist

- [ ] Is input data summary being recorded?
- [ ] Are tools and referenced documents traceable?
- [ ] Is the thought process (`<thinking>` tags, etc.) being saved to logs?
- [ ] Can causes be identified when errors occur?
- [ ] Are output quality metrics being collected?

### Evaluation and Testing

Building a testing framework to evaluate the impact of prompt changes is critical.

| Aspect | Evaluation Method | Example |
|:-------|:------------------|:--------|
| **Accuracy** | Comparison with Ground Truth | Match rate with expected output |
| **Consistency** | Variance across multiple runs | Same result in how many of 10 runs? |
| **Robustness** | Edge case behavior | Empty input, long input, special characters |
| **Cost** | Token usage | Can same quality be achieved at lower cost? |

### Governance Framework

#### Change Management Flow

```
1. Propose → Create PR for prompt change
2. Review  → Content review by domain expert + syntax check by engineer
3. Test    → Evaluation in staging environment + regression tests
4. Approve → Confirm quality criteria are met
5. Deploy  → Canary release, then full rollout
6. Monitor → Continuous quality metrics + automatic anomaly alerts
```

---

## Anti-patterns

### ❌ Anti-pattern 1: Using Full-width Characters
(Common in CJK environments, but relevant globally for copy-paste errors)

```markdown
# Bad Example
{variable}：
"""
Data
"""
```
**Issue:** The colon `：` is a full-width character and not recognized as a standard separator by code parsers. Always use standard ASCII `:`.

### ❌ Anti-pattern 2: Confusing Headers with Variables

```markdown
# Bad Example
# Target Audience
30s Male
```
**Issue:** `#` creates a header structure. The AI sees "Target Audience" as a section title, not a variable definition.

### ❌ Anti-pattern 3: Implicit References

```markdown
# Bad Example
The target is a 30s male earning $80k.
Create a proposal for the target above.
```
**Issue:** "The target above" is ambiguous.

**Correct:**
```markdown
{target}: """30s male earning $80k"""
Create a proposal for {target}.
```

### ❌ Anti-pattern 4: Long Text without Delimiters

```markdown
# Bad Example
Based on the following summary create an idea.
This service is an AI platform... (long text) ...
```
**Issue:** It's unclear where the data ends and instructions begin.

**Correct:**
```markdown
{summary}:
"""
This service is an AI platform... (long text) ...
"""
Based on {summary}, create an idea.
```

---

## Debugging Best Practices

### 1. "Glass Box" Technique (Force Intermediate Output)

Add a "magic phrase" to your prompt to reveal the AI's thought process.

```markdown
【IMPORTANT】 Show your step-by-step reasoning and all intermediate outputs. Do not skip any steps.
```

**Effect:**
-   Visualizes where the logic breaks.
-   Improves accuracy via Chain-of-Thought.

### 2. Variable Inspection

Ask the AI to echo back the variables it received before processing.

```markdown
# Debug Step
[D1] List all input variables in a table format to verify content.
[D2] Check if any variable is empty or malformed.
[D3] If issues are found, stop and report the error.
```

### 3. Error Isolation Checklist

If a prompt fails, check:

1.  **Syntax:** Are delimiters (`"""`) closed? Are variable names consistent?
2.  **Structure:** Are steps clearly numbered (`[Step 1]`)?
3.  **Specificity:** Are instructions concrete? (e.g., "Summarize in 3 bullet points" vs "Summarize well")
4.  **Context:** Is the AI confused by previous conversation history? (Try a fresh session)

---

## Context Engineering

> **Note (2026):** The industry has shifted its vocabulary from "prompt engineering" to "context engineering"—a term popularised by Andrej Karpathy (June 2025) and subsequently adopted by Anthropic, Gartner, and LangChain. This specification was written before the term took hold, but its contents already address the core of context design.

### What This Spec Already Covers

| Section | Context Engineering Relevance |
|:--------|:------------------------------|
| **§ 5 Structuring Patterns** | Defines how context is organised: Role, Context, Goal, Constraints—8 structural components. |
| **§ 6 Structured Reasoning** | Loop design (CoVe, CoD) for iterative context refinement and verification. |
| **§ 7 Prompt Chaining** | Context management across multi-step interactions. Data dependency tracking and context degradation prevention. |
| **§ 1.3 Reproducibility** | Eliminating implicit context dependencies. Managing context explicitly by principle. |
| **§ 8 LLMOps** | Version control, observability, and governance of context artifacts. |

### What This Spec Does Not (Yet) Cover

The following patterns are increasingly important in agentic AI workflows and are candidates for future versions:

-   **Persistent context files** (e.g., `CLAUDE.md`, project rule files) — context that survives beyond a single conversation.
-   **Tool and agent definitions** — specifying what tools an AI can use, when, and with what constraints.
-   **Structured output schemas** (JSON mode, function calling) — constraining the shape of AI output at the API level.
-   **Multi-agent context passing** — how context flows between cooperating agents.

### Prompt Engineering Is Not Dead

Prompt engineering was not replaced by context engineering—it was **subsumed**. A prompt is one component of context. As the scope of what we manage expands (system prompts, tool definitions, agent instructions, persistent files), the syntax and quality discipline that this specification provides becomes **more** important, not less.

---

## 🔒 Security Considerations

### Delimiters as Defense-in-Depth

Structured delimiters (XML tags, triple quotes) significantly **reduce** the risk of prompt injection by clearly separating instructions from user-supplied data. However:

> [!CAUTION]
> **No delimiter alone can guarantee 100% injection prevention.** For production systems handling untrusted input, implement additional safeguards:
> - Input validation and sanitization
> - Output filtering and content moderation
> - Privilege separation (separate prompts for different trust levels)
> - Regular security audits of prompt templates

**Best Practice:** Treat delimiters as one layer in a comprehensive security strategy, not as a complete solution.

> **Indirect Prompt Injection:** In systems that incorporate external content (RAG-retrieved documents, tool outputs, user-uploaded files), the injection surface extends beyond direct user input. Apply the same delimiter discipline to all untrusted content injected into prompts programmatically—wrap retrieved passages and tool results in delimiters just as you would user input.

---

## 🌍 Language Policy

### Authoritative Version

- **English version (`STANDARDS.md`)** is the authoritative source of truth.
- **Japanese version (`STANDARDS_ja.md`)** and other translations are community-maintained.
- For any conflicts or ambiguities, the English version takes precedence.

### Translation Guidelines

If you're maintaining a translation:

1. Keep technical terms in English with local language explanations (e.g., "Few-shot Prompting (数例提示)").
2. Use the Terminology section below as your reference.
3. Add a header note: `> This is a translation of STANDARDS.md v0.4.0. Last synced: [DATE]`

See [CONTRIBUTING.md](CONTRIBUTING.md) for translation workflow details.

---

## 📚 Terminology

| English | Definition |
|:--------|:-----------|
| **Prompt** | The complete input text sent to an LLM, including instructions and data. |
| **Prompt Engineering** | The practice of designing effective prompts to achieve desired LLM outputs. Now understood as a subset of Context Engineering. |
| **Context Engineering** | The discipline of designing, creating, and managing all information provided to an AI system—including prompts, documents, tool definitions, and persistent files. |
| **Few-shot Prompting** | Providing examples within the prompt to guide the AI's response format and style. |
| **Chain-of-Thought (CoT)** | Prompting technique that asks the AI to show its reasoning steps. |
| **Delimiter** | Symbols (e.g., `"""`, `<tag>`) that mark boundaries between data and instructions. |
| **Prompt Injection** | Malicious or unintended input that hijacks the AI's instructions. |
| **Context Window** | The maximum amount of text (in tokens) an LLM can process in a single request. |
| **Prompt Chaining** | Executing multiple prompts sequentially to solve complex tasks. |
| **RAG (Retrieval-Augmented Generation)** | Technique combining information retrieval with LLM generation. |
| **System Prompt** | The initial instruction that defines the AI's role and behavior. |
| **User Prompt** | The specific task or query from the end user. |
| **Agent** | An AI system that can use tools, make decisions, and take multi-step actions autonomously. |
| **Tool Use / Function Calling** | The ability for an LLM to invoke external tools (APIs, file operations, search) as part of its response. |
| **MCP (Model Context Protocol)** | An open protocol for connecting AI agents to external tools and data sources. |
| **Structured Output** | Constraining LLM output to a predefined schema (e.g., JSON mode). Distinct from function calling, which requests actions rather than constraining response format. |
| **Variable** | A placeholder (e.g., `{article}`) that will be replaced with actual data. |
| **Template** | A reusable prompt structure with variables for different inputs. |

---

## 🙏 Credits

### Original Editor

**Takaho Hatanaka** (2024) - Compiled and synthesized best practices from OpenAI, Anthropic, Google, and community contributions into this structured standard.

### Philosophy

This standard was created by **"The Nameless Architect"** philosophy: focusing on systematic engineering principles rather than "magic tricks." The goal is to establish prompt engineering as a legitimate discipline with testable, reproducible methods.

### Contributors

This standard is maintained by the community. We welcome contributions!

- See [CONTRIBUTING.md](CONTRIBUTING.md) to propose improvements
- Submit translations via Pull Request
- Report issues or suggest enhancements on GitHub

### Acknowledgments

This work synthesizes public best practices from:
- OpenAI Prompt Engineering Guide
- Anthropic Claude Prompt Library
- Google Gemini Documentation
- LangChain Community Patterns

---

> **Version History**: This document is a living standard. Version history and changelog are tracked via Git tags and GitHub Releases.
> 
> **Last Updated**: 2026-08-08
