# 📦 Installation

## Requirements

* **Minecraft:** 1.21+ (Paper recommended; built against `api-version: "1.21"`)
* **Java:** 21+ (matches Paper 1.21's own minimum; the plugin is compiled for Java 21)
* **Storage:** SQLite — created automatically, no database server required. There is currently no MySQL/remote-database option.
* **SwagAPI:** Required (`depend: [SwagAPI]`) — SwagFarming will not enable without it. It's the shared cross-plugin event bus that powers [Weather & Seasons](../core-features/weather-and-seasons.md) and the optional Discord prestige announcement.

### Soft Dependencies (all optional)

SwagFarming declares these as `softdepend` in `plugin.yml`. None are required to run the plugin, but each unlocks specific behavior when present:

| Plugin | What it enables |
|--------|------------------|
| **Vault** | Economy — buying seeds, selling crops, greenhouse/minion purchase costs, skill costs. Without it, purchases are effectively free and selling is disabled. |
| **PlaceholderAPI** | `%swagfarming_*%` placeholders for level, XP, stats, and leaderboard positions. |
| **WorldGuard** | Blocks planting/harvesting in regions where the player can't build. |
| **MythicMobs** | Lets crop seeds and drops be MythicCrucible items instead of vanilla materials. |
| **ItemsAdder** | Used by `FertilizerManager` to identify fertilizer items by namespaced ID when configured — see [Configuration](configuration.md#itemsadder--oraxen). Not used for seeds, watering cans, or sprinklers. |
| **Oraxen** | Declared as a soft dependency, but not currently used at runtime anywhere in the plugin. |
| **ExecutableItems** | Lets a custom EI-built tool (e.g. a hoe) auto-sell its harvests when its EI item ID is listed in `shop.autosell.executableitems_ids` — see [Shop](../core-features/shop.md#auto-sell). |
| **SwagJobs** | Alternate leveling mode — routes farming XP into SwagJobs' FARMER job instead of SwagFarming's internal leveling. |
| **FleaJobs** | Same idea as SwagJobs, for servers running FleaJobs instead. Not documented in the shipped `config.yml` comments — internal/unlisted option. |

> `SwagAPI` is also required (`depend: [SwagAPI]` in `plugin.yml`) — not optional. SwagFarming won't start without it. SwagAPI is what carries the cross-plugin event bus that [Weather & Seasons](../core-features/weather-and-seasons.md) (via the separate, optional SwagWeather plugin) and the Discord prestige announcement (via the separate, optional DiscordUtils plugin) both ride on.

## Installing

1. **Stop your server.**
2. Place `SwagFarming.jar` in your `plugins/` folder.
3. **Start your server.** On first boot the plugin generates its config files and SQLite database.

## Verify Installation

Run in-game or from console:

```
/farm help
```

You should see the command list printed. If nothing happens, check your console log for a stack trace on startup — SwagFarming has no hard dependencies, so a failure to load almost always means a Java/API version mismatch.

## File Structure

After first launch:

```
plugins/SwagFarming/
├── config.yml           # Main configuration
├── crops.yml            # Custom crop definitions
├── achievements.yml     # Achievement definitions
└── swagfarming.db       # SQLite database
```

> **Note:** There is no `messages.yml`. Every player-facing message is hardcoded in the plugin's Java source and isn't currently editable via config — this is intentional, not a missing file. See [Roadmap & Known Limitations](../troubleshooting/roadmap.md).

## First-Time Setup

### 1. Set Up Economy (Optional but Recommended)

Most of SwagFarming's economy — seed purchases, crop sales, greenhouse and minion costs, skill upgrades — runs through Vault:

1. Install Vault.
2. Install an economy plugin (EssentialsX, CMI, etc.).
3. Restart the server.

If Vault/an economy plugin is not installed, `economy.use_vault: true` in `config.yml` has nothing to hook into: purchases will be treated as free (no money check happens) and crop sales will silently fail to pay out.

### 2. Try the Core Loop

1. Give yourself a seed: `/farmadmin giveseed <yourname> golden_wheat 1` (see [Admin Commands](../admin-commands/admin-commands.md)).
2. Plant it on farmland in a matching biome (Plains/Sunflower Plains/Meadow for Golden Wheat).
3. Water it or wait for it to grow.
4. Harvest it once mature and check `/farm codex` and `/farm stats`.

## Updating

1. **Stop the server.**
2. Back up `plugins/SwagFarming/swagfarming.db` and your edited YAML files.
3. Replace `SwagFarming.jar`.
4. **Start the server.**

`config.yml` has `database.auto_backup` and `database.backup_interval` keys, but neither is currently read anywhere in the plugin — there is no automatic backup scheduler. Back up `swagfarming.db` manually before updating.

## Next Steps

* [Configuration](configuration.md)
* [Planting & Growth](../core-features/planting-and-growth.md)
* [Admin Commands](../admin-commands/admin-commands.md)
