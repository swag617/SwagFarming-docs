# 🏡 Greenhouses

Greenhouses are buildable regions, centered on the player at the moment of purchase, that boost every crop growing inside them.

## Tiers

| Tier | Size (W×D×H) | Max Crops | Growth Bonus | Quality Bonus | Cost | Unlock Level |
|------|---------------|-----------|---------------|----------------|------|---------------|
| Tier 1: Small | 7×7×5 | 30 | +15% | None | $5,000 | 15 |
| Tier 2: Medium | 11×11×7 | 75 | +30% | None | $20,000 | 30 |
| Tier 3: Large | 15×15×9 | 150 | +50% | +0.10 | $75,000 | 50 |

Only Tier 3 grants a quality bonus; Tiers 1 and 2 only affect growth speed.

## Building & Managing

Open `/farm greenhouse` to build a greenhouse at your current location (cost + level-gated, paid through Vault), toggle an existing greenhouse active/inactive, or destroy one. Effects apply automatically to any crop planted inside a greenhouse's region. There's no separate "enter" action.

## Weather & Season Bypass

Each greenhouse tier's config also defines `ignore_weather` and `ignore_season` flags. Both are genuinely wired up: a greenhouse configured with `ignore_weather: true` suppresses the passive-rain growth bonus and storm-charged quality rolls, and `ignore_season: true` suppresses the season-mismatch growth penalty, for any crop planted inside it. See [Weather & Seasons](weather-and-seasons.md) for how those effects work outside a greenhouse.

## Known Limitation: Biome Bypass Doesn't Work Yet

Each greenhouse tier's config also defines an `ignore_biome` flag (Tiers 2 and 3 set it `true`), implying that a greenhouse should let you grow crops outside their natural biome without the "wrong biome" growth penalty. **In the current build, this isn't actually wired up**: the growth calculation applies the crop's `wrong_biome` penalty unconditionally, regardless of whether you're inside a greenhouse configured to ignore it. Greenhouses genuinely boost growth speed, suppress weather/season penalties (see above), and boost Tier 3 quality, but they do not currently override biome restrictions. This is worth knowing before you build a greenhouse specifically to grow an out-of-biome crop.

## Performance Note

Greenhouse effect lookups (checking whether a given crop location is inside any greenhouse) are a linear scan over every greenhouse on the server, run on every crop growth tick and every harvest. This isn't a correctness issue, but on a server with a very large number of greenhouses it's a potential performance consideration worth being aware of.

## Related Pages

* [Planting & Growth](planting-and-growth.md)
* [Weather & Seasons](weather-and-seasons.md)
* [Farming Minions](farming-minions.md)
* [Roadmap & Known Limitations](../troubleshooting/roadmap.md)
