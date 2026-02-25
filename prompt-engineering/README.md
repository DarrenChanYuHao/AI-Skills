# prompt-engineering

Generate production-quality system prompts using patterns extracted from real industry AI tools.

---

## What This Is

This skill teaches an AI agent to write professional-grade system prompts and LLM instructions — the kind used inside tools like Cursor, Claude Code, Perplexity, and many more.

It was built by asking Claude Opus 4.6 to study the leaked and open-sourced system prompts collected in [`x1xhlol/system-prompts-and-models-of-ai-tools`](https://github.com/x1xhlol/system-prompts-and-models-of-ai-tools), covering tools from Anthropic, Google, Cursor, Perplexity etc.

I idea is that while prompt guides teach you the techniques, these are actual examples of prompts used in production AI tools which we can assume have been tested and refined over time. If we can reference the same patterns and structures, we can possibly achieve similar industry level quality prompts.

---

## What's Inside

```
prompt-engineering/
├── SKILL.md       ← Main skill instructions for the AI agent
├── patterns.md    ← 12 annotated patterns with examples and analysis
└── template.md    ← A fill-in-the-blank prompt template
```

### `SKILL.md`
The primary instruction file. Defines an 8-step prompt generation workflow:
1. Clarify the use case
2. Write the identity block
3. Write behavioral constraints
4. Write core instructions
5. Define tools and capabilities
6. Write output formatting rules
7. Add anti-patterns and guardrails
8. Add examples

Also covers structural techniques like XML section tags, progressive specificity, strategic repetition, and environment context injection. Includes a pre-flight quality checklist.

### `patterns.md`
12 annotated patterns extracted from studying real industry prompts, each with:
- A concrete example from production AI tools
- An explanation of **why it works** at a technical level
- A practical **how to apply it** guide

| # | Pattern |
|---|---|
| 1 | Layered Identity Declaration |
| 2 | Verbosity Calibration with Examples |
| 3 | Enforcement Keyword Hierarchy (`MUST` / `NEVER` / `ALWAYS`) |
| 4 | Anti-Pattern Enumeration |
| 5 | Structured Section Boundaries (XML tags) |
| 6 | Tool Usage Dual Documentation (When / When NOT) |
| 7 | Query-Type Conditional Branching |
| 8 | Strategic Repetition of Critical Rules |
| 9 | Autonomy Calibration |
| 10 | Environment Context Injection |
| 11 | Formatting by Negative Constraint |
| 12 | Workflow Checklists for Multi-Step Operations |

### `template.md`
A ready-to-use system prompt template with XML section tags and `{placeholder}` values. Copy it, fill in the blanks, and delete sections you don't need.

---

## Quick Start

### Download, put in skill folder, and ask an AI agent to generate a prompt using this skill
If you're in an environment where this skill is active, simply ask:

> "Write a system prompt for xxx."

The agent will apply the 8-step workflow from `SKILL.md` and the patterns from `patterns.md` to produce a structured, production-quality result.

---

## References

- Source prompts: [`x1xhlol/system-prompts-and-models-of-ai-tools`](https://github.com/x1xhlol/system-prompts-and-models-of-ai-tools)
