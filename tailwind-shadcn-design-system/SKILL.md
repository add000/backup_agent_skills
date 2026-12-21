---
name: tailwind-shadcn-design-system
description: "Production engineering guide, patterns, and best practices for tailwind shadcn design system in shadcn/ui, Tailwind CSS & Design Tokens."
version: 2.2.1
license: Apache-2.0
metadata:
  author: clerk-patterns-wg
  Action-Required: Run `node .agents/skills/tailwind-shadcn-design-system/scripts/audit-tokens.mjs --json` before writing or modifying project files
---

# Tailwind Shadcn Design System (shadcn/ui, Tailwind CSS & Design Tokens)

Production engineering guide, patterns, and best practices for tailwind shadcn design system in shadcn/ui, Tailwind CSS & Design Tokens.

## When to Use

- Setting up, refactoring, or reviewing `tailwind-shadcn-design-system` architecture and workspace configuration in production repositories.
- Diagnosing version mismatches, runtime boundary violations, or environment issues related to `tailwind-shadcn-design-system`.
- Generating deterministic, project-specific code changes aligned with detected `tailwind-shadcn-design-system` dependencies.

## Quickstart (Mandatory First Step)

Before proposing code edits or generating implementation files, inspect the active workspace environment and load project-specific rules by running the bundled diagnostic resolver:

```bash
node .agents/skills/tailwind-shadcn-design-system/scripts/audit-tokens.mjs --json
```

> If installed under `.claude/skills` or `.cursor/skills`, run:
> `node .claude/skills/tailwind-shadcn-design-system/scripts/audit-tokens.mjs --json || node .cursor/skills/tailwind-shadcn-design-system/scripts/audit-tokens.mjs --json || node .agents/skills/tailwind-shadcn-design-system/scripts/audit-tokens.mjs --json`

## Diagnostic Workflow

1. **Execute Workspace Probe**: Run `node .agents/skills/tailwind-shadcn-design-system/scripts/audit-tokens.mjs --json` in the project root and parse the returned JSON payload (`status`, `detectedPackages`, `activeRules`, `diagnostics`).
2. **Apply Version-Matched Rules**: Follow the `activeRules` and `recommendedPatterns` emitted by `scripts/audit-tokens.mjs` together with `references/architecture-rules.md`.
3. **Verify Before Completion**: Re-run `node .agents/skills/tailwind-shadcn-design-system/scripts/audit-tokens.mjs --json` after applying changes and confirm zero unresolved boundary warnings in `references/verification-checklist.md`.
