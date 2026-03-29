# PROJECT KNOWLEDGE BASE

**Generated:** 2026-03-29 06:35:00 WIB  
**Commit:** fa2e24b  
**Branch:** main

## OVERVIEW
User-level OpenCode configuration + local plugin source tree. This repo is config-driven (no app runtime entry binary here); behavior is controlled by `opencode.json`, `oh-my-opencode.json`, and plugins under `plugins/`.

- Use child AGENTS files for subtree-specific rules; this file stays repo-wide only.

## STRUCTURE
```text
./
├── opencode.json              # Primary OpenCode config (providers, MCP servers, enabled plugins)
├── oh-my-opencode.json        # Agent model/category routing for oh-my-opencode
├── ocx.jsonc                  # OCX registry/config root
├── plugins/                   # Local TypeScript plugins loaded by OpenCode
│   ├── worktree.ts            # Worktree plugin entry tool
│   ├── notify.ts              # Notification plugin entry tool
│   ├── worktree/              # Worktree internals (terminal/state modules)
│   └── kdco-primitives/       # Shared utility layer reused by plugins
├── profiles/default/          # Profile-scoped overrides and instructions
├── .ocx/                      # OCX install receipt/state (tool-managed)
└── .serena/                   # Serena project metadata/memories
```

## WHERE TO LOOK
| Task | Location | Notes |
|---|---|---|
| Change AI providers / MCP setup | `opencode.json` | Source of truth for provider + MCP wiring |
| Change agent model/category routing | `oh-my-opencode.json` | Maps agents/categories to models/variants |
| Worktree behavior/tooling | `plugins/worktree.ts` + `plugins/worktree/*` | Entry in `worktree.ts`, platform logic in `worktree/terminal.ts` |
| Notification behavior | `plugins/notify.ts` | Terminal detection, quiet hours, parent-session filtering |
| Shared escaping/mutex/helpers | `plugins/kdco-primitives/*` | Cross-plugin primitives; avoid re-implementing |
| Tool-managed metadata | `.ocx/`, `.serena/` | Internal state/memory artifacts; treat as operational metadata |
| Profile-local instructions | `profiles/default/AGENTS.md` | Narrow, profile-specific rules only |

## CODE MAP
| Symbol | Type | Location | Role |
|---|---|---|---|
| `WorktreePlugin` | plugin export | `plugins/worktree.ts` | Main worktree integration (tools + lifecycle hooks) |
| `NotifyPlugin` | plugin export | `plugins/notify.ts` | Native notification integration |
| `detectTerminalType` | function | `plugins/worktree/terminal.ts` | Platform terminal strategy selection |

## CONVENTIONS
- Config-first architecture: top-level JSON/JSONC drives plugin and agent behavior.
- No project-level lint/test/build scripts detected in `package.json`.
- TypeScript plugin code is colocated under `plugins/` with utility extraction in `plugins/kdco-primitives/`.

## ANTI-PATTERNS (THIS PROJECT)
- Do not treat this repo as a standalone app package; runtime is hosted by OpenCode.
- Do not assume CI/test automation exists here; validate with targeted checks.

## UNIQUE STYLES
- Security-aware branch/path handling in worktree code (explicit validation + guard clauses).
- Terminal spawning logic is platform-specific and intentionally explicit (macOS/Windows/Linux/tmux paths).

## COMMANDS
```bash
# Inspect config/plugin references
rg -n "plugin|mcp|provider|agent|category" opencode.json oh-my-opencode.json

# Find exported plugin APIs
grep -R "export" plugins/*.ts plugins/*/*.ts

# Type-check plugins (if ts toolchain is available in environment)
npx tsc --noEmit
```

## NOTES
- No repo-level lint/test/build scripts are defined in `package.json`.
- No `.github` workflows or test/spec files were found in this snapshot.
- Existing profile AGENTS file remains intentionally short and profile-local.
