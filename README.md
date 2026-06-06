# introduce-speccoding-workflow

A Claude Code skill for setting up the SpecCoding AI collaboration workflow in any project.

## What This Skill Does

This skill guides Claude Code to correctly introduce the [SpecCoding](https://github.com/beautifulSoup/speccoding-template) workflow into your project, handling two distinct scenarios:

- **New Project Mode**: Clone the full SpecCoding template skeleton, clean up sample content, and prepare for development.
- **Existing Project Mode**: Gradually adopt the workflow by only adding management files (`spec/`, `openspec/`, `CLAUDE.md`, `.claude/`) without touching existing code.

## Installation

Copy the skill into your project's `.claude/skills/` directory:

```bash
mkdir -p .claude/skills/introduce-speccoding-workflow
cp SKILL.md .claude/skills/introduce-speccoding-workflow/
```

## Usage

Once installed, simply tell Claude Code:

> "帮我在这个项目中引入 SpecCoding 工作流"
>
> "Initialize a new project with SpecCoding workflow"

Claude will automatically load this skill and follow the precise setup steps.

## Key Principles Enforced

| Principle | Why It Matters |
|-----------|---------------|
| **Never overwrite existing files** | Preserves `.gitignore`, `README.md`, `package.json` in existing projects |
| **No empty business directories** | Prevents misleading AI into thinking code is uninitialized |
| **Workflow only, no business code** | CI/CD, framework setup belong in specific OpenSpec changes |
| **Complete verification checklist** | Ensures `CLAUDE.md`, `spec/`, `openspec/`, `.claude/` are all present |

## License

MIT
