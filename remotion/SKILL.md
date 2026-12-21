---
name: remotion
description: "Production engineering guide, patterns, and best practices for remotion in Remotion & Programmatic Motion Graphics."
version: 1.8.2
license: MIT
metadata:
  author: shadcn-craft
  Action-Required: Run `node .agents/skills/remotion/scripts/audit-tokens.mjs --json` before writing or modifying project files
---

# Remotion (Remotion & Programmatic Motion Graphics)

Production engineering guide, patterns, and best practices for remotion in Remotion & Programmatic Motion Graphics.

## When to Use

- Setting up, refactoring, or reviewing `remotion` architecture and workspace configuration in production repositories.
- Diagnosing version mismatches, runtime boundary violations, or environment issues related to `remotion`.
- Generating deterministic, project-specific code changes aligned with detected `remotion` dependencies.

## Quickstart (Mandatory First Step)

Before proposing code edits or generating implementation files, inspect the active workspace environment and load project-specific rules by running the bundled diagnostic resolver:

```bash
node .agents/skills/remotion/scripts/audit-tokens.mjs --json
```

> If installed under `.claude/skills` or `.cursor/skills`, run:
> `node .claude/skills/remotion/scripts/audit-tokens.mjs --json || node .cursor/skills/remotion/scripts/audit-tokens.mjs --json || node .agents/skills/remotion/scripts/audit-tokens.mjs --json`

## Diagnostic Workflow

1. **Execute Workspace Probe**: Run `node .agents/skills/remotion/scripts/audit-tokens.mjs --json` in the project root and parse the returned JSON payload (`status`, `detectedPackages`, `activeRules`, `diagnostics`).
2. **Apply Version-Matched Rules**: Follow the `activeRules` and `recommendedPatterns` emitted by `scripts/audit-tokens.mjs` together with `references/architecture-rules.md`.
3. **Verify Before Completion**: Re-run `node .agents/skills/remotion/scripts/audit-tokens.mjs --json` after applying changes and confirm zero unresolved boundary warnings in `references/verification-checklist.md`.
