# Dashnlines for Claude

_Last updated: 2026-12-22 +0300_

## Decide what the user will receive

Keep the extension's Claude Code names, session formats, paths and endpoints. Switching to Codex data is a separate feature. Identify the affected surfaces and combine the relevant checks below. Preserve live sessions and unrelated edits.

| Task | Source and completion evidence |
|---|---|
| Diagnose or change parsing, models, prices, usage, workflow costs or estimates | Read [data contracts](.codex/reference/data-contracts.md) and the actual reader. Before changing a displayed number’s meaning, verify its definition and source in `README.md`. Check both `RATES` and `windowFor` for new models. Keep diagnosis read-only. Distinguish missing data from zero. |
| Change product behavior | Follow [.codex/reference/architecture.md](.codex/reference/architecture.md) for ownership, shared fields, tick costs, theme/CSP and UI checks. Test the affected modules and neighboring behavior. For UI, examine actual interaction, overflow and the specified widths, themes and known-bad controls. |
| Change user-facing docs | Read the [delivery guide](.codex/reference/delivery.md) and [writing-docs](.agents/skills/writing-docs/SKILL.md), then verify the saved listing, changelog, settings and links. |
| Change dependencies, package, install or release | Follow [delivery](.codex/reference/delivery.md). Finished product code requires same-version packaging and installation. Instructions alone need no VSIX or reload. Release or upload requires the named action and the [release skill](.agents/skills/release/SKILL.md). |

## Invariants

- Only `extension.js` may require `vscode`; keep testable logic in the vscode-free
  modules. Shared fields/formatting belong in `segments.js`, tooltip content in
  `status.js`, workflow behavior and money in `workflows.js`.
- Treat Claude sessions/settings as read-only. The existing usage transport may write only its named shared usage cache, stamp/backoff and atomic temporary files; extension index/history stays in `globalStorage`.
  Only `usage.js` may obtain the OAuth token for its usage request, never log/cache
  it. Turning limits off must prevent credential reads too.
- Malformed private formats degrade to a dash/hidden item, never a guessed number.
  Price actual usage records, not context-size snapshots; count a response once
  from its fullest record. User-visible estimates carry a tilde.
- Aggregate-shape or rate/cost changes require `INDEX_VERSION` invalidation.
- Dashboard interpolation goes through `esc()`, under the existing CSP and VS Code
  theme variables. UI changes need rendered interaction/overflow checks; read the
  architecture reference for required widths, themes and known-bad probe checks.
- Plain CommonJS; no build/lint/npm-script layer. Run affected `node --test` checks
  and `node --test test/*.test.js` when appropriate. Keep reason-explaining comments.

When testing usage recovery, distinguish temporary transport failure from denied access. Use synthetic responses to check both. Preserve the existing backoff for transient failures. On denial, report the unavailable metric and never switch accounts or read alternate credentials to obtain it. Keep unrelated local indicators working.

## Delivery

Diagnose any failed check, correct the changed source and repeat the relevant test. Verify the actual files or requested store version. Preserve the version outside an authorized release. Never reload an editor window yourself. Explain a needed reload to the user. Publication and Git operations require applicable explicit authorization.

The repository skills can appear as `dashnlines:writing-docs` and `dashnlines:release`. If unavailable, read the linked sources. `skills/dashboard` is a shipped Claude plugin feature with its own session and local-output contract. Keep it separate from repository instructions. Historical notes grant no permissions.

<!-- shared-instruction-standard:start -->
## Shared agent instructions

`AGENTS.md` and its nested guides own project rules. `CLAUDE.md` only imports `@AGENTS.md`. Keep project skills in `.agents/skills/`. Client folders may contain only operational adapters, with no duplicate rules or skills. Read the relevant shared references, including those under `.codex/`. Use actual client capabilities. A guide grants no additional authority.
<!-- shared-instruction-standard:end -->
