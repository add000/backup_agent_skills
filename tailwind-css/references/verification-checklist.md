# Tailwind Css (shadcn/ui, Tailwind CSS & Design Tokens) — Verification Checklist

- [ ] Executed `node .agents/skills/tailwind-css/scripts/audit-tokens.mjs --json` and inspected the JSON diagnostic summary.
- [ ] Applied all high-priority recommendations from `activeRules` for `tailwind-css`.
- [ ] Re-verified workspace state with `node .agents/skills/tailwind-css/scripts/audit-tokens.mjs --json` (`"status": "ok"`).
