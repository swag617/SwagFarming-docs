# Welcome to SwagFarming

> **SwagFarming** is a custom-crops farming plugin for Minecraft servers running Paper/Spigot 1.21+. It replaces vanilla farming with a configurable crop system, growth mechanics, and a full progression loop.

> **Status: Active development.** SwagFarming is a real, playable plugin with a solid core loop, but several systems referenced in its configuration are not fully wired up yet. This site documents exactly what works today and calls out what doesn't — see [Roadmap & Known Limitations](troubleshooting/roadmap.md) before you rely on anything that sounds too good to be true.

## What Makes SwagFarming Special?

* **Custom Crops** — crops are defined in `crops.yml` with their own growth stages, biome/light/water requirements, and drop tables. The plugin ships with 5 custom crops plus money trees and ore bushes, and a companion-planting synergy grid between specific crop pairs.
* **Real-Time, Chunk-Safe Growth** — growth is timestamp-based rather than a tick loop, so crops keep growing correctly even through chunk unloads and server restarts.
* **Reactive Weather & Seasons** — real rain/storms genuinely speed up outdoor crops (and can roll a permanent quality upgrade during thunderstorms); seasons, when the companion SwagWeather plugin is installed, apply a growth bonus or penalty per crop. See [Weather & Seasons](core-features/weather-and-seasons.md).
* **Rarity & Quality** — every crop has a rarity tier (Common → Mythical) and every harvested drop rolls an independent quality tier (Regular/Silver/Gold/Amethyst) that affects sell price and XP.
* **Watering & Fertilizer** — watering cans and sprinklers apply a real, measurable growth-speed multiplier; fertilizers add growth speed, quality, or drop-multiplier buffs (or instantly skip growth stages).
* **Greenhouses & Farming Minions** — buildable regions that boost growth, plus automated ArmorStand minions that harvest crops for you (minion storage now persists across restarts).
* **Progression & Prestige** — a farming level/XP curve, a 6-node skill tree (Vault money + skill points), a discovery-based crop codex, 20 achievements, 5 live leaderboard categories, and a crop-prestige system once every skill is maxed and the codex is 100% complete.
* **Vault-Powered Shop** — sell harvested crops for money, with quality-based multipliers, bulk-sale bonuses, and an ExecutableItems-driven auto-sell hook.
* **Soft Integrations** — Vault, PlaceholderAPI, WorldGuard, MythicMobs/MythicCrucible, and ItemsAdder (for fertilizers) are genuinely wired in; SwagAPI is a hard dependency that also powers the optional SwagWeather and Discord integrations. See [Configuration](getting-started/configuration.md) for the honest breakdown of what each integration actually does.

## Core Philosophy

### Growth Is Multiplicative
Growth speed and crop quality are built from multiple stacking modifiers — biome match, light level, watering, fertilizer, skills, and greenhouse tier all combine to produce the final rate. There's always more than one way to speed up a crop.

### Progression Comes From Playing
Farming levels gate which crops, greenhouses, and minions you can unlock. Skill points and Vault money (earned by selling crops) are spent on permanent upgrades through the Skill Tree.

### Config-Driven Content
Crops, fertilizers, sprinklers, greenhouses, minions, and skills are all defined in YAML. Server owners can add or tune crops without touching Java code — `/farmadmin reload` picks up changes live.

## Quick Links

| Topic | Description | Link |
|-------|-------------|------|
| **Installation** | Get the plugin running in a few minutes | [Installation Guide](getting-started/installation.md) |
| **Planting & Growth** | How crops actually grow | [Planting & Growth](core-features/planting-and-growth.md) |
| **Admin Commands** | Full `/farmadmin` reference | [Admin Commands](admin-commands/admin-commands.md) |
| **Roadmap** | What's planned but not built yet | [Roadmap & Known Limitations](troubleshooting/roadmap.md) |

## What's Not Finished Yet

SwagFarming is honest about its current maturity. A few things worth knowing up front:

* **Greenhouses don't bypass biome restrictions yet.** `ignore_biome` is configured per tier but never consulted by the growth calculation — the "wrong biome" growth penalty always applies. (Weather/season bypass on the other hand, `ignore_weather`/`ignore_season`, genuinely works.)
* **Minion auto-fertilize/auto-water flags don't do anything.** Minions only auto-harvest; the `auto_fertilize`/`auto_water` config keys on Tiers 2/3 are unread.
* **Oraxen is declared but never invoked.** ItemsAdder is now genuinely used for fertilizer identification, but Oraxen support is stubbed and unused everywhere.
* **Auto-sell has no live trigger of its own yet.** The `autosell_enabled` item flag and `AutoSellManager` are fully wired into harvesting, but nothing grants that flag — the only working path today is listing an ExecutableItems item ID in config.

A complete, itemized list lives on the [Roadmap & Known Limitations](troubleshooting/roadmap.md) page — read it before reporting something as "broken" that's simply not built yet.

## Community

Questions, bug reports, and feedback are welcome on Discord.

## Credits

**Developer:** Swag
**Built With:** Java 21+, Paper API, SQLite

## License

SwagFarming is proprietary software developed for Swag. All rights reserved © 2026.

---

> **Need Help?** Check the [Troubleshooting](troubleshooting/troubleshooting.md) page or reach out on Discord.
