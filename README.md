# AI-Skills

A collection of **skills** I created to extend an AI agent's capabilities for tasks.

---

## What Are Skills?

A skill is a self-contained folder that teaches an AI agent *how to do something well*.

When a skill folder is active in an agent's environment (e.g. placed in `.cursor/skills/` or equivalent), the agent automatically detects and applies the relevant skill to matching requests.

---

## Skills

| Skill | Description |
|-------|-------------|
| [`prompt-engineering`](./prompt-engineering/README.md) | Generate production-quality system prompts using patterns extracted from real industry AI tools (Cursor, Claude, Perplexity, and more) |

---

## How to Use a Skill

1. **Clone this repo** (or copy the skill folder you need):
   ```bash
   git clone https://github.com/DarrenChanYuHao/AI-Skills.git
   ```

2. **Place the skill folder** where your agent looks for skills (e.g. `.cursor/skills/`).

3. **Ask the agent** to perform the task the skill covers. For example, with `prompt-engineering` active:
   > *"Write a system prompt for a customer support chatbot."*

   The agent will read `SKILL.md` and apply the documented workflow automatically.