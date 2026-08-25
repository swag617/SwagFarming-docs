# ⚙️ Configuration

`config.yml` is the main configuration file, generated in `plugins/SwagFarming/`. Run `/farmadmin reload` after editing it — most sections reload live; a couple of things need a restart (noted below).

> Every key below is transcribed directly from the shipped `config.yml`. Where a key exists but nothing in the plugin actually reads it, that's called out explicitly rather than left implied.

## Plugin & Database

```yaml
plugin:
  version: 1.0.0
  language: en_US
  debug_mode: false

database:
  type: sqlite
  file: swagfarming.db
  auto_backup: true
  backup_interval: 86400
```

* `database.type` — always SQLite in practice; there is no other storage backend implemented, so this key is effectively decorative.
* `database.auto_backup` / `backup_interval` — not currently acted on anywhere; there is no automatic backup job. Back up `swagfarming.db` manually.
* `plugin.debug_mode` — toggled by `/farmadmin debug`, but nothing in the plugin currently reads this flag to change log verbosity.

## Economy

```yaml
economy:
  use_vault: true
  currency_symbol: "$"
```

If Vault (and an economy plugin) isn't installed, purchases are treated as free and crop sales won't pay out. See [Shop](../core-features/shop.md).

## Farming — Growth, Quality, Progression

```yaml
farming:
  growth:
    chunk_unload_safe: true
    check_interval: 30
    async_processing: true
    particle_effects: true
    sound_effects: true

  quality:
    enabled: true
    default_distribution:
      REGULAR: 60
      SILVER: 25
      GOLD: 12
      AMETHYST: 3

  progression:
    enabled: true
    base_xp: 100
    curve_exponent: 1.5
    max_level: 100
    skill_points_per_level: 1
    jobs_mode: standalone

  environment:
    biome_check: true
    light_check: true
    water_check: true
    temperature_check: false

  protection:
    prevent_trampling: true
    prevent_explosion_damage: true
    prevent_mob_griefing: true
```

* `growth.check_interval` — seconds between growth recalculation passes over all loaded crops.
* `quality.default_distribution` — fallback quality weights; each crop's `crops.yml` entry can override this per-drop.
* `progression.jobs_mode` — `standalone` (SwagFarming's own leveling, default), `swagjobs` (forward XP to SwagJobs' FARMER job), or the undocumented `fleajobs` (forward to FleaJobs). Total XP is still tracked internally for stats regardless of mode.
* `environment.temperature_check` — the flag exists but there is no temperature system implemented; leave it `false`.

## XP Sources

```yaml
farming:
  xp_sources:
    plant_crop:
      COMMON: 1
      UNCOMMON: 2
      RARE: 5
      EPIC: 10
      LEGENDARY: 25
      MYTHICAL: 50
    harvest_crop:
      COMMON: 3
      UNCOMMON: 7
      RARE: 15
      EPIC: 30
      LEGENDARY: 75
      MYTHICAL: 150
    discover_new_crop: 50
    quality_bonus:
      SILVER: 1.2
      GOLD: 1.5
      AMETHYST: 2.0
    water_crop: 1
    fertilize_crop: 2
    harvest_first_mythical: 500
```

## Watering

```yaml
watering:
  enabled: true
  water_proximity_bonus: 0.15
  watering_cans: true
  sprinklers: true
  default_watered_duration: 600

  watering_can_tiers:
    basic:
      id: "executableitems:basic_watering_can"
      material: WATER_BUCKET
      custom_model_data: 2001
      radius: 0
      duration: 600
      cooldown: 5
    advanced:
      id: "executableitems:advanced_watering_can"
      material: WATER_BUCKET
      custom_model_data: 2002
      radius: 1
      duration: 1200
      cooldown: 3
    elite:
      id: "executableitems:elite_watering_can"
      material: WATER_BUCKET
      custom_model_data: 2003
      radius: 2
      duration: 1800
      cooldown: 1
```

Watering cans are identified by material + custom model data (falling back to a display-name match). The `id` field is a label for external item plugins/resource packs — it isn't resolved through ItemsAdder/Oraxen at runtime. See [Watering & Fertilizer](../core-features/watering-and-fertilizer.md).

## Fertilizers

```yaml
fertilizers:
  enabled: true
  stackable_effects: false
  max_stacked_effects: 3
```

Six fertilizer types ship by default (`speed_fertilizer_1`, `speed_fertilizer_2`, `quality_fertilizer`, `yield_fertilizer`, `miracle_grow`, `mega_fertilizer`) — full details on the [Watering & Fertilizer](../core-features/watering-and-fertilizer.md) page. By default fertilizer effects do not stack; re-applying to an already-fertilized crop is rejected unless `stackable_effects: true`.

