# PLUGINS KNOWLEDGE BASE

## OVERVIEW
Plugin implementation zone for OpenCode runtime extensions. Keep this file focused on plugin runtime behavior only; global config guidance lives in `../AGENTS.md`.

## STRUCTURE
```text
plugins/
├── worktree.ts            # Worktree tool registration + orchestration
├── notify.ts              # Notification plugin entry
├── worktree/
│   ├── terminal.ts        # Cross-platform terminal spawn and tmux flows
│   └── state.ts           # SQLite-backed worktree session state
└── kdco-primitives/
    ├── shell.ts           # Escaping and shell safety guards
    ├── mutex.ts           # Concurrency primitive
    └── *.ts               # Shared utility modules
```

## WHERE TO LOOK
| Task | Location | Notes |
|---|---|---|
| Add worktree-related tool behavior | `worktree.ts` | Entry plugin export + workflow orchestration |
| Worktree input validation + tool orchestration | `worktree.ts` | Branch validation, config loading, plugin entry wiring |
| Fix terminal open/spawn behavior | `worktree/terminal.ts` | Platform probes + detached process semantics |
| Fix persistence/session bugs | `worktree/state.ts` | SQLite schema and CRUD for session/pending ops |
| Worktree runtime state paths | `worktree/state.ts` | SQLite in `~/.local/share/opencode/plugins/worktree/`; worktrees in `~/.local/share/opencode/worktree/` |
| Add shared helpers | `kdco-primitives/*` | Reuse-first area for shell/temp/mutex/project-id utilities |
| Notification event behavior | `notify.ts` | Focus detection + quiet hours + session filtering |
| Notify user config path | `notify.ts` | Reads `~/.config/opencode/kdco-notify.json` |

## CONVENTIONS (LOCAL)
- Keep plugin entries (`worktree.ts`, `notify.ts`) thin when possible; move reusable logic into submodules.
- Keep responsibility split explicit: `worktree.ts` orchestrates, `worktree/terminal.ts` spawns, `worktree/state.ts` persists.
- Use `zod` at boundaries for validation.
- Prefer guard clauses and explicit error types for operational workflows.

## ANTI-PATTERNS (LOCAL)
- Do not re-implement primitive helpers in plugin entries when equivalents exist in `kdco-primitives/`.
- Do not add unescaped shell interpolation for branch/path/command values.
- Do not introduce platform behavior indirectly; keep OS-specific branches explicit.
- Do not use `withTempScript` for detached terminal spawns (the script may be cleaned before child process reads it).

## COMMANDS
```bash
# List plugin exports
rg -n "export (const|function|default)" plugins/**/*.ts

# Trace worktree + primitives dependency edges
rg -n "from \"\./(worktree|kdco-primitives)" plugins/*.ts plugins/**/*.ts
```
