# 💎 Crop Quality & Rarity

SwagFarming has two independent classification axes for crops: **Rarity** (a property of the crop itself) and **Quality** (rolled per-drop, at harvest time). Don't confuse them — they affect different things.

## Rarity

Each crop is assigned one of six rarity tiers in `crops.yml`:

`COMMON` → `UNCOMMON` → `RARE` → `EPIC` → `LEGENDARY` → `MYTHICAL`

Rarity is a fixed, cosmetic/classification property of the crop — it scales the crop's plant/harvest XP (`farming.xp_sources.plant_crop.<RARITY>` and `harvest_crop.<RARITY>`) and is shown in shop/codex UI, filtering, and unlock gating. Rarity does **not** itself affect growth speed or drop odds — that's what Quality is for.

| Rarity | Plant XP | Harvest XP |
|--------|----------|------------|
| Common | 1 | 3 |
| Uncommon | 2 | 7 |
| Rare | 5 | 15 |
| Epic | 10 | 30 |
| Legendary | 25 | 75 |
| Mythical | 50 | 150 |

Harvesting your first Mythical-rarity crop grants a one-time bonus (`harvest_first_mythical: 500` XP by default).

## Quality

Every individual drop from a harvest independently rolls a quality tier:

`REGULAR` → `SILVER` → `GOLD` → `AMETHYST`

The base roll uses that drop's `quality_distribution` weights defined in `crops.yml` (falling back to `farming.quality.default_distribution` if not set: 60/25/12/3). This base roll is then shifted upward by an accumulated **quality boost**, which stacks additively from:

* The **Green Thumb** skill's `quality_boost` (up to +0.25 at level 5).
* The crop's own accumulated `qualityModifier` (built up from favorable fertilizer applications over time).
* The active fertilizer's `quality_bonus` effect, if any.
* The active greenhouse's `quality_bonus` (only tier 3 currently grants one, +0.10).

Quality affects two things directly:

* **Sell price** — `sell_values.<QUALITY>` from the crop, multiplied by `shop.quality_multipliers.<QUALITY>` (Regular ×1.0, Silver ×1.5, Gold ×2.0, Amethyst ×3.0).
* **XP** — the primary drop's quality applies a multiplier from `farming.xp_sources.quality_bonus` (Silver ×1.2, Gold ×1.5, Amethyst ×2.0).

Your [Crop Codex](../progression/crop-codex.md) tracks the best quality you've ever harvested per crop, and several [Achievements](../progression/achievements.md) require harvesting a minimum number of Gold/Amethyst-quality drops.

## Related Pages

* [Planting & Growth](planting-and-growth.md)
* [Leveling & Skills](../progression/leveling-and-skills.md)
* [Shop](shop.md)
