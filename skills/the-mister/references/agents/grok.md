# Grok Build

Use this reference from the Grok Build terminal CLI. The skill maps tiers to different reasoning efforts on one model. These are dispatch defaults based on the [Grok 4.7 model reference](https://docs.grok.com/build/agents-window/models/grok-4-7).

| Tier | Model ID | Effort |
|---|---|---|
| Mister | `grok-4.7` | `xhigh` |
| Hard | `grok-4.7` | `high` |
| Medium | `grok-4.7` | `medium` |
| Easy | `grok-4.7` | `low` |
| Git | `grok-4.7` | `low` |

## Availability and substitutions

Check `grok --version` and the session's model and effort pickers (`/model` and `/effort`). The current CLI also exposes `grok models`. Account plans can fix Grok 4.7 at Medium effort. Record the advertised options and any substitutions under Assumptions. In a Medium-only session, Easy and Git can move up to Medium and Hard is unavailable. Git still uses a separate Git-role order.

Check the model and effort of the **child** before accepting its work as satisfying the requested tier. Subagents can inherit the parent configuration, and some configurations can fall back to a different model. If the effective settings cannot be verified, record the limitation. A retry or a fresh worker on the same settings does not count as a promotion.

## Dispatch

Use a fresh [terminal subagent](https://docs.grok.com/build/features/subagents) when the active dispatch surface can select and confirm both settings. Use `explore` only for tasks that need filesystem reads and search without shell access. Choose a shell-capable worker for literal command execution, verification, and separate Git orders. Supply the canonical role preamble and order from the skill and keep implementation context out of independent inspections.

When native dispatch cannot select the requested effort, use the [generic per-node session workflow](generic.md) if a user or authorized launcher can start independent sessions. For example, with the current [Grok CLI](https://docs.grok.com/build/cli/reference), a launcher can run a Medium order in its authorized directory:

```sh
grok -p --model grok-4.7 --effort medium "$(cat "$order_file")"
```

The example assumes the order includes the canonical preamble. Use the launcher’s existing tool permissions and capture the returned report as described in the generic workflow. Worker role restrictions are instructions unless the runtime enforces them. If neither dispatch option can satisfy the tier or isolation requirements, report the limitation.
