# Radix Ui Primitives (shadcn/ui, Tailwind CSS & Design Tokens) — Verification Checklist

- [ ] Executed `node .agents/skills/radix-ui-primitives/scripts/audit-tokens.mjs --json` and inspected the JSON diagnostic summary.
- [ ] Applied all high-priority recommendations from `activeRules` for `radix-ui-primitives`.
- [ ] Re-verified workspace state with `node .agents/skills/radix-ui-primitives/scripts/audit-tokens.mjs --json` (`"status": "ok"`).
