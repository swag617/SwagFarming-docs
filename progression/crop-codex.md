# 📖 Crop Codex

`/farm codex` opens a discovery-based collection tracker for every crop in `crops.yml`.

For each crop, the codex tracks:

* Whether you've discovered it (harvested it at least once).
* The date/time of your first harvest.
* Total times harvested.
* The best quality tier you've ever pulled from it.
* Total XP and total money earned from that specific crop.
* A per-quality-tier harvest count (Regular/Silver/Gold/Amethyst).

Undiscovered crops show as locked entries in the GUI. Discovering a brand-new crop for the first time grants a bonus (`farming.xp_sources.discover_new_crop`, default 50 XP).

The codex is purely a tracking/collection feature — it doesn't grant gameplay bonuses on its own, though several [Achievements](achievements.md) require discovering a certain number of crops or reaching certain quality milestones.

## Related Pages

* [Crop Quality & Rarity](../core-features/quality-and-rarity.md)
* [Achievements](achievements.md)
