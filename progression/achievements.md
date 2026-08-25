# 🏆 Achievements

`/farm achievements` opens a paginated list of achievements, each showing your live progress toward completion.

## What's Tracked

The shipped `achievements.yml` defines **20 achievements** across these categories:

* Harvest count milestones (novice/seasoned/master farmer)
* Plant count milestones
* Watering count milestones
* Quality-tier harvest counts (Silver, Gold, Amethyst harvests)
* Crop discovery milestones (first discovery, common/rare/legendary collector)
* Greenhouse ownership (build one, own all 3 tiers)
* Minion ownership (spawn one, run 10 active at once)
* Money earned milestones
* Farming level milestones (10, 50, 100)

Progress is recalculated live whenever a relevant action happens — watering, harvesting, leveling up, building a greenhouse, or placing a minion. Completing an achievement grants its configured rewards (money, XP, skill points, and/or a physical item) once, and — if `achievements.announce_completion: true` (the default) — broadcasts the completion server-wide.

## Item Rewards

`achievements.yml` supports an optional `rewards.item` field (format `MATERIAL` or `MATERIAL:AMOUNT`, e.g. `DIAMOND:5`) for granting a physical item on completion, in addition to money/XP/skill points. It's genuinely delivered to the player's inventory (overflow drops on the ground if their inventory is full). None of the 20 default achievements configure an item reward, but a custom one added to `achievements.yml` will work.

## Related Pages

* [Crop Codex](crop-codex.md)
* [Leveling & Skills](leveling-and-skills.md)
* [Leaderboards](leaderboards.md)
