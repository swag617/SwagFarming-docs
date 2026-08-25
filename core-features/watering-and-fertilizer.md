# 💧 Watering & Fertilizer

## Watering

Watering is a genuinely mechanical system: it applies a real growth-speed multiplier, not just a cosmetic status.

**Watering cans** are detected by custom model data (falling back to a material + display-name match) against three configured tiers:

| Tier | Radius | Watered Duration | Cooldown |
|------|--------|-------------------|----------|
| Basic | Single crop (0) | 600s (10 min) | 5s |
| Advanced | 1 block | 1200s (20 min) | 3s |
| Elite | 2 blocks | 1800s (30 min) | 1s |

Right-clicking a crop with a watering can (respecting its cooldown) marks every `PlantedCrop` in range as watered until a timestamp (`wateredUntil`). While watered, the crop's growth speed is multiplied by its own `growth_modifiers.watered` value from `crops.yml`. This is usually a bonus (e.g. ×1.15 for Golden Wheat), but it's crop-specific and can even be a penalty for some crops (Fire Corn's `watered` modifier is 0.8).

The **Water Conservation** skill extends how long a watering lasts. Watering also grants a small amount of XP (`farming.xp_sources.water_crop`, default 1) and counts toward your stats and relevant achievements.

## Fertilizer

Six fertilizer types ship by default, each a distinct item (material + custom model data):

| Fertilizer | Material | Effect | Duration |
|------------|----------|--------|----------|
| Speed Fertilizer I | Bone Meal | +25% growth speed | 30 min |
| Speed Fertilizer II | Bone Meal | +50% growth speed | 1 hour |
| Quality Fertilizer | Glowstone Dust | +0.15 quality boost | 30 min |
| Yield Fertilizer | Sugar | ×1.3 drop amount | 30 min |
| Miracle Grow | Nether Star | Instantly skips 2 growth stages | Instant, no duration |
| Mega Fertilizer | Enchanted Golden Apple | +100% growth speed, +0.25 quality, ×1.5 drops | 2 hours |

Right-clicking a fertilizer onto a planted crop applies its effect one of two ways:

* **Instant** (Miracle Grow): immediately advances the crop by its configured number of stages.
* **Timed** (everything else): stores the effect (`growth_speed`, `quality_bonus`, `drop_multiplier`) on the crop, expiring after the fertilizer's duration.

By default (`fertilizers.stackable_effects: false`), fertilizers **do not stack**: applying a second fertilizer to an already-fertilized crop is rejected until the first one expires, unless an admin flips `stackable_effects: true` in `config.yml`.

Fertilizing grants a small amount of XP (`farming.xp_sources.fertilize_crop`, default 2).

### Fertilizer Identification & ItemsAdder

Unlike watering cans, fertilizer identification genuinely checks **ItemsAdder** first: if ItemsAdder is installed and a fertilizer's `item:` field (an ItemsAdder namespaced ID) is set, that ID is matched directly, which is more stable than material/custom-model-data matching if an admin later re-textures the item. Fertilizer entries without an ItemsAdder id, or servers without ItemsAdder installed, fall back to the material + custom-model-data/display-name matching described above. This ItemsAdder path does **not** extend to watering cans or sprinklers. Those remain material/CMD-only. See [Configuration](../getting-started/configuration.md#itemsadder--oraxen).

## Related Pages

* [Planting & Growth](planting-and-growth.md)
* [Sprinklers](sprinklers.md)
* [Leveling & Skills](../progression/leveling-and-skills.md)
