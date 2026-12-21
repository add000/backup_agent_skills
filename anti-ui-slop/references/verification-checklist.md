# Eliminate Generic AI UI Slop & Boilerplate Gradients — Verification Checklist

- [ ] Executed `node .agents/skills/anti-ui-slop/scripts/preflight.mjs --json` and inspected the JSON diagnostic summary.
- [ ] Applied all high-priority recommendations from `activeRules` for `anti-ui-slop`.
- [ ] Re-verified workspace state with `node .agents/skills/anti-ui-slop/scripts/preflight.mjs --json` (`"status": "ok"`).
