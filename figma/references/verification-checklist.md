# Figma Production Architecture & Verification Guide — Verification Checklist

- [ ] Executed `node .agents/skills/figma/scripts/check-env.mjs --json` and inspected the JSON diagnostic summary.
- [ ] Applied all high-priority recommendations from `activeRules` for `figma`.
- [ ] Re-verified workspace state with `node .agents/skills/figma/scripts/check-env.mjs --json` (`"status": "ok"`).
