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

Progress is recalculated live whenever a relevant action happens — watering, harvesting, leveling up, building a greenhouse, or placing a minion. Completing an achievement grants its configured rewards (money, XP, and/or skill points) once, and — if `achievements.announce_completion: true` (the default) — broadcasts the completion server-wide.

## Known Limitation: Item Rewards Don't Work

`achievements.yml` supports a `rewards.item` field for granting a physical item on completion, and the achievement model parses it correctly. However, **the reward-granting code never actually gives out the item** — only money, XP, and skill-point rewards are applied. None of the 20 default achievements configure an item reward, so this doesn't currently affect the shipped experience, but it's worth knowing if you add a custom achievement with an item reward — it won't be delivered.

## Related Pages

* [Crop Codex](crop-codex.md)
* [Leveling & Skills](leveling-and-skills.md)
* [Leaderboards](leaderboards.md)
