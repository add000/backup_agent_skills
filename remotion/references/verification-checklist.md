# Remotion (Remotion & Programmatic Motion Graphics) — Verification Checklist

- [ ] Executed `node .agents/skills/remotion/scripts/audit-tokens.mjs --json` and inspected the JSON diagnostic summary.
- [ ] Applied all high-priority recommendations from `activeRules` for `remotion`.
- [ ] Re-verified workspace state with `node .agents/skills/remotion/scripts/audit-tokens.mjs --json` (`"status": "ok"`).
