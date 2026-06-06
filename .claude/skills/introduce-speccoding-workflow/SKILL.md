---
name: introduce-speccoding-workflow
description: Use when initializing a new project with SpecCoding workflow, or introducing SpecCoding AI collaboration workflow into an existing project. Use when a user asks to set up spec-driven development, OpenSpec, two-level spec system, or the seven-phase workflow in their codebase. Triggered by phrases like "introduce SpecCoding", "init project with SpecCoding", "set up the workflow", "add spec management".
---

# Introduce SpecCoding Workflow

Set up SpecCoding AI collaboration infrastructure in a project. Distinguish **new project** (clone full template skeleton) from **existing project** (gradual adoption, only add management files).

## When to Use

- User wants to bootstrap a new project with SpecCoding workflow
- User wants to add SpecCoding to an existing running project
- User asks to "set up spec-driven development" or "add OpenSpec"

**Do NOT use** when the project already has `spec/`, `openspec/`, `CLAUDE.md`, and `.claude/` all present.

## Core Decision: New vs Existing

```dot
digraph decision {
  "Start" [shape=doublecircle];
  "Has existing code?" [shape=diamond];
  "Existing project mode" [shape=box];
  "New project mode" [shape=box];
  "Start" -> "Has existing code?";
  "Has existing code?" -> "Existing project mode" [label="yes (src/, package.json, etc.)"];
  "Has existing code?" -> "New project mode" [label="no (empty dir)"];
}
```

## New Project Mode

**Principle: Only set up workflow skeleton. Do NOT initialize business code.**

1. **Clone template to temp directory**
   ```bash
   git clone https://github.com/beautifulSoup/speccoding-template.git /tmp/speccoding-template
   ```
   If the current directory already contains the template (has `CLAUDE.md` + `openspec/config.yaml`), use current dir as source instead.

2. **Copy skeleton files**
   ```bash
   cp /tmp/speccoding-template/CLAUDE.md ./
   cp -r /tmp/speccoding-template/spec ./
   cp -r /tmp/speccoding-template/openspec ./
   cp -r /tmp/speccoding-template/.claude ./
   ```

3. **Clean up template-specific content**
   - Delete `openspec/changes/archive/example-add-user-auth/` (sample change)
   - Ensure `backend/` `frontend/` `prototype/` only contain `.gitkeep` (no sample code)
   - Keep `spec/*.md` as TODO placeholders for the user to fill later

4. **Init git and commit**
   ```bash
   git init && git add -A && git commit -m "chore: bootstrap from SpecCoding template"
   ```

5. **Install prerequisites**
   ```bash
   npm install -g @studyzy/openspec-cn@latest
   npm install -g @anthropic-ai/claude-code
   ```

6. **Configure user.initials**
   ```bash
   git config --local user.initials <ask user for 2-4 letter initials>
   ```

## Existing Project Mode

**Principle: Only add management files. Do NOT touch existing code. Do NOT create empty business directories.**

1. **Inspect existing root files**
   ```bash
   ls -la ./
   ```
   Pay attention to: `.gitignore`, `README.md`, `package.json`, `LICENSE`, existing source directories.

2. **Create directories**
   ```bash
   mkdir -p spec openspec/changes/archive openspec/specs \
     .claude/commands/opsx \
     .claude/skills/openspec-apply-change \
     .claude/skills/openspec-archive-change \
     .claude/skills/openspec-explore \
     .claude/skills/openspec-propose
   ```

