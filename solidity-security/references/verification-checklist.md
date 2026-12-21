# Solidity Foundry Smart Contracts, Reentrancy & Gas Audit — Verification Checklist

- [ ] Executed `node .agents/skills/solidity-security/scripts/audit-tokens.mjs --json` and inspected the JSON diagnostic summary.
- [ ] Applied all high-priority recommendations from `activeRules` for `solidity-security`.
- [ ] Re-verified workspace state with `node .agents/skills/solidity-security/scripts/audit-tokens.mjs --json` (`"status": "ok"`).
