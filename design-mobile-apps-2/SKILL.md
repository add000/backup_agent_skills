---
name: design-mobile-apps
description: "Production engineering guide, configuration verification rules, and strict runtime patterns for design-mobile-apps."
version: 1.5.0
license: MIT
metadata:
  author: anthropic-agent-kit
  Action-Required: Run `node .agents/skills/design-mobile-apps/scripts/sync-rules.mjs --json` before writing or modifying project files
---

# Design Mobile Apps Production Architecture & Verification Guide

Production engineering guide, configuration verification rules, and strict runtime patterns for design-mobile-apps.

## When to Use

- Setting up, refactoring, or reviewing `design-mobile-apps` architecture and workspace configuration in production repositories.
- Diagnosing version mismatches, runtime boundary violations, or environment issues related to `design-mobile-apps`.
- Generating deterministic, project-specific code changes aligned with detected `design-mobile-apps` dependencies.

## Quickstart (Mandatory First Step)

Before proposing code edits or generating implementation files, inspect the active workspace environment and load project-specific rules by running the bundled diagnostic resolver:

```bash
node .agents/skills/design-mobile-apps/scripts/sync-rules.mjs --json
```

> If installed under `.claude/skills` or `.cursor/skills`, run:
> `node .claude/skills/design-mobile-apps/scripts/sync-rules.mjs --json || node .cursor/skills/design-mobile-apps/scripts/sync-rules.mjs --json || node .agents/skills/design-mobile-apps/scripts/sync-rules.mjs --json`

## Diagnostic Workflow

1. **Execute Workspace Probe**: Run `node .agents/skills/design-mobile-apps/scripts/sync-rules.mjs --json` in the project root and parse the returned JSON payload (`status`, `detectedPackages`, `activeRules`, `diagnostics`).
2. **Apply Version-Matched Rules**: Follow the `activeRules` and `recommendedPatterns` emitted by `scripts/sync-rules.mjs` together with `references/architecture-rules.md`.
3. **Verify Before Completion**: Re-run `node .agents/skills/design-mobile-apps/scripts/sync-rules.mjs --json` after applying changes and confirm zero unresolved boundary warnings in `references/verification-checklist.md`.
