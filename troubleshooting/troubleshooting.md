# Troubleshooting

## Plugin Won't Load

**Check:**
1. Java version — SwagFarming is compiled for Java 21+ (matching Paper 1.21's own minimum).
2. Server type — built against Paper's `api-version: "1.21"`; use Paper (or a compatible fork) on 1.21+.
3. Console log for the actual startup exception — SwagFarming has no hard dependencies, so a load failure is almost always a version mismatch rather than a missing plugin.

## Crops Won't Grow

1. Check `farming.growth.check_interval` in `config.yml` — growth is recalculated on this interval (default 30s), not instantly.
2. Confirm the crop's `farmland_required` block type matches what you planted on.
3. Confirm you're in one of the crop's allowed `biomes` — growing outside them applies the `wrong_biome` penalty (it doesn't block growth outright, just slows it).
4. Check light level if `farming.environment.light_check: true`.
5. Chunk must be loaded for it to actually tick — growth timestamps still catch up correctly once the chunk loads again, so nothing is lost, it just won't visibly advance while unloaded.

## Selling / Buying Doesn't Work

1. Confirm Vault **and** an economy plugin (EssentialsX, CMI, etc.) are both installed.
2. Check console on startup for Vault hook confirmation.
3. Without Vault, buying is effectively free (no funds check happens) and selling won't pay out — this isn't a bug, it's the documented fallback behavior. See [Shop](../core-features/shop.md).

## Sprinkler Stopped Watering

Sprinklers have a finite water tank and **no in-game refill mechanic currently exists**. Once depleted, a sprinkler deactivates permanently — break and re-place the block to reset it. See [Sprinklers](../core-features/sprinklers.md).

## Minion Lost Its Items

Minion storage is persisted to the database (`farming_minions.storage_contents`), so this should no longer happen across a normal restart or reload — withdraw items via `/farm minions` as usual. If items still went missing, that points to an actual bug (e.g. the minion's chunk unloading mid-save) rather than expected behavior — report it with your server log.

## There's No `messages.yml`

That's intentional, not a missing file — SwagFarming does not use a `messages.yml`. Every player-facing message is hardcoded in the plugin's Java source and can't currently be edited via config. See [Roadmap & Known Limitations](roadmap.md).

## Greenhouse Isn't Bypassing Biome Restrictions

Tiers 2 and 3 are configured with `ignore_biome: true`, but this isn't currently wired into the growth calculation — greenhouses boost growth speed (and Tier 3 quality), and now genuinely suppress the *weather*/*season* penalties (see [Weather & Seasons](../core-features/weather-and-seasons.md)), but they still do not override the wrong-biome growth penalty. See [Greenhouses](../core-features/greenhouses.md).

## Still Stuck?

Reach out on Discord with your server log and `config.yml`/`crops.yml` if relevant.

## Related Pages

* [Roadmap & Known Limitations](roadmap.md)
* [Configuration](../getting-started/configuration.md)
