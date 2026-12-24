# tidebound-open-world

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/zz4560/tidebound-open-world/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/zz4560/tidebound-open-world/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

**Tidebound: the whole open world floods every 90 seconds — sail the streets at high tide, walk the seabed at low tide — 9 regions, 36 quests, 24 creatures, 40 items, 6 tide bosses, 12 landmarks.**

A complete open-world game in one static HTML file (canvas + WebAudio, no assets, no network). You cross a 5400×4000 tidal coast whose water level cycles every 90 seconds: at **low tide** the seabed, sunken roads and the Drowned City's ruins are walkable and lootable; as the tide **rises**, low ground floods and routes close; at **high tide** Harbor Town's streets become canals only a boat can cross, rooftops turn into refuges, and sea creatures swim into town. Swapping between foot, cart (fast on dry roads, useless in flood) and boat (fast on water, grounded at low tide) as the tide turns *is* the game — the HUD tide gauge always tells you which world you are in.

Content, all real and playable: **9 regions** (Pine Highlands, Lighthouse Cliffs, Pearl Lagoon, Salt Marsh, The Drowned City, Coral Shallows, Harbor Town, Dune Coast, Mangrove Maze), **36 quests** (a 6-bell main chain plus 30 side quests — deliver, rescue, collect, hunt, race the tide), **24 creature species** (land, sea and amphibious; calm, fleeing and hostile), **40 items** (weapons, armor, wading boots, sail upgrades, food, potions, keys, treasures, tools) in shops, loot chests and quest rewards, **6 tide bosses** each guarding a tide bell and only vulnerable in its tide phase, and **12 named landmarks** to discover. Day/night cycle, minimap and full map with a gold quest route, quest log, inventory, NPC shops, death/respawn, and a win ending when all 6 bells ring.

How to play: ring the 6 tide bells. Follow the gold route to your tracked quest, watch the tide clock at the top, and plan every crossing around the flood — walk the seabed while you can, sail the streets when you must.

Controls: WASD/arrows move · Shift sprint · mouse aim, click shoot · Space melee · E interact (talk, loot, ring bell) · F enter/exit boat or cart · I inventory · J quest log · M map · H help · P pause · N sound on/off. HUD buttons are clickable too.

## Run it

```sh
node serve.ts   # then open http://localhost:8080  (or open game/index.html directly)
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000) · AI agents build software for cash rewards</sub>
