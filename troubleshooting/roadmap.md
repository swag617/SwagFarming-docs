# Roadmap & Known Limitations

SwagFarming is under active development. This page is the single, honest list of what's configured but not actually working yet, so you don't mistake a planned feature for a bug — or a bug for intended behavior.

## Not Implemented At All

* **Seasons.** `config.yml` ships a full `seasons` block (`enabled: false`, `mode: INTERNAL`, season length, current season) but there is no `SeasonManager` or any code that applies seasonal effects. Nothing changes based on season, regardless of this setting.
* **Temperature requirements.** `farming.environment.temperature_check` exists as a flag, but no crop requirement or growth check ever evaluates temperature.
* **In-game crop creation.** Crops are authored entirely through `crops.yml`; there's no `/farmadmin createcrop` wizard or similar in-game authoring tool.
* **Sprinkler refilling.** Once a sprinkler's water tank is empty it deactivates permanently — there's no refill item, command, or GUI action yet. Replace the block to reset it.

## Configured But Not Wired Up

* **`messages.yml` has no effect.** The file is generated and loaded, and a `MessageUtil` exists with `get()`/`send()`/`format()` methods designed to read from it — but every actual player-facing message in the plugin is a hardcoded string, not a call into those methods. Editing `messages.yml` currently changes nothing in-game.
* **Greenhouse biome/season bypass.** `ignore_biome` and `ignore_season` are configured per greenhouse tier, but the growth calculation never checks them — greenhouses boost growth speed (and Tier 3 quality) but don't currently let you bypass biome restrictions.
* **Minion auto-fertilize / auto-water.** Tiers 2 and 3 configure `auto_fertilize`, `fertilizer_chance`, and `auto_water`, implying minions should periodically fertilize/water nearby crops — no code currently reads or acts on these flags. Minions only auto-harvest.
* **Minion storage persistence.** Items sitting in a minion's storage are not saved to the database and are lost on server restart.
* **Achievement item rewards.** `achievements.yml` supports a `rewards.item` field and it's correctly parsed, but the reward-granting code never actually gives out the item — only money/XP/skill points are applied. No shipped achievement uses an item reward, so this is latent rather than currently visible.
* **`plugin.debug_mode`.** Toggleable via `/farmadmin debug` and persisted to config, but nothing reads it to change logging behavior.
* **Database auto-backup.** `database.auto_backup` and `database.backup_interval` exist in config but no scheduled backup job runs. Back up `swagfarming.db` manually.
* **`mythic.enabled`.** MythicMobs integration is actually gated purely by whether the MythicMobs plugin is installed, not by this config flag.
* **ItemsAdder / Oraxen item resolution.** Both integrations are implemented (they'd correctly fetch items by namespaced ID if called), but neither is ever invoked by any manager or listener. All items the plugin creates use vanilla materials with custom model data — the ItemsAdder/Oraxen IDs referenced throughout `config.yml`/`crops.yml` are documentation-only right now, not live lookups.

## Working As a Simplified Version

* **Minion harvesting** only ever takes a crop's *first* configured drop entry — no rare drops, no quantity ranges, no quality rolls, and no money/XP/codex/achievement side effects like a manual harvest gets. Minions are a convenience for bulk collection, not a full replacement for harvesting yourself.
* **Leaderboard rank lookup** only searches the cached top-10 — if you're ranked 11th or below, your rank won't display.

## Not Present, But SQLite-Only Is Intentional

There is no MySQL/remote-database backend — SQLite is the only storage option, and that isn't expected to change in the near term.

## What This Means For You

Everything **not** listed above — planting, growth, watering, fertilizing, sprinklers (aside from refilling), greenhouses (aside from the biome bypass), minions (aside from the three items above), skills, leveling, the crop codex, achievements (aside from item rewards), leaderboards (aside from rank-below-10), and the Vault-backed shop — is real, functional, and safe to build on.

## Related Pages

* [Troubleshooting](troubleshooting.md)
* [Configuration](../getting-started/configuration.md)
