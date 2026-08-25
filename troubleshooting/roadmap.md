# Roadmap & Known Limitations

SwagFarming is under active development. This page is the single, honest list of what's configured but not actually working yet, so you don't mistake a planned feature for a bug — or a bug for intended behavior.

## Not Implemented At All

* **Temperature requirements.** `farming.environment.temperature_check` exists as a flag, but no crop requirement or growth check ever evaluates temperature.
* **In-game crop creation.** Crops are authored entirely through `crops.yml`; there's no `/farmadmin createcrop` wizard or similar in-game authoring tool.
* **Sprinkler refilling.** Once a sprinkler's water tank is empty it deactivates permanently — there's no refill item, command, or GUI action yet. Replace the block to reset it.

## Configured But Not Wired Up

* **Greenhouse biome bypass.** `ignore_biome` is configured per greenhouse tier, but the growth calculation never checks it — greenhouses boost growth speed (and Tier 3 quality) and now genuinely suppress the *weather*/*season* penalties (see [Weather & Seasons](../core-features/weather-and-seasons.md)), but they still don't let you bypass the "wrong biome" growth penalty.
* **Minion auto-fertilize / auto-water.** Tiers 2 and 3 configure `auto_fertilize`, `fertilizer_chance`, and `auto_water`, implying minions should periodically fertilize/water nearby crops — no code currently reads or acts on these flags. Minions only auto-harvest.
* **`plugin.debug_mode`.** Toggleable via `/farmadmin debug` and persisted to config, but nothing reads it to change logging behavior.
* **Database auto-backup.** `database.auto_backup` and `database.backup_interval` exist in config but no scheduled backup job runs. Back up `swagfarming.db` manually.
* **`mythic.enabled`.** MythicMobs integration is actually gated purely by whether the MythicMobs plugin is installed, not by this config flag.
* **Oraxen item resolution.** The Oraxen integration class exists and would technically function, but it's never invoked by any manager or listener — no item the plugin creates is resolved through Oraxen. If you want custom textures today, map them via resource-pack custom model data instead.
* **Watering can / sprinkler identification via ItemsAdder.** Unlike fertilizers (see below), watering cans and sprinkler blocks are still identified purely by material + custom model data (with a display-name fallback) — the `id` fields under `watering.watering_can_tiers` are labels only, not live ItemsAdder lookups.

## Fixed Since Earlier Builds

A few things that used to be broken or unimplemented are now genuinely working — noted here since older notes (or an out-of-date server owner) might still assume otherwise:

* **Seasons and reactive weather are real.** The old dead `seasons` config stub is gone; weather/season effects are now driven by `WeatherManager` via a SwagWeather integration (or a vanilla-only fallback if SwagWeather isn't installed). See [Weather & Seasons](../core-features/weather-and-seasons.md).
* **`messages.yml` no longer exists.** It was removed entirely rather than left as a trap — every player-facing message is intentionally hardcoded in the plugin's Java source. There's nothing to edit here; this isn't a bug.
* **Minion storage now persists.** Items sitting in a minion's storage are serialized to the database (`farming_minions.storage_contents`) and restored on the next startup — a server restart no longer loses them.
* **Achievement item rewards now work.** `achievements.yml`'s `rewards.item` field is now actually granted (format `MATERIAL` or `MATERIAL:AMOUNT`) in addition to money/XP/skill points. No shipped achievement uses this by default, but a custom one now will.
* **ItemsAdder is actually used — for fertilizers.** `FertilizerManager` now prefers ItemsAdder's namespaced item ID (when ItemsAdder is installed and a fertilizer entry has one configured) over material/custom-model-data matching, which is more stable against re-texturing. This is scoped to fertilizers only — seeds, watering cans, and sprinklers are unaffected (see above).
* **Greenhouse `ignore_season`/`ignore_weather` bypass now work**, wired up alongside the new weather system (`ignore_biome` is the one flag still not consulted — see above).

## Working As a Simplified Version

* **Minion harvesting** only ever takes a crop's *first* configured drop entry — no rare drops, no quantity ranges, no quality rolls, and no money/XP/codex/achievement side effects like a manual harvest gets. Minions are a convenience for bulk collection, not a full replacement for harvesting yourself.
* **Leaderboard rank lookup** only searches the cached top-10 — if you're ranked 11th or below, your rank won't display.
* **Auto-sell is "API now, enchantment later."** `AutoSellManager` and the `autosell_enabled` PDC item flag exist and are fully wired into harvesting, but nothing in the plugin currently grants that flag onto a tool — the only live way to trigger auto-sell today is listing an ExecutableItems item ID under `shop.autosell.executableitems_ids`. See [Shop](../core-features/shop.md).

## Not Present, But SQLite-Only Is Intentional

There is no MySQL/remote-database backend — SQLite is the only storage option, and that isn't expected to change in the near term.

## What This Means For You

Everything **not** listed above — planting, growth, watering, fertilizing (including the ItemsAdder item-ID path), sprinklers (aside from refilling), greenhouses (aside from the biome bypass), minions (aside from the two items above), skills, leveling, prestige, weather/seasons, the crop codex, achievements, leaderboards (aside from rank-below-10), and the Vault-backed shop — is real, functional, and safe to build on.

## Related Pages

* [Troubleshooting](troubleshooting.md)
* [Configuration](../getting-started/configuration.md)
* [Weather & Seasons](../core-features/weather-and-seasons.md)
