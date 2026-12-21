# Css Production Architecture & Verification Guide — Verification Checklist

- [ ] Executed `node .agents/skills/css/scripts/doctor.mjs --json` and inspected the JSON diagnostic summary.
- [ ] Applied all high-priority recommendations from `activeRules` for `css`.
- [ ] Re-verified workspace state with `node .agents/skills/css/scripts/doctor.mjs --json` (`"status": "ok"`).
