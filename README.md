# data/ — canonical seed data (v0.2)

These JSON files are the source of truth for numbers. Game code should load them directly; docs describe them.

| File | Contents |
|---|---|
| `items.json` | 19 item types: rarity, size, category, `baseValue`, condition/cleanliness ranges, allowed routes, fault table (probability, repair part and quantity), part yields with chances, scrap yields, fasteners and tool, hazards, collector interest, notes |
| `parts.json` | Reusable parts (sell and shop-buy prices), materials (sell per unit), special waste (specialist payouts) |
| `upgrades.json` | 12 upgrades: cost, prerequisites, the new *choice* each unlocks, effect, milestone |
| `heaps.json` | 3 heaps: item count, layers, spawn weights, tutorial guarantees |

Rules: prices are fictional bolts; shop buy ≥ 2× sell; fault probabilities per item sum to 1; hazard items have no sell/dismantle route.
Validate and balance-check after **every** edit: `python3 tools/economy_check.py --strict` (needs Python 3 only, no packages).
