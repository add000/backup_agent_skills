# Remotion Studio Production Architecture & Verification Guide — Verification Checklist

- [ ] Executed `node .agents/skills/remotion-studio/scripts/check-env.mjs --json` and inspected the JSON diagnostic summary.
- [ ] Applied all high-priority recommendations from `activeRules` for `remotion-studio`.
- [ ] Re-verified workspace state with `node .agents/skills/remotion-studio/scripts/check-env.mjs --json` (`"status": "ok"`).