## Sprinklers

```yaml
sprinklers:
  enabled: true
  types:
    tier1: { placement_block: COMPOSTER,     radius: 3, water_capacity: 1000,  water_consumption: 1, tick_rate: 20 }
    tier2: { placement_block: BREWING_STAND, radius: 5, water_capacity: 5000,  water_consumption: 2, tick_rate: 20 }
    tier3: { placement_block: BEACON,        radius: 7, water_capacity: 10000, water_consumption: 3, tick_rate: 20 }
```

Sprinklers are ordinary blocks (a composter, brewing stand, or beacon) that the plugin treats specially when placed. See [Sprinklers](../core-features/sprinklers.md) for the refill caveat.

## Greenhouses

```yaml
greenhouses:
  enabled: true
  types:
    tier1_small:  { size: {width: 7,  depth: 7,  height: 5}, build_cost: 5000.0,  unlock_level: 15, max_crops: 30,  growth_multiplier: 1.15, quality_bonus: 0.00 }
    tier2_medium: { size: {width: 11, depth: 11, height: 7}, build_cost: 20000.0, unlock_level: 30, max_crops: 75,  growth_multiplier: 1.30, quality_bonus: 0.00 }
    tier3_large:  { size: {width: 15, depth: 15, height: 9}, build_cost: 75000.0, unlock_level: 50, max_crops: 150, growth_multiplier: 1.50, quality_bonus: 0.10 }
```

(Simplified for readability — see the full `effects` block per tier in your `config.yml`, including `ignore_biome`, `ignore_season`, and `ignore_weather` flags. **Note:** `ignore_season` and `ignore_weather` are genuinely consulted by [Weather & Seasons](../core-features/weather-and-seasons.md); `ignore_biome` is configured but still **not** consulted by the growth calculation — greenhouses boost growth speed and tier-3 quality and suppress weather/season penalties, but do not currently bypass the wrong-biome growth penalty in practice. See [Greenhouses](../core-features/greenhouses.md).)

## Farming Minions

```yaml
minions:
  enabled: true
  max_per_player_global: 20
  update_interval: 60
  types:
    tier1_basic:    { harvest_radius: 3, harvest_interval: 300, storage_slots: 27, max_per_player: 2,  purchase_cost: 10000.0,  unlock_level: 20 }
    tier2_advanced: { harvest_radius: 5, harvest_interval: 180, storage_slots: 54, max_per_player: 5,  purchase_cost: 50000.0,  unlock_level: 40 }
    tier3_master:   { harvest_radius: 7, harvest_interval: 60,  storage_slots: 54, max_per_player: 10, purchase_cost: 250000.0, unlock_level: 60 }
```

Each tier also has `auto_fertilize`/`auto_water`/`fertilizer_chance` keys in the shipped config — these are **not currently implemented**; minions never fertilize or water crops regardless of these settings. See [Farming Minions](../core-features/farming-minions.md).

## Shop

```yaml
shop:
  enabled: true
  dynamic_pricing: false
  seed_prices:
    COMMON: 10
    UNCOMMON: 25
    RARE: 75
    EPIC: 200
    LEGENDARY: 500
    MYTHICAL: 2000
  quality_multipliers:
    REGULAR: 1.0
    SILVER: 1.5
    GOLD: 2.0
    AMETHYST: 3.0
  bulk_bonuses:
    enabled: true
    bonus_per_stack: 0.05
    max_bonus: 0.50
  autosell:
    executableitems_ids: []
```

