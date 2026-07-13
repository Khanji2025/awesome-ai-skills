# Contributing to Awesome AI Skills

We love community contributions! To ensure all skills work perfectly with Antigravity agents, please follow these structural guidelines.

## 1. Directory Structure
Every skill must reside in its own folder inside the `skills/` directory. The folder name should be lowercase with underscores (snake_case).

Example: `skills/my_awesome_skill/`

## 2. The `SKILL.md` File
Inside your skill's folder, you must create a file named exactly `SKILL.md`. This is the file the AI will read.

### Frontmatter (Required)
The top of your `SKILL.md` must contain YAML frontmatter with a `name` and `description`. These are used by the system to trigger the skill.

```yaml
---
name: "my_awesome_skill"
description: "A short sentence explaining what this skill does."
---
```

### Body
Below the frontmatter, write the markdown instructions for the AI.
*   **Keep it under 500 lines.** If your skill requires extensive documentation, place it in a `references/` folder next to your `SKILL.md` and instruct the AI to read it.
*   Be specific and provide clear rules or constraints.

## 3. Supporting Files
If your skill needs templates, scripts, or examples, place them inside your skill folder:
*   `skills/my_awesome_skill/scripts/`
*   `skills/my_awesome_skill/resources/`
*   `skills/my_awesome_skill/examples/`

## 4. Updating `skills.json`
Since this repo uses a top-level `skills.json` to export all skills, if you add a new category or change the structure, ensure `skills.json` is updated so users can discover your skill!