3. **Copy mandatory files from template**
   Source template from `/tmp/speccoding-template` (clone if not available locally).

   | Destination | Source |
   |-------------|--------|
   | `CLAUDE.md` | `speccoding-template/CLAUDE.md` |
   | `spec/requirements.md` | `speccoding-template/spec/requirements.md` |
   | `spec/design.md` | `speccoding-template/spec/design.md` |
   | `spec/tasks.md` | `speccoding-template/spec/tasks.md` |
   | `spec/devlog.md` | `speccoding-template/spec/devlog.md` |
   | `spec/structure.md` | `speccoding-template/spec/structure.md` |
   | `openspec/config.yaml` | `speccoding-template/openspec/config.yaml` |
   | `.claude/commands/opsx/apply.md` | `.claude/commands/opsx/apply.md` |
   | `.claude/commands/opsx/archive.md` | `.claude/commands/opsx/archive.md` |
   | `.claude/commands/opsx/explore.md` | `.claude/commands/opsx/explore.md` |
   | `.claude/commands/opsx/propose.md` | `.claude/commands/opsx/propose.md` |
   | `.claude/skills/openspec-apply-change/SKILL.md` | `.claude/skills/openspec-apply-change/SKILL.md` |
   | `.claude/skills/openspec-archive-change/SKILL.md` | `.claude/skills/openspec-archive-change/SKILL.md` |
   | `.claude/skills/openspec-explore/SKILL.md` | `.claude/skills/openspec-explore/SKILL.md` |
   | `.claude/skills/openspec-propose/SKILL.md` | `.claude/skills/openspec-propose/SKILL.md` |

   If the template has additional files under `.claude/` (new skills, settings.json, etc.), copy those too.

4. **Handle conflicts — NEVER overwrite**

   | File | Strategy |
   |------|----------|
   | `.gitignore` | **Append** only. Add OS/IDE/env rules (`.DS_Store`, `.idea/`, `.vscode/`, `*.swp`, `.env.*`). Preserve every existing line. |
   | `README.md` | **Preserve** existing. Optionally append a SpecCoding section. |
   | `package.json` | **Do NOT modify.** Use global `openspec-cn` install. |
   | `LICENSE` | **Preserve** existing. Do NOT replace with template MIT. |
   | `backend/` `frontend/` `prototype/` | **Do NOT create.** Existing projects already have code directories. |

5. **Adapt `spec/structure.md`**
   Rewrite to reflect the project's actual directory structure. Do NOT copy template's placeholder structure.

6. **Adapt `spec/design.md` tech stack**
   Pre-fill with the existing project's actual stack. Do NOT leave as TODO.

7. **Commit on feature branch**
   ```bash
   parent=$(git rev-parse --abbrev-ref HEAD)
   git checkout -b feature/introduce-speccoding-workflow
   git config branch.feature/introduce-speccoding-workflow.parent "$parent"
   git add -A
   git commit -m "chore: introduce SpecCoding AI collaboration workflow"
   ```

## Verification Checklist

After setup, confirm ALL of the following:

- [ ] `CLAUDE.md` exists at project root
- [ ] `spec/` exists with: `requirements.md`, `design.md`, `tasks.md`, `devlog.md`, `structure.md`
- [ ] `openspec/` exists with: `config.yaml`, `changes/archive/` (empty), `specs/`
- [ ] `.claude/` exists with: `commands/opsx/*.md`, `skills/*-change/SKILL.md`, `skills/*-explore/SKILL.md`, `skills/*-propose/SKILL.md`
- [ ] `openspec-cn --version` returns a version number
- [ ] (Existing project) `.gitignore` was appended, not overwritten
- [ ] (Existing project) No empty `backend/`, `frontend/`, or `prototype/` directories were created
- [ ] (New project) `openspec/changes/archive/` contains NO example changes

## Common Mistakes

| Mistake | Why It's Wrong | Fix |
|---------|---------------|-----|
| Creating `backend/`/`frontend/`/`prototype/` in existing project | Project already has code organization; empty dirs mislead AI into thinking business code is uninitialized | Don't create them. Adapt `structure.md` to actual layout instead. |
| Overwriting `.gitignore` | Loses project-specific ignore rules (build dirs, framework artifacts) | Append only. Never replace. |
| Initializing business code during setup | CI/CD, framework init, lint config belong in specific changes, not workflow setup | Workflow setup = infrastructure only. Business code = `openspec-cn new change`. |
| Forgetting `.claude/` | Without skills/commands, `/opsx:apply` `/opsx:archive` slash commands won't work | Always copy the full `.claude/` tree. |
| Leaving sample change in archive | `example-add-user-auth/` pollutes clean project history | Delete it in new project mode. |

## Red Flags — STOP and Re-evaluate

- About to modify `src/` or business logic → This is workflow setup, not development. Stop.
- About to initialize Express/React/etc. during setup → This is a business change. Use `openspec-cn new change` instead.
- `.gitignore` diff shows deleted lines → Overwrite error. Revert and append only.
- User's project already has `spec/` and `openspec/` → Skill does not apply. Check if setup is already complete.
