---
name: security-audit
description: "Audit web applications and APIs for broken access control, injection vectors, secret leaks, and supply-chain risks."
version: 1.5.0
license: MIT
metadata:
  author: anthropic-agent-kit
  Action-Required: Run `node .agents/skills/security-audit/scripts/lint-boundaries.mjs --json` before writing or modifying project files
---

# OWASP Top 10, SSRF/IDOR & Dependency Security Auditor

Audit web applications and APIs for broken access control, injection vectors, secret leaks, and supply-chain risks.

## When to Use

- Setting up, refactoring, or reviewing `security-audit` architecture and workspace configuration in production repositories.
- Diagnosing version mismatches, runtime boundary violations, or environment issues related to `security-audit`.
- Generating deterministic, project-specific code changes aligned with detected `security-audit` dependencies.

## Quickstart (Mandatory First Step)

Before proposing code edits or generating implementation files, inspect the active workspace environment and load project-specific rules by running the bundled diagnostic resolver:

```bash
node .agents/skills/security-audit/scripts/lint-boundaries.mjs --json
```

> If installed under `.claude/skills` or `.cursor/skills`, run:
> `node .claude/skills/security-audit/scripts/lint-boundaries.mjs --json || node .cursor/skills/security-audit/scripts/lint-boundaries.mjs --json || node .agents/skills/security-audit/scripts/lint-boundaries.mjs --json`

## Diagnostic Workflow

1. **Execute Workspace Probe**: Run `node .agents/skills/security-audit/scripts/lint-boundaries.mjs --json` in the project root and parse the returned JSON payload (`status`, `detectedPackages`, `activeRules`, `diagnostics`).
2. **Apply Version-Matched Rules**: Follow the `activeRules` and `recommendedPatterns` emitted by `scripts/lint-boundaries.mjs` together with `references/architecture-rules.md`.
3. **Verify Before Completion**: Re-run `node .agents/skills/security-audit/scripts/lint-boundaries.mjs --json` after applying changes and confirm zero unresolved boundary warnings in `references/verification-checklist.md`.
