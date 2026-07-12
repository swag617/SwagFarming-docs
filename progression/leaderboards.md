# 📊 Leaderboards

`/farm leaderboard` (aliases `/farm lb`, `/farm top`) opens a live top-10 leaderboard, switchable between five categories:

| Category | Ranks By |
|----------|----------|
| **Farming Level** | Current farming level |
| **Total Harvests** | Total crops harvested |
| **Money Earned** | Total money earned from farming |
| **Amethyst Harvests** | Total Amethyst-quality drops harvested |
| **Crops Discovered** | Number of distinct crops discovered in your codex |

Leaderboard data refreshes on an interval (`leaderboards.update_interval`, default 300 seconds / 5 minutes) via an async database query and is cached in memory between refreshes.

## Known Limitation: Rank Beyond Top 10

The GUI can show your own rank alongside the top 10, but that lookup only searches within the cached top-10 list — if you're ranked 11th or lower, your rank currently won't display (rather than showing your true position).

## Related Pages

* [Crop Codex](crop-codex.md)
* [Achievements](achievements.md)