`shop.autosell.executableitems_ids` is a list of **ExecutableItems** item IDs (built via EI's in-game item builder, e.g. a hoe with an "Auto-Harvester" ability). Any tool built from a listed EI item automatically routes its harvests through `AutoSellManager` instead of adding them to your inventory — no PDC tags or EI premium features required. Empty by default; nothing auto-sells until an admin opts an item in. There's also a native `autosell_enabled` PDC item flag that does the same thing, but nothing in the plugin currently grants it onto any tool — see [Shop](../core-features/shop.md#auto-sell).

## Weather & Seasons

```yaml
weather:
  enabled: true
  growth_multipliers:
    LIGHT_RAIN: 1.15
    RAIN: 1.30
    HEAVY_RAIN: 1.45
    THUNDERSTORM: 1.60
  storm_charged_chance_per_tick: 0.02
  storm_charged_quality_bonus: 0.10
  season_match_multiplier: 1.0
  season_mismatch_multiplier: 0.5
```

This replaces the old `seasons` config block from earlier builds, which was dead configuration with no code behind it. `WeatherManager` now genuinely reads real rain/storm intensity (and, if the optional **SwagWeather** plugin is installed alongside the required **SwagAPI**, real in-game seasons) and applies the multipliers above to crop growth. Without SwagWeather, weather still works via a vanilla fallback (`isThundering()`/`hasStorm()`), but seasons are simply inactive. Full details on the [Weather & Seasons](../core-features/weather-and-seasons.md) page.

## Achievements & Leaderboards

```yaml
achievements:
  enabled: true
  announce_completion: true

leaderboards:
  enabled: true
  update_interval: 300
```

## Skills

Six skills, each with per-level `skill_points` + `money` cost and a per-level effect value. Full defaults and effect explanations are on the [Leveling & Skills](../progression/leveling-and-skills.md) page — the structure in `config.yml` looks like:

```yaml
skills:
  green_thumb:
    max_level: 5
    cost_per_level:
      1: {skill_points: 1, money: 1000}
      # ... up to level 5
    effects:
      1: {quality_boost: 0.05}
      # ... up to level 5
  botanist: { ... }
  efficient_farmer: { ... }
  master_merchant: { ... }
  xp_farmer: { ... }
  water_conservation: { max_level: 3, ... }
```

## Prestige

```yaml
prestige:
  enabled: true
  bonus_per_level: 0.02
  quality_bonus_per_level: 0.02
  max_prestige: 10
```

Once a player has maxed every farming skill and reached 100% crop codex completion, `/farm prestige` lets them prestige for a small permanent bonus — `+2%` growth speed and sell price per level (`CalculationUtil#getPrestigeMultiplier`), plus `+0.02` additive quality boost per level, up to `max_prestige` (default 10) levels. See [Leveling & Skills](../progression/leveling-and-skills.md#prestige).

## Discord

```yaml
discord:
  enabled: true
  webhook-name: "farming"
```

When a player prestiges, SwagFarming publishes a `discordutils:notify` event over SwagAPI's event bus with this webhook name. This only does anything if the separate **DiscordUtils** plugin is installed with a matching `webhooks.<webhook-name>` entry in *its own* `config.yml` — SwagFarming has no compile-time or reflection dependency on DiscordUtils itself, so nothing breaks if it's absent.

## Inspector Tool

```yaml
inspector_tool:
  material: STICK
  custom_model_data: 5001
  display_name: "&aCrop Inspector"
  lore:
    - "&7Right-click crops to view"
    - "&7detailed information"
```

Right-clicking a planted crop with this item shows growth progress and quality forecast information.

## MythicMobs

```yaml
mythic:
  enabled: true
```

This flag is not actually read anywhere — MythicMobs integration is enabled purely by whether the MythicMobs plugin is present on the server, regardless of this setting. To use Mythic items, add `mythic_seed_item` (on a crop) and/or `mythic_item` (on a drop entry) in `crops.yml`.

## ItemsAdder & Oraxen

`config.yml` and `crops.yml` reference ItemsAdder/Oraxen item IDs extensively (e.g. `item: "itemsadder:speed_fertilizer_1"`). Current state, item type by item type:

* **Fertilizers** — `FertilizerManager` genuinely resolves fertilizer items through ItemsAdder's namespaced ID (the `item:` field under `fertilizers.types.<id>`) when ItemsAdder is installed and that field is set, falling back to material + custom-model-data matching only for entries without an ItemsAdder id, or on servers without ItemsAdder.
* **Watering cans & sprinklers** — still identified purely by material + custom model data (with a display-name fallback); the `id` field under `watering.watering_can_tiers` is a label only, not a live lookup.
* **Seeds & harvest drops** — always vanilla `Material` + custom model data; not resolved through ItemsAdder.
* **Oraxen** — the integration class exists and would technically function, but it's **never invoked anywhere** in the plugin's managers or listeners, for any item type.

If you want custom textures for anything other than fertilizers today, map them via resource-pack custom model data rather than relying on ItemsAdder/Oraxen namespaced IDs.

## What Requires a Restart

Everything above is picked up by `/farmadmin reload` **except**: enabling/disabling MythicMobs, Vault, PlaceholderAPI, WorldGuard, ItemsAdder, or Oraxen support — those integrations are only detected during plugin startup (`onEnable`).

## Related Pages

* [Installation](installation.md)
* [Admin Commands](../admin-commands/admin-commands.md)
* [Roadmap & Known Limitations](../troubleshooting/roadmap.md)
