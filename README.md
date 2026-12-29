# Eldforge race odds & reroll probability tables

Eldforge (Roblox) rolls your race from 13 weighted outcomes before you pick a class.
This repo holds the weights and the reroll maths as plain JSON so anyone can check them.

Data checked: 3 December 2026. Sources: Eldforge Trello (Races list), Gamezebo race guide
and the Fandom wiki — all three agree to one decimal and sum to 100%.
Full ledger: https://fayrealm.com/eldforge/races/

## Race roll chances (13 races)

| Race | Rarity | Chance | Odds |
|---|---|---|---|
| Human | Common | 20.6% | 1 in 5 |
| Orc | Common | 13.4% | 1 in 7 |
| Elf | Common | 12.4% | 1 in 8 |
| Goblin | Common | 12.4% | 1 in 8 |
| Zombie | Common | 10.3% | 1 in 10 |
| Undead | Uncommon | 8.2% | 1 in 12 |
| Beastkin | Uncommon | 6.2% | 1 in 16 |
| Slime | Rare | 5.2% | 1 in 19 |
| Fairy | Rare | 4.1% | 1 in 24 |
| Dragonborn | Epic | 3.1% | 1 in 32 |
| Vampire | Epic | 2.1% | 1 in 48 |
| Angel | Legendary | 1.0% | 1 in 100 |
| Demon | Legendary | 1.0% | 1 in 100 |

Bands: Common 69.1% · Uncommon 14.4% · Rare 9.3% · Epic 5.2% · Legendary 2.0%

## Reroll odds

`P(at least one hit in n tries) = 1 - (1 - p)^n` — every reroll is independent, no pity counter.

| Rerolls | 1% (one named Legendary) | 2% (either Legendary) |
|---|---|---|
| 10 | 9.6% | 18.3% |
| 12 | 11.4% | 21.5% |
| 20 | 18.2% | 33.2% |
| 50 | 39.5% | — |
| 69 / 35 | 50% | 50.7% |
| 230 / 114 | 90% | 90.0% |

Free rerolls: 3 per day from the daily bounty (Lion Brando, Hearthvale guild hall).

## Files

- `data/races.json` — 13 race weights and rarity bands
- `data/rerolls.json` — milestones, 50% / 90% marks, formula

## Links

## Eldforge pages

- [All 13 Eldforge race odds](https://fayrealm.com/eldforge/races/)
- [Eldforge reroll calculator](https://fayrealm.com/eldforge/reroll-calculator/)
- [Eldforge codes — dated reports](https://fayrealm.com/eldforge/codes/)

## Eleons pages

Eleons (Roblox) went into beta on 22 December 2026. The Eleon-Pedia has 139 entries and the type chart has 17 types.

- [Eleons Roblox guide](https://fayrealm.com/eleons/)
- [Eleons starters](https://fayrealm.com/eleons/starters/)
- [Eleon-Pedia](https://fayrealm.com/eleons/pedia/)
- [Eleons type chart](https://fayrealm.com/eleons/type-chart/)
- [Eleons codes — reports only](https://fayrealm.com/eleons/codes/)

## License

CC BY 4.0 — reuse with a link back to https://fayrealm.com/
