# 💦 Sprinklers

Sprinklers automate watering for a whole area, using an existing vanilla block as the placed fixture rather than a custom entity.

## Tiers

| Tier | Block | Radius | Water Capacity | Consumption / Tick |
|------|-------|--------|-----------------|---------------------|
| Tier 1 | Composter | 3 blocks | 1,000 | 1 |
| Tier 2 | Brewing Stand | 5 blocks | 5,000 | 2 |
| Tier 3 | Beacon | 7 blocks | 10,000 | 3 |

Placing one of these blocks registers it as a sprinkler at that location; breaking it removes the sprinkler (the water-level information is only reported in chat, the item itself isn't specially returned).

## How It Works

Every second (`tick_rate: 20`, ticks in ticks not seconds despite the name — effectively once per second), each sprinkler checks its own configured tick rate, consumes water from its finite tank, and waters every planted crop within its radius using the exact same mechanism as a manual watering-can use.

> **No in-game refill exists yet.** Once a sprinkler's water capacity is depleted, it deactivates permanently (`active: false`). The only way to bring it back is to break and re-place the block — there's no refill item, GUI, or command. A `sprinkler_refilled` message key exists in `messages.yml` but nothing in the code ever sends it, which is a good sign this is planned but not yet built.

## Related Pages

* [Watering & Fertilizer](watering-and-fertilizer.md)
* [Greenhouses](greenhouses.md)
* [Roadmap & Known Limitations](../troubleshooting/roadmap.md)
