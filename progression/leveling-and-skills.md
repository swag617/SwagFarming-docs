# 🌳 Leveling & Skills

## Farming Level & XP

Every player has a farming level (max 100 by default) and an XP total, tracked in `PlayerData`/`player_farming_data`. The XP required for a given level follows:

```
xpRequiredForLevel(level) = base_xp × (level - 1) ^ curve_exponent
```

With defaults `base_xp: 100` and `curve_exponent: 1.5`. Leveling up grants skill points (`skill_points_per_level`, default 1) and chat feedback, and re-checks your achievement progress.

### Leveling Mode

`farming.progression.jobs_mode` controls where your farming XP actually goes:

* **`standalone`** (default) — SwagFarming's own internal level/XP system.
* **`swagjobs`** — all farming XP is forwarded to SwagJobs' FARMER job instead; SwagFarming's own level doesn't advance from this XP (though `totalXp` is still tracked for stats).
* **`fleajobs`** — same idea, forwarded to FleaJobs instead. This mode isn't mentioned in `config.yml`'s own comments and is intended for specific servers rather than general public use — mentioned here for completeness.

## Skills

`/farm skills` opens the Skill Tree, where skill points + Vault money purchase permanent upgrades across 6 independent skills. Each skill has its own max level and per-level cost:

| Skill | Max Level | Effect |
|-------|-----------|--------|
| **Green Thumb** | 5 | Adds a quality boost to harvest rolls (up to +0.25 at level 5) |
| **Botanist** | 5 | Increases crop growth speed (up to +25% at level 5) |
| **Efficient Farmer** | 5 | Increases harvest drop amounts (up to +50% at level 5) |
| **Master Merchant** | 5 | Increases crop sell price (up to +25% at level 5) |
| **XP Farmer** | 5 | Increases all farming XP gained (up to +50% at level 5) |
| **Water Conservation** | 3 | Extends how long crops stay watered (up to +100% at level 3) |

### Default Costs (Green Thumb / Botanist / Efficient Farmer / Master Merchant / XP Farmer — all identical)

| Level | Skill Points | Money |
|-------|--------------|-------|
| 1 | 1 | $1,000 |
| 2 | 1 | $2,500 |
| 3 | 2 | $5,000 |
| 4 | 2 | $10,000 |
| 5 | 3 | $25,000 |

### Water Conservation Costs

| Level | Skill Points | Money |
|-------|--------------|-------|
| 1 | 1 | $1,000 |
| 2 | 2 | $5,000 |
| 3 | 3 | $15,000 |

Skill levels genuinely affect gameplay math throughout the plugin — growth speed, harvest quality/quantity, sell price, XP, and watered duration all read your current skill levels directly.

## Prestige

Once a player has **maxed every one of the 6 skills above** and reached **100% crop codex completion**, `/farm prestige` becomes available. Prestiging:

* Increments the player's prestige level (up to `prestige.max_prestige`, default 10).
* Grants a small permanent bonus per level, config-driven (`prestige.bonus_per_level` / `prestige.quality_bonus_per_level`, both 0.02 by default):
  * **+2% growth speed** on every crop you plant.
  * **+2% sell price** on every crop you sell (manual sale or auto-sell).
  * **+0.02 additive quality boost** on every harvest roll (stacks with Green Thumb, fertilizer, and greenhouse quality bonuses).
* Optionally announces the prestige to Discord — see [Configuration](../getting-started/configuration.md#discord) — if the separate DiscordUtils plugin is installed and configured with a matching webhook.

Prestige does **not** reset your level, XP, skills, or codex progress — it's a pure permanent bonus layered on top, not a "reset for a multiplier" prestige system.

## Related Pages

* [Crop Quality & Rarity](../core-features/quality-and-rarity.md)
* [Watering & Fertilizer](../core-features/watering-and-fertilizer.md)
* [Shop](../core-features/shop.md)
