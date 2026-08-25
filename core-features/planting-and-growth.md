# 🌱 Planting & Growth

## Crops

Crops are fully defined in `crops.yml` — the shipped file ships **5 custom crops** (`golden_wheat`, `fire_corn`, `mystic_bean`, `ice_berry`, `starlight_mushroom`) plus two special-plant categories (`money_trees`, `ore_bushes`, covered on their own since they behave differently — see below). Each crop entry controls its own seed item, growth stages, requirements, drops, and sell values — server owners can add more crops without touching Java code.

A crop definition includes:

* `display_name`, `rarity`, `description` — cosmetic/classification.
* `seed_material` / `seed_custom_model_data` / `seed_price` — how the seed item looks and what it costs in the shop.
* `growth_stages` / `base_growth_time` / `stage_blocks` — how many stages the crop passes through, the base time (seconds) to fully grow, and which block represents each stage.
* `farmland_required` — the block type the seed must be planted on (e.g. `FARMLAND`, or `SOUL_SAND` for Fire Corn).
* `requirements` — `light_level` range, `water_proximity`, and a `biomes` list.
* `seasons` — an optional list (e.g. `[SPRING, SUMMER]`) of seasons the crop grows normally in, consumed by [Weather & Seasons](weather-and-seasons.md). Omit for a season-agnostic crop.
* `growth_modifiers` — multipliers for `optimal_biome`, `watered`, `fertilized`, `wrong_biome`, `low_light`.
* `harvest` — `drops`, `rare_drops`, `xp_reward`, `money_reward`, `break_stem`, `require_mature`.
* `sell_values` — price per quality tier.
* `unlock` — `farming_level` gate and `discovery_method`.

## Planting

Right-click a registered seed item onto valid farmland to plant it. On plant, the plugin checks:

* **Farming level** — if the crop's `unlock.farming_level` is higher than your level, planting is blocked (unless you have `swagfarming.bypass.restrictions`).
* **Farmland type** — must match the crop's `farmland_required`.
* **WorldGuard** — if installed, the region must allow you to build there.

A successful plant grants XP (from `farming.xp_sources.plant_crop.<RARITY>`) and creates a tracked crop entry at stage 0.

## Growth

Growth is **timestamp-based**, not a per-tick simulation loop. Every planted crop stores when it was last updated; a repeating task (interval set by `farming.growth.check_interval`, default 30 seconds) recalculates growth for crops in currently loaded chunks based on real elapsed time — plus a catch-up pass whenever a chunk loads. This means crops keep growing correctly through chunk unloads and server restarts, rather than needing to stay loaded the whole time.

Growth speed is the product of several multiplicative modifiers (all applied together, not just the highest one):

* Biome match — `optimal_biome` bonus or `wrong_biome` penalty, from the crop's `growth_modifiers`.
* Light level — `low_light` penalty if below the crop's minimum.
* Watered state — the crop's `growth_modifiers.watered` value (see [Watering & Fertilizer](watering-and-fertilizer.md) — this is usually a bonus, but some crops define it as a penalty).
* Active fertilizer's `growth_speed` effect, if any.
* The **Botanist** skill's growth-speed bonus, plus a small permanent bonus from [crop prestige](../progression/leveling-and-skills.md#prestige).
* **Companion planting synergy** — `crops.yml`'s `synergy_pairs` block declares bonus/penalty multipliers for specific crop pairs (e.g. Golden Wheat next to Ice Berry is a genuine +15% bonus; Fire Corn next to Ice Berry is a −15% penalty). Declaring a pair once applies in both directions. The growth tick scans the 4 orthogonally-adjacent blocks for a different planted crop and multiplies in any matching pair's bonus.
* Real-world weather and (if the SwagWeather plugin is installed) the current season — see [Weather & Seasons](weather-and-seasons.md) for the full mechanic, including the storm-charged quality roll during thunderstorms.
* The active greenhouse's `growth_multiplier`, if the crop is inside one.

When accumulated growth time crosses a stage threshold, the crop's world block is swapped to the next `stage_blocks` entry.

## Harvesting

Break a mature crop block to harvest it. On harvest, the plugin:

1. Confirms the crop is at its final growth stage (`require_mature`) and checks WorldGuard permissions.
2. Rolls quality independently for each configured drop (see [Crop Quality & Rarity](quality-and-rarity.md)).
3. Applies drop-amount and quality bonuses from skills, active fertilizer, and greenhouse tier.
4. Pays out money (via Vault) and XP.
5. Records the catch in your [Crop Codex](../progression/crop-codex.md) and checks for newly-completed [Achievements](../progression/achievements.md).
6. Either removes the block (if the crop's `break_stem: true`) or resets it back to stage 0 for regrowth.

## Special Plants

`crops.yml` also defines **money trees** and **ore bushes** (`special_plants.money_trees` / `special_plants.ore_bushes` in `config.yml`, both enabled by default) — three money tree tiers and three ore bushes (iron/gold/diamond). These follow the same planting/growth/harvest mechanics as regular crops but are configured as a distinct block in `crops.yml`.

## Related Pages

* [Crop Quality & Rarity](quality-and-rarity.md)
* [Watering & Fertilizer](watering-and-fertilizer.md)
* [Weather & Seasons](weather-and-seasons.md)
* [Greenhouses](greenhouses.md)
