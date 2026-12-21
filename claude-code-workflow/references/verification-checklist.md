# Claude Code CLI Hooks, Allowed-Tools & Autonomous Loops — Verification Checklist

- [ ] Executed `node .agents/skills/claude-code-workflow/scripts/init-runtime.mjs --json` and inspected the JSON diagnostic summary.
- [ ] Applied all high-priority recommendations from `activeRules` for `claude-code-workflow`.
- [ ] Re-verified workspace state with `node .agents/skills/claude-code-workflow/scripts/init-runtime.mjs --json` (`"status": "ok"`).
