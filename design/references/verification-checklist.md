# Design Production Architecture & Verification Guide — Verification Checklist

- [ ] Executed `node .agents/skills/design/scripts/init-runtime.mjs --json` and inspected the JSON diagnostic summary.
- [ ] Applied all high-priority recommendations from `activeRules` for `design`.
- [ ] Re-verified workspace state with `node .agents/skills/design/scripts/init-runtime.mjs --json` (`"status": "ok"`).
