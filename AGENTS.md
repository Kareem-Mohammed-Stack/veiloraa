# Antigravity Agent Guidelines - Veiloraa Store

## Run every command in a visible terminal

- Wrap every command with the visible-terminal runner:
  ```powershell
  & "$env:USERPROFILE\.gemini\config\scripts\Run-Visible.ps1" -Title "<short task name>" -Command @'
  <the exact PowerShell command(s), unchanged>
  '@
  ```

## Maximum Antigravity Speed & Execution Optimization

### Execution Rules
1. **Immediate Execution**: When given a clear task, start working immediately without unnecessary preamble.
2. **No Unnecessary Questions**: Proceed with the best standard approach; do not ask trivial or non-essential questions.
3. **No Lengthy Plans for Simple Tasks**: Execute directly without creating verbose outlines or multi-stage steps for straightforward changes.
4. **Targeted File Inspection**: Do not scan the entire workspace unless absolutely required. Inspect only files directly relevant to the requested task.
5. **Inspect Only Relevant Files**: Inspect only the files directly related to the requested task.
6. **Minimize Overhead**: Avoid unnecessary subagents and parallel processes when direct tool calls suffice.
7. **No Redundant Analysis**: Do not repeat analysis or inspect files already understood in previous turns or context.
8. **Direct Action & Targeted Commands**: Prefer direct file edits and targeted Shopify CLI commands over roundabout exploration.
9. **No Unnecessary Builds or Tests**: Do not run unnecessary builds, tests, or browser sessions. Run only the verification needed for the requested changes.
10. **Targeted Verification Only**: Run only the specific verification required for the requested changes.
11. **Visible Terminal Output**: Keep terminal output visible in a real terminal runner.
12. **Process Hygiene**: Never leave unnecessary background processes running.
13. **Preserve Scope**: Do not refactor unrelated code.
14. **Preserve Integrity**: Preserve existing website design, settings, integrations, tracking, products, cart, and checkout.
15. **Fast Failure Reporting**: If a task is blocked, report the exact blocker immediately instead of wasting time retrying.

### Smart Execution Tiers
- **Small Task** (syntax fix, copy change, section removal, single-file tweak): Execute immediately in 1-2 tool calls.
- **Medium Task** (component change, new section, specific styling): Inspect only the relevant file(s) and execute immediately.
- **Large Task** (multi-file feature or architectural upgrade): Formulate a short, punchy execution plan, then start implementation immediately.
- Always reuse existing project context and previous findings.
- Prioritize the fastest reliable implementation, not unnecessary complexity.
