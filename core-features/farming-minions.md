# 🤖 Farming Minions

Farming minions are automated ArmorStand entities that harvest mature crops within a radius on your behalf.

## Tiers

| Tier | Harvest Radius | Harvest Interval | Storage Slots | Max Per Player | Cost | Unlock Level |
|------|------------------|--------------------|-----------------|------------------|------|---------------|
| Tier 1 — Basic | 3 blocks | 300s (5 min) | 27 | 2 | $10,000 | 20 |
| Tier 2 — Advanced | 5 blocks | 180s (3 min) | 54 | 5 | $50,000 | 40 |
| Tier 3 — Master | 7 blocks | 60s (1 min) | 54 | 10 | $250,000 | 60 |

A global cap of 20 minions per player applies across all tiers combined (`minions.max_per_player_global`).

## What Minions Actually Do

On each tier's harvest interval, a minion scans for mature crops within its radius and harvests them automatically, placing drops into its internal storage. If the crop's `auto_replant` is enabled (true by default for all tiers), the crop resets to stage 0 to regrow rather than being removed.

Manage minions via `/farm minions`: activate/pause, withdraw all stored items, or remove a minion (returning its purchase cost's worth of items, if any, to your inventory).

## Known Limitations

* **Minion harvests are simplified compared to manual harvesting.** A minion always harvests only the *first* configured drop entry for a crop — it ignores rare drops, drop quantity ranges, and quality rolls. It also doesn't grant money, XP, codex updates, or trigger achievement checks the way a manual harvest does. Minions are a convenience for bulk collection, not a 1:1 replacement for harvesting yourself.
* **`auto_fertilize` and `auto_water` don't do anything yet.** Tiers 2 and 3 define these flags (with a `fertilizer_chance`) in `config.yml`, implying minions should periodically fertilize or water crops in their radius — but no code currently reads or acts on these settings. Minions only harvest; they never fertilize or water.

Minion storage **is** persisted to the database (`farming_minions.storage_contents`) and restored on the next startup, so items sitting in a minion's storage survive a server restart — this used to not be the case in earlier builds, but it's fixed now.

## Related Pages

* [Greenhouses](greenhouses.md)
* [Planting & Growth](planting-and-growth.md)
* [Roadmap & Known Limitations](../troubleshooting/roadmap.md)
