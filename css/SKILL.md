---
name: css
description: "Production engineering guide, configuration verification rules, and strict runtime patterns for css."
version: 1.9.4
license: MIT
metadata:
  author: uizze-design-system
  Action-Required: Run `node .agents/skills/css/scripts/doctor.mjs --json` before writing or modifying project files
---

# Css Production Architecture & Verification Guide

Production engineering guide, configuration verification rules, and strict runtime patterns for css.

## When to Use

- Setting up, refactoring, or reviewing `css` architecture and workspace configuration in production repositories.
- Diagnosing version mismatches, runtime boundary violations, or environment issues related to `css`.
- Generating deterministic, project-specific code changes aligned with detected `css` dependencies.

## Quickstart (Mandatory First Step)

Before proposing code edits or generating implementation files, inspect the active workspace environment and load project-specific rules by running the bundled diagnostic resolver:

```bash
node .agents/skills/css/scripts/doctor.mjs --json
```

> If installed under `.claude/skills` or `.cursor/skills`, run:
> `node .claude/skills/css/scripts/doctor.mjs --json || node .cursor/skills/css/scripts/doctor.mjs --json || node .agents/skills/css/scripts/doctor.mjs --json`

## Diagnostic Workflow

1. **Execute Workspace Probe**: Run `node .agents/skills/css/scripts/doctor.mjs --json` in the project root and parse the returned JSON payload (`status`, `detectedPackages`, `activeRules`, `diagnostics`).
2. **Apply Version-Matched Rules**: Follow the `activeRules` and `recommendedPatterns` emitted by `scripts/doctor.mjs` together with `references/architecture-rules.md`.
3. **Verify Before Completion**: Re-run `node .agents/skills/css/scripts/doctor.mjs --json` after applying changes and confirm zero unresolved boundary warnings in `references/verification-checklist.md`.
