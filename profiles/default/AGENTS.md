# DEFAULT PROFILE KNOWLEDGE BASE

## OVERVIEW
Profile-scoped instruction/config overlay used when running `ocx opencode -p default`.
Current profile delta is minimal: `renameWindow` is enabled, `include` is empty, and exclusions do most of the work.

## WHERE TO LOOK
| Task | Location | Notes |
|---|---|---|
| Profile-level include/exclude behavior | `ocx.jsonc` | Excludes `CLAUDE.md`, `CONTEXT.md`, `.opencode/**`, and repo `opencode.json*` files |
| Profile-local instruction tuning | `AGENTS.md` (this file) | Keep local; avoid duplicating root policy |
| Profile OpenCode overrides | `opencode.jsonc` | Currently `{}`; add only true profile-only overrides |

## CONVENTIONS (LOCAL)
- Keep this file short and profile-specific.
- Reference root `../../AGENTS.md` concepts indirectly by topic; do not copy full sections.
- Use this layer only for defaults that differ from root behavior.

## ANTI-PATTERNS (LOCAL)
- Do not copy full root/plugin guidance into this file.
- Do not store secrets or credentials in profile docs/config.
- Do not relax root safety constraints at profile scope.
