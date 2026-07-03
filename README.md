# agent-skills

A collection of portable [Agent Skills](https://www.anthropic.com/news/skills) — reusable
instructions and resources that extend AI coding agents with specialized workflows.

Skills here use a plain, tool-agnostic format (a `SKILL.md` with YAML frontmatter plus any
bundled resource files), so the same folder works with either **Claude Code** or **opencode**.

## Skills

| Skill | What it does |
|---|---|
| [`visualize`](./visualize) | Generate rich, interactive single-file HTML visualizations (scrollytelling, hex inspectors, animated diagrams, score meters) that teach a technical topic instead of listing bullet points. |

## Installing a skill

Copy a skill's folder into your agent's skills directory:

```bash
# Claude Code
cp -r visualize ~/.claude/skills/

# opencode
cp -r visualize ~/.config/opencode/skills/
```

The agent picks it up automatically and loads it when a task matches the skill's
`description` in its frontmatter.

## Skill structure

```
<skill-name>/
  SKILL.md        # frontmatter (name + description) and the workflow instructions
  <resources...>  # optional: reference docs, snippets, scripts the skill points to
```

Keep `SKILL.md` focused on when to trigger and how to execute; push long reference
material into separate files (progressive disclosure) so the agent only loads detail
when it needs it.
