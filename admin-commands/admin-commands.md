# Admin Commands

All admin commands are under `/farmadmin` (alias `/fa`) and require `swagfarming.admin` (default: op).

> Every target `<player>` argument below **must be an online player**: these commands look players up by name via `Bukkit.getPlayer()`, which returns nothing for offline players.

## Command Reference

| Command | Description |
|---------|-------------|
| `/farmadmin reload` | Reloads `config.yml`, `crops.yml`, fertilizers, `achievements.yml`, and refreshes leaderboards. |
| `/farmadmin setlevel <player> <level>` | Sets a player's farming level. Clamped to `1`–`max_level` (default max 100). |
| `/farmadmin addxp <player> <amount>` | Adds raw XP directly to a player, bypassing jobs-mode routing and skill multipliers. |
| `/farmadmin giveseed <player> <crop> [amount]` | Gives the player a real seed item for the given crop ID (default amount 1). |
| `/farmadmin givecrop <player> <crop> [amount] [quality]` | Gives the crop's *first* configured drop item, named with the given quality prefix (default `REGULAR`, amount 1). |
| `/farmadmin clearcrop <world> <x> <y> <z>` | Removes a tracked planted crop at the given coordinates. Does not remove the world block. |
| `/farmadmin cleararea [radius]` | Player-only. Clears all tracked crops (and their blocks) within `radius` blocks of the caster (default 10). |
| `/farmadmin resetplayer <player>` | Overwrites the player's farming data with a fresh, blank profile. |
| `/farmadmin debug` | Toggles `plugin.debug_mode` in `config.yml`. Note: no code currently reads this flag to change logging behavior. |
| `/farmadmin info` | Prints loaded crop count, tracked planted-crop count, sprinkler count, greenhouse count, and minion count. |

## Examples

```
/farmadmin giveseed Steve golden_wheat 5
/farmadmin givecrop Steve golden_wheat 10 GOLD
/farmadmin setlevel Steve 25
/farmadmin addxp Steve 500
/farmadmin cleararea 15
```

## Reload

```
/farmadmin reload
```

Reloads `config.yml`, `crops.yml`, fertilizer definitions, and `achievements.yml`, and refreshes leaderboard caches; no server restart is needed for these. New crops or fertilizers added to their YAML files will be picked up immediately.

## Not Currently Available

The plugin's original planning notes mention an in-game crop creation wizard (`/farmadmin createcrop <id>`) and admin-triggered greenhouse/minion spawning for other players. **Neither exists in the current build.** Crop authoring is config-file-only (edit `crops.yml` and reload); greenhouses and minions can only be built by players themselves through `/farm greenhouse` and `/farm minions`, subject to their own cost and level gates.

## Related Pages

* [Permissions](../permissions/permissions.md)
* [Configuration](../getting-started/configuration.md)
