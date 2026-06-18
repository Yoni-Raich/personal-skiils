# Personal Agent Skills

This is my personal collection of agent skills — reusable, composable AI instructions that power my day-to-day workflows across tools like Cursor, GitHub Copilot, and other AI coding assistants.

## What's here

- **Skills** — Focused prompt files that teach agents how to handle specific tasks (e.g. creating PRs, debugging drivers, querying internal tools).
- **Instructions** — Workspace-level context files (`copilot-instructions.md`) that give agents standing knowledge about a project.

## Structure

```
skills/       # Individual skill files (SKILL.md)
instructions/ # Workspace instruction files
```

## Usage

Skills are referenced by AI agents at runtime. Each skill is a self-contained markdown file with a description, trigger conditions, and step-by-step instructions the agent follows.
