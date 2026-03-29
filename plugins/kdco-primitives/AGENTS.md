# KDCO PRIMITIVES KNOWLEDGE BASE

## OVERVIEW
Shared low-level utilities consumed by multiple plugins. Keep this subtree stable and narrowly scoped to reusable primitives.

## WHERE TO LOOK
| Task | Location | Notes |
|---|---|---|
| Shell escaping/safety | `shell.ts` | `assertShellSafe`, `escapeBash`, `escapeAppleScript`, `escapeBatch` |
| Concurrency for serialized operations | `mutex.ts` | Used for tmux/socket race prevention |
| Temp file/dir handling | `temp.ts` | Shared temp path policy |
| Terminal environment detection | `terminal-detect.ts` | `isInsideTmux` utility |
| Project identity | `get-project-id.ts` | Project ID derivation used by state/worktree paths |
| Warning logging helper | `log-warn.ts` | Shared non-fatal operational logging |
| Timeout wrapper | `with-timeout.ts` | Bounded async operations + `TimeoutError` |
| Shared SDK types | `types.ts` | Canonical `OpencodeClient` type |
| Shared export surface | `index.ts` | Canonical re-export barrel |

## CONVENTIONS (LOCAL)
- Add new utilities here only if reused across plugins.
- Keep APIs minimal and composable; prefer pure helpers over side-effect-heavy wrappers.
- Export from `index.ts` to keep imports consistent in callers.
- Prefer imports from `index.ts`; direct file imports are fine for type-only or cycle-avoidance cases.

## ANTI-PATTERNS (LOCAL)
- Do not bypass escaping helpers in callers when shelling out.
- Do not duplicate similar helpers in `worktree.ts` or `notify.ts`.
- Do not make primitive modules depend on plugin entry modules.

## COMMANDS
```bash
# Show primitive exports and usage in plugin entries
rg -n "export (function|class|const)|export \{" plugins/kdco-primitives/*.ts
rg -n "kdco-primitives" plugins/*.ts plugins/worktree/*.ts
```
