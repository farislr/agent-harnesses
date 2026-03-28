# DEFAULT PROFILE KNOWLEDGE BASE

## OVERVIEW
Profile-scoped instruction/config overlay used when running `ocx opencode -p default`.

## WHERE TO LOOK
| Task | Location | Notes |
|---|---|---|
| Profile-level include/exclude behavior | `ocx.jsonc` | Controls what docs/config are considered in this profile |
| Profile-local instruction tuning | `AGENTS.md` (this file) | Keep local; avoid duplicating root policy |
| Profile OpenCode overrides | `opencode.jsonc` | Optional per-profile runtime overrides |

## CONVENTIONS (LOCAL)
- Keep this file short and profile-specific.
- Reference root `../../AGENTS.md` concepts indirectly by topic; do not copy full sections.
- Use this layer only for defaults that differ from root behavior.

## ANTI-PATTERNS (LOCAL)
- Do not copy full root/plugin guidance into this file.
- Do not store secrets or credentials in profile docs/config.
- Do not relax root safety constraints at profile scope.
