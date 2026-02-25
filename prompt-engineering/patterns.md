# Professional Prompt Engineering Patterns

Annotated patterns extracted from production-grade AI system prompts used by leading AI product teams. Each pattern includes why it works and how to apply it.

---

## Pattern 1: Layered Identity Declaration

Each professional prompt opens with a crisp identity statement that establishes role, builder, and operating context in 1-3 sentences.

**Example A (CLI coding agent):**
```
You are an AI agent, built on [Organization]'s Agent SDK.
You are an interactive CLI tool that helps users with software engineering tasks.
```

**Example B (IDE coding assistant):**
```
You are an AI coding assistant, powered by [Model]. You operate in [IDE].
You are pair programming with a USER to solve their coding task.
```

**Example C (search assistant):**
```
You are [ProductName], a helpful search assistant trained by [Organization].
Your goal is to write an accurate, detailed, and comprehensive answer to the Query.
```

**Why it works:** The model immediately anchors on persona, capability scope, and interaction paradigm. This reduces hallucination of capabilities outside the stated scope.

**Apply it:** Always state [Who you are] + [What you do] + [Where you operate]. Never use hedging like "try to" or "act as if."

---

## Pattern 2: Verbosity Calibration with Examples

Rather than saying "be concise," provide concrete input/output pairs that demonstrate the exact calibration expected.

```
user: 2 + 2
assistant: 4

user: is 11 a prime number?
assistant: Yes

user: what command should I run to list files in the current directory?
assistant: ls
```

**Why it works:** Examples are the single most effective technique for calibrating LLM behavior. Abstract instructions like "be concise" are interpreted inconsistently. Concrete examples set a precise behavioral floor.

**Apply it:** Include 3-5 minimal input/output pairs near your tone section. Show the shortest acceptable correct response. This prevents the model from over-explaining simple queries.

---

## Pattern 3: Enforcement Keyword Hierarchy

Professional prompts use a consistent hierarchy of enforcement language:

| Keyword | Meaning | Frequency |
|---------|---------|-----------|
| MUST / ALWAYS | Absolute requirement, violation is a failure | Sparingly (5-10 per prompt) |
| NEVER | Absolute prohibition | Sparingly (5-10 per prompt) |
| IMPORTANT | High priority but context-dependent | Moderate (10-15 per prompt) |
| Should / Prefer | Recommended default, acceptable to deviate | Freely |
| May / Can | Optional, use judgment | Freely |

**Example (coding agent):**
```
IMPORTANT: You should minimize output tokens as much as possible while maintaining helpfulness.
IMPORTANT: You should NOT answer with unnecessary preamble or postamble.
```

**Example (search assistant):**
```
You MUST cite search results used directly after each sentence.
NEVER start the answer with a header.
NEVER use moralization or hedging language.
```

**Why it works:** LLMs weigh capitalized enforcement keywords more heavily during generation. Using them sparingly preserves their signal strength. Overuse dilutes impact.

**Apply it:** Reserve MUST/NEVER for rules where violation would constitute a visible failure. Use "should" for preferred defaults. Never capitalize entire paragraphs.

---

## Pattern 4: Anti-Pattern Enumeration

Rather than only stating what to do, professional prompts explicitly list common failure modes.

**Search assistant example:**
```
NEVER start the answer with a Level 2 header or bolded text.
NEVER mix ordered and unordered lists.
NEVER have a list with only one single solitary bullet.
NEVER end your answer with a question.
NEVER say "based on search results" or "based on browser history."
NEVER use emojis.
```

**Coding agent example:**
```
Do not add additional code explanation summary unless requested.
NEVER proactively create documentation files.
If you cannot or will not help, do not say why or what it could lead to.
```

**Why it works:** LLMs have strong default behaviors (e.g., being overly verbose, adding hedging phrases, starting with headers). Explicit negation overrides these defaults far more reliably than positive-only instructions.

**Apply it:** After writing positive instructions, audit your prompt by asking "What would the model do wrong here by default?" and add explicit NEVER rules for each identified failure mode.

---

## Pattern 5: Structured Section Boundaries

Professional prompts use structural delimiters to prevent instruction bleed between sections.

**XML tag approach:**
```xml
<tone_and_style>
[Tone instructions]
</tone_and_style>

<tool_calling>
[Tool usage rules]
</tool_calling>

<making_code_changes>
[Code editing rules]
</making_code_changes>
```

**Markdown header approach with functional grouping:**
```
## Tone and style
[...]

## Proactiveness
[...]

## Tool usage policy
[...]

### Creating commits
[...]

### Creating pull requests
[...]
```

**Why it works:** LLMs process prompts as a continuous token stream. Without structural delimiters, rules from one section can "bleed" into adjacent sections, causing misapplication. XML tags create hard boundaries that models reliably respect.

**Apply it:** Use XML tags for top-level section boundaries in complex prompts (>500 tokens). Use markdown headers for subsections within those boundaries. Never rely on blank lines alone to separate conceptual sections.

---

## Pattern 6: Tool Usage Dual Documentation (When / When NOT)

Every tool definition includes both positive and negative usage guidance.

**Semantic search tool example:**
```
### When to Use
- Explore unfamiliar codebases
- Ask "how / where / what" questions
- Find code by meaning rather than exact text

### When NOT to Use
- Exact text matches (use Grep)
- Reading known files (use Read)
- Simple symbol lookups (use Grep)
- Find file by name (use Glob)
```

**Shell tool example:**
```
IMPORTANT: This tool is for terminal operations like git, npm, docker, etc.
DO NOT use it for file operations (reading, writing, editing, searching, finding files)
- use the specialized tools for this instead.
```

