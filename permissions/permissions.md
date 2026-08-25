# Permissions

All SwagFarming permission nodes, verbatim from `plugin.yml`.

## Permission Reference

| Permission | Default | Description |
|-----------|---------|-------------|
| `swagfarming.use` | `true` | Access basic farming commands (`/farm`) |
| `swagfarming.admin` | `op` | Access admin farming commands (`/farmadmin`) |
| `swagfarming.shop` | `true` | Access the farming shop (`/farm shop`) |
| `swagfarming.codex` | `true` | Access the crop codex (`/farm codex`) |
| `swagfarming.skills` | `true` | Access the skills menu (`/farm skills`) |
| `swagfarming.greenhouse` | `true` | Use greenhouses (`/farm greenhouse`) |
| `swagfarming.minion` | `true` | Use farming minions (`/farm minions`) |
| `swagfarming.sprinkler` | `true` | Place sprinklers |
| `swagfarming.bypass.restrictions` | `op` | Bypass crop planting restrictions (level gates, farmland requirements) |

## Default Values

* `true` — every player has this by default; revoke it from groups that shouldn't have access.
* `op` — only server operators have this by default.

## Notes

* There is no dedicated permission node for `/farm leaderboard`, `/farm achievements`, or `/farm prestige` — all three are gated only by the base `swagfarming.use` permission, plus their own feature-enabled config flag (`leaderboards.enabled` / `achievements.enabled` / `prestige.enabled`).
* `/farm stats` requires no permission beyond `swagfarming.use`.
* `swagfarming.bypass.restrictions` only bypasses the *level gate* and *farmland-type* check on planting — it doesn't bypass WorldGuard region protection.

## Configuring via a Permission Plugin

```
# Give a staff group access to bypass planting restrictions
/lp group staff permission set swagfarming.bypass.restrictions true

# Revoke shop access from a restricted group
/lp group muted permission set swagfarming.shop false
```

## Related Pages

* [Admin Commands](../admin-commands/admin-commands.md)
