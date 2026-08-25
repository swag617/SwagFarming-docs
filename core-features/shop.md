# 🛒 Shop

The crop shop (`/farm shop`) lets you buy seeds and sell harvested crops, all through **Vault economy** — there is no separate internal currency.

> If Vault or an economy plugin isn't installed, buying treats "has funds" as always true (effectively free), and selling has nowhere to deposit money, so it will not pay out.

## Buying Seeds

Seeds are level-gated (`unlock.farming_level` on the crop) and priced by rarity tier:

| Rarity | Seed Price |
|--------|-----------|
| Common | $10 |
| Uncommon | $25 |
| Rare | $75 |
| Epic | $200 |
| Legendary | $500 |
| Mythical | $2,000 |

## Selling Crops

Selling scans your full inventory for anything matching a known crop drop, and sells all matching stacks at once. The price per item is:

```
sell_values.<QUALITY> (from crops.yml)
  × shop.quality_multipliers.<QUALITY>
  × Master Merchant skill bonus
  × bulk-stack bonus
```

Quality multipliers: Regular ×1.0, Silver ×1.5, Gold ×2.0, Amethyst ×3.0.

Bulk bonus (`shop.bulk_bonuses`): +5% per full stack sold at once, capped at +50%.

Quality is detected by matching a substring in the item's display name (e.g. "Amethyst", "Gold", "Silver") — this works reliably for items the plugin itself generates, but a renamed or third-party item containing one of those words could be mispriced.

Sell price also factors in a small permanent bonus from [crop prestige](../progression/leveling-and-skills.md#prestige) (`+2%` per prestige level by default), on top of the Master Merchant skill bonus.

## Auto-Sell

`AutoSellManager` deposits a harvested drop's sell value directly via Vault instead of putting it in your inventory — but as of this build, it's **only reachable one way**: list an **ExecutableItems** item's ID under `shop.autosell.executableitems_ids` in `config.yml`, then harvest crops while holding a tool built from that EI item. There's also a native `autosell_enabled` PDC flag on items that `AutoSellManager` also honors, but nothing in the plugin currently grants that flag onto any tool — it exists purely so a future enchantment/recipe/shop-purchase flow can flip it on without further wiring. See [Configuration](../getting-started/configuration.md#shop) for the exact setup steps.

## Related Pages

* [Crop Quality & Rarity](quality-and-rarity.md)
* [Leveling & Skills](../progression/leveling-and-skills.md)
