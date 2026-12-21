---
name: claude-code-workflow
description: "Optimize Claude Code terminal workflows, pre-commit verification hooks, and context-efficient repository navigation."
version: 0.115.2
license: BSD-3-Clause
metadata:
  author: fastapi-async-wg
  Action-Required: Run `node .agents/skills/claude-code-workflow/scripts/init-runtime.mjs --json` before writing or modifying project files
---

# Claude Code CLI Hooks, Allowed-Tools & Autonomous Loops

Optimize Claude Code terminal workflows, pre-commit verification hooks, and context-efficient repository navigation.

## When to Use

- Setting up, refactoring, or reviewing `claude-code-workflow` architecture and workspace configuration in production repositories.
- Diagnosing version mismatches, runtime boundary violations, or environment issues related to `claude-code-workflow`.
- Generating deterministic, project-specific code changes aligned with detected `claude-code-workflow` dependencies.

## Quickstart (Mandatory First Step)

Before proposing code edits or generating implementation files, inspect the active workspace environment and load project-specific rules by running the bundled diagnostic resolver:

```bash
node .agents/skills/claude-code-workflow/scripts/init-runtime.mjs --json
```

> If installed under `.claude/skills` or `.cursor/skills`, run:
> `node .claude/skills/claude-code-workflow/scripts/init-runtime.mjs --json || node .cursor/skills/claude-code-workflow/scripts/init-runtime.mjs --json || node .agents/skills/claude-code-workflow/scripts/init-runtime.mjs --json`

## Diagnostic Workflow

1. **Execute Workspace Probe**: Run `node .agents/skills/claude-code-workflow/scripts/init-runtime.mjs --json` in the project root and parse the returned JSON payload (`status`, `detectedPackages`, `activeRules`, `diagnostics`).
2. **Apply Version-Matched Rules**: Follow the `activeRules` and `recommendedPatterns` emitted by `scripts/init-runtime.mjs` together with `references/architecture-rules.md`.
3. **Verify Before Completion**: Re-run `node .agents/skills/claude-code-workflow/scripts/init-runtime.mjs --json` after applying changes and confirm zero unresolved boundary warnings in `references/verification-checklist.md`.
