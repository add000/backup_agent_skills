---
name: radix-ui-primitives
description: "Production engineering guide, patterns, and best practices for radix ui primitives in shadcn/ui, Tailwind CSS & Design Tokens."
version: 1.5.0
license: MIT
metadata:
  author: anthropic-agent-kit
  Action-Required: Run `node .agents/skills/radix-ui-primitives/scripts/audit-tokens.mjs --json` before writing or modifying project files
---

# Radix Ui Primitives (shadcn/ui, Tailwind CSS & Design Tokens)

Production engineering guide, patterns, and best practices for radix ui primitives in shadcn/ui, Tailwind CSS & Design Tokens.

## When to Use

- Setting up, refactoring, or reviewing `radix-ui-primitives` architecture and workspace configuration in production repositories.
- Diagnosing version mismatches, runtime boundary violations, or environment issues related to `radix-ui-primitives`.
- Generating deterministic, project-specific code changes aligned with detected `radix-ui-primitives` dependencies.

## Quickstart (Mandatory First Step)

Before proposing code edits or generating implementation files, inspect the active workspace environment and load project-specific rules by running the bundled diagnostic resolver:

```bash
node .agents/skills/radix-ui-primitives/scripts/audit-tokens.mjs --json
```

> If installed under `.claude/skills` or `.cursor/skills`, run:
> `node .claude/skills/radix-ui-primitives/scripts/audit-tokens.mjs --json || node .cursor/skills/radix-ui-primitives/scripts/audit-tokens.mjs --json || node .agents/skills/radix-ui-primitives/scripts/audit-tokens.mjs --json`

## Diagnostic Workflow

1. **Execute Workspace Probe**: Run `node .agents/skills/radix-ui-primitives/scripts/audit-tokens.mjs --json` in the project root and parse the returned JSON payload (`status`, `detectedPackages`, `activeRules`, `diagnostics`).
2. **Apply Version-Matched Rules**: Follow the `activeRules` and `recommendedPatterns` emitted by `scripts/audit-tokens.mjs` together with `references/architecture-rules.md`.
3. **Verify Before Completion**: Re-run `node .agents/skills/radix-ui-primitives/scripts/audit-tokens.mjs --json` after applying changes and confirm zero unresolved boundary warnings in `references/verification-checklist.md`.
