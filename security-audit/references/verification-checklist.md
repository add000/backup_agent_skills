# OWASP Top 10, SSRF/IDOR & Dependency Security Auditor — Verification Checklist

- [ ] Executed `node .agents/skills/security-audit/scripts/lint-boundaries.mjs --json` and inspected the JSON diagnostic summary.
- [ ] Applied all high-priority recommendations from `activeRules` for `security-audit`.
- [ ] Re-verified workspace state with `node .agents/skills/security-audit/scripts/lint-boundaries.mjs --json` (`"status": "ok"`).