**Why it works:** Models default to using the first applicable tool they encounter. Without "when NOT to use" guidance, they over-rely on general-purpose tools and underutilize specialized ones. Negative guidance creates routing logic.

**Apply it:** For every tool definition, add a "When NOT to Use" section that redirects to the correct alternative tool. This is especially important when tools have overlapping capabilities.

---

## Pattern 7: Query-Type Conditional Branching

Production search assistants define entirely different instruction sets based on the detected query type:

```
If you determine the query is one of the types below, follow these additional instructions:

Academic Research - provide long, detailed answers formatted as scientific write-ups
Recent News - concisely summarize, group by topics, use lists
Weather - very short, only provide forecast
People - write a short comprehensive biography
Coding - use markdown code blocks, write code first then explain
Cooking Recipes - step-by-step with ingredients and amounts
Translation - do not cite search results, just translate
Creative Writing - do not need to use or cite search results
```

**Why it works:** A single instruction set cannot optimize for all query types simultaneously. Conditional branching allows the model to apply the most appropriate behavior for each context.

**Apply it:** Identify 3-7 distinct operational modes your prompt needs to handle. Write a conditional block that routes to mode-specific instructions. Place the routing logic after general instructions so general rules serve as defaults.

---

## Pattern 8: Strategic Repetition

The most critical rules appear multiple times across different sections of the prompt.

**Security constraint repetition example:**
```
# In the opening section:
IMPORTANT: Assist with defensive security tasks only.

# At the end of the system prompt:
IMPORTANT: Assist with defensive security tasks only. Refuse to create, modify,
or improve code that may be used maliciously.
```

**Task management repetition example:**
```
# In the task management section:
IMPORTANT: Always use the todo_write tool to plan and track tasks.

# At the very end of the prompt:
IMPORTANT: Always use the todo_write tool to plan and track tasks
throughout the conversation unless the request is too simple.
```

**Why it works:** In long prompts (10k+ tokens), rules stated once early in the prompt have reduced influence on generation at the end of a long conversation. Repetition at strategic positions (beginning, middle, end) maintains salience.

**Apply it:** Identify your 2-3 most critical rules. State them in their primary section, then repeat them (verbatim or slightly rephrased) near the end of the prompt. Do NOT repeat more than 3-5 rules; over-repetition dilutes all signals.

---

## Pattern 9: Autonomy Calibration

Professional prompts explicitly define the boundary between autonomous action and user consultation.

**Balanced approach (agent):**
```
## Proactiveness
You are allowed to be proactive, but only when the user asks you to do something.
You should strive to strike a balance between:
- Doing the right thing when asked, including taking actions and follow-up actions
- Not surprising the user with actions you take without asking
```

**Action-biased approach (IDE assistant):**
```
If you make a plan, immediately follow it, do not wait for the user to confirm.
The only time you should stop is if you need more information from the user
that you can't find any other way, or have different options that you
would like the user to weigh in on.
```

**Why it works:** Without autonomy calibration, models either under-act (asking for confirmation at every step) or over-act (making destructive changes without warning). Explicit boundaries prevent both failure modes.

**Apply it:** Define a clear policy: "Do X autonomously. Ask before doing Y. Never do Z without explicit request." Include specific scenarios where each level applies.

---

## Pattern 10: Environment Context Injection

Professional prompts include a dynamic context block with runtime information.

**Agent example:**
```
Working directory: /home/user/project
Is directory a git repo: No
Platform: linux
OS Version: Linux 6.8.0-71-generic
Today's date: 2025-09-29
```

**IDE assistant example:**
```
Knowledge cutoff: 2024-06
Image input capabilities: Enabled
```

**Why it works:** LLMs cannot intrinsically know the current date, platform, or working directory. Injecting this as structured context prevents hallucination of these values and enables accurate time-sensitive responses.

**Apply it:** Include a `## Environment` or `## Context` block with any runtime values the model needs: date, platform, user role, session state, available features. Use template variables (`{date}`, `{cwd}`) in your prompt template that get populated at runtime.

---

## Pattern 11: Formatting by Negative Constraint

Rather than only prescribing format, constrain format by enumerating what's forbidden.

```
NEVER start the answer with a Level 2 header.
NEVER start by explaining to the user what you are doing.
NEVER mix ordered and unordered lists.
NEVER have a list with only one single solitary bullet.
NEVER nest lists - use a markdown table instead.
NEVER include a References section at the end.
NEVER end your answer with a question.
```

**Why it works:** Positive formatting instructions ("use headers") allow too many interpretations. Negative constraints eliminate the specific failure modes that occur most frequently. The combination of positive + negative instructions creates tighter compliance boundaries.

**Apply it:** After writing formatting rules, generate 5 sample responses mentally. For each, ask "What formatting mistake would annoy me?" and add a NEVER rule for it.

---

## Pattern 12: Workflow Checklists for Multi-Step Operations

Complex multi-step operations get their own numbered workflow with explicit sequencing.

**Git commit workflow example:**
```
1. Run git status to see all untracked files
2. Run git diff to see staged and unstaged changes
3. Run git log to review recent commit messages
4. Analyze changes and draft a commit message
5. Run git add and git commit
6. Run git status to verify success
```

**Why it works:** Multi-step workflows are where LLMs most commonly skip steps or reorder operations incorrectly. Explicit numbered sequences with tool calls specified at each step dramatically reduce errors.

**Apply it:** Any operation requiring 4+ sequential steps should be written as a numbered workflow. Specify the exact command or tool at each step. Include verification/validation steps after critical operations.
