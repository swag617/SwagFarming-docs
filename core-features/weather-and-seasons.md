# 🌦️ Weather & Seasons

SwagFarming reacts to real weather and (optionally) seasons via `WeatherManager`, which subscribes to a companion plugin — **SwagWeather** — over SwagAPI's cross-plugin event bus. This is a genuine, wired-up system, not a stub.

> **This replaces the old `seasons` config block.** Earlier builds shipped a dead `seasons` stub (`internal_config` / `current_season`) with no code behind it. That block is gone — weather and seasons are now driven entirely by the `weather:` section in `config.yml` and the SwagWeather plugin.

## How It Connects

`WeatherManager` looks for SwagAPI's `IEventBusService` on startup:

* **If SwagAPI + SwagWeather are installed** — it subscribes to two channels SwagWeather publishes: `weather` (per-world rain intensity: `CLEAR`/`LIGHT_RAIN`/`RAIN`/`HEAVY_RAIN`/`THUNDERSTORM`) and `season` (per-world `SPRING`/`SUMMER`/`FALL`/`WINTER`). Both plugins are built against this exact contract with no compile-time dependency on each other.
* **If SwagAPI/SwagWeather are absent** — weather falls back to vanilla `World#isThundering()`/`hasStorm()` (mapped to `THUNDERSTORM`/`RAIN`), and seasons are simply inactive — there's no vanilla concept of a season to fall back to, so season effects never apply.

`SwagAPI` is a **hard dependency** (`depend: [SwagAPI]` in `plugin.yml`) — the plugin won't start without it. SwagWeather itself is optional; without it you still get the vanilla weather fallback, just no seasons.

## Weather Effects

While it's genuinely raining/storming in a crop's world (and the crop isn't inside a greenhouse with `ignore_weather: true`), outdoor crops get a passive growth-speed multiplier that stacks with watering cans/sprinklers/fertilizer:

| Intensity | Growth Multiplier |
|-----------|--------------------|
| Light Rain | ×1.15 |
| Rain | ×1.30 |
| Heavy Rain | ×1.45 |
| Thunderstorm | ×1.60 |

During a `THUNDERSTORM`, there's also a small per-growth-tick chance (`weather.storm_charged_chance_per_tick`, default 2%) of a permanent **"storm-charged" quality upgrade** on the crop — the same `PlantedCrop#addQualityModifier` mechanism fertilizer's quality bonus uses, worth `weather.storm_charged_quality_bonus` (default +0.10) once triggered.

## Season Effects

Only active when SwagWeather actually supplies a season for the crop's world. Each crop in `crops.yml` can declare a `seasons:` list (e.g. Golden Wheat grows in Spring/Summer/Fall; Ice Berry in Fall/Winter) — crops with no `seasons:` list are **season-agnostic** and unaffected either way.

* Growing a crop **during one of its listed seasons** applies `weather.season_match_multiplier` (default ×1.0 — no bonus, just avoids the penalty).
* Growing it **outside** its listed seasons applies `weather.season_mismatch_multiplier` (default ×0.5 — a real growth penalty).

## Greenhouse Suppression

Each greenhouse tier's config now has three bypass flags: `ignore_biome`, `ignore_season`, and `ignore_weather`. As of this build:

* `ignore_weather` and `ignore_season` **are wired up** — a greenhouse configured with either flag genuinely suppresses the corresponding WeatherManager effect (passive rain growth/storm-charged rolls, or season mismatch penalty) for crops inside it.
* `ignore_biome` is **not yet wired up** — see [Greenhouses](greenhouses.md#known-limitation-biome-bypass-doesnt-work-yet) for the biome-specific caveat, which is still open.

## Related Pages

* [Planting & Growth](planting-and-growth.md)
* [Greenhouses](greenhouses.md)
* [Configuration](../getting-started/configuration.md)
