# 100 Sleepless Nights: Design

Minecraft Forge 1.7.10 (GTNH ExampleMod starter), mod ID `sleepless100`, LGPL-3.0.
Status: design v2.4, updated 2026-12-12. This replaces the v1.0.0 design; code is rebuilt step by step to match it.

**Scope:** this mod is about difficulty only (mobs, Fridays, grades, rewards). It does not change villages, villagers or golems. Villages become a separate companion mod (section 10) that depends on this one. v1's village changes are removed.

## 1. Goal

Survive 100 nights against a world that gets smarter, not just bigger. Real danger, but fair: the player can always plan and defend. Inspired by the invader zombies of Apocalipsis Minecraft 3 (many armored, armed, sun-immune zombies that can dig), but built around variety, curiosity and a weekly Friday event.

## 2. Principles

- Fair: every threat has a tell (sound, omen, animation) and a counter.
- Vanilla mobs, new behavior: classes are vanilla mobs defined by gear plus AI.
- Overworld only. Twilight Forest and other dimensions untouched.
- Cheap: AI checks run about once per second, with caps. No per-tick scans.
- Everything tunable in `sleepless100.cfg`.

## 3. Progression

| Phase | Days | Effect |
|---|---|---|
| Vanilla | 0-10 | Nothing changes. Friday 1 (day 5) is a small taste only. |
| Tier 1 | 10+ | Suffering starts. Friday 2 (day 12) is the first real party. |
| Tiers 2-5 | 25 / 50 / 75 / 100 | New classes, gear, abilities unlock. |
| Diamond | 100+ | Diamond gear becomes possible (see 8.7). |

Three kinds of change:
1. Constant from day 10: spawn fixes, mobs able to enter houses, better aim.
2. Slow daily creep: health, detection range, numbers.
3. Obvious per tier: new gear, abilities, classes.

## 4. Normal mobs

- Zombies and skeletons burn in sunlight like vanilla unless they wear a helmet. A helmeted zombie is the daytime threat. Zombies are tougher than vanilla.
- Night spawns grow slowly each day and jump a little at each tier.
- Small groups of classes appear on normal nights from tier 2 or 3, not only on Fridays.
- Skeletons aim better and shoot from farther. More charged creepers.
- Enchanted gear can appear from tier 1, rare at first and slowly more common.
- Diamond gear from day 100. Enchanted diamond possible after that.
- Loot: carried gear can drop (rare), on top of normal drops, with a slightly better chance of rare items.
- No mob spawns inside houses (fixes nonsense spawns), but mobs are better at getting in.
- Target priority: player > golem > villager. Villagers are still attacked.
- Zombies and some other mobs can climb ladders.

## 5. Block rule (what mobs may break or pass)

Decided by block material and hardness, never by mod ID, so a house built from another mod's wood is not indestructible.

- Breakable (slowly, time scales with hardness): wood, planks, glass, leaves, dirt, wool and similar materials, from any mod. Doors are breakable (Breachers faster).
- Protected, never broken: blocks with a tile entity (chests, furnaces, machines), beds, crafting stations, spawners, bedrock and anything on the config blacklist.
- Mobs may walk through breakable blocks (digging), but never turn protected blocks into a path.
- Very hard materials (obsidian, strong metals) stay out of reach for normal classes.
- Config: `breakableMaterials`, `protectedBlocks` (blacklist), per-material break time.

## 6. Speed

- Base walk speed stays vanilla.
- Speed comes as a lunge: the mob sees the player within about 12 blocks, growls (the tell), sprints about 3 s, then rests about 8 s.
- Weight: heavy armor is slower, light armor is faster.
- No sprint in water, on ladders or while digging. Badly hurt mobs slow down.
- Lunge strength grows per tier.

## 7. Curiosity (no tracking, no blood)

States:
1. **Idle**: wander.
2. **Curious**: walks to the noise or light spot, not to the player.
3. **Hunting**: saw the player. Groans and pulls a few nearby mobs.

Stimuli:
- Noise: breaking/placing blocks, doors, chests, fighting, sprinting.
- Light seen at night.
- Structures: lights plus doors/glass/planks together.

Strength: a lone torch is a weak pull, a lit base is strong, a lit base with the player near is strongest.

If nothing is found, the mob looks around a few seconds, leaves, and remembers the spot (does not re-check it for a while).

Counterplay: sneaking (quieter), darkness, rain (masks sound), solid walls.

Performance: about one check per second, cap on how many mobs are curious at once.

## 8. Friday Night Party

### 8.1 Point budget

- Every Friday has a total budget that grows each week (example: 100, then about 110). It must be spent to 100%.
- Points buy variables: number of enemy types, which enemies, classes, gear level, spawn rate, group size, total enemy count, tactic (surround, one side, waves, siege).
- Stronger options cost more.
- The game, not the player, randomly splits the budget across the variables. Random themes and mixes; the same theme never twice in a row.
- Gear levels run from none up to diamond enchanted, unlocked by tier and by day 100 for diamond.

### 8.2 Announcement and omens

- Lightning and thunder in the sky, plus an on-screen message in the middle of the screen.
- At dusk a hint about the theme (example: distant bowstrings for skeletons).
- The General is marked at a distance for the first 2 minutes, then the mark fades. It returns during the last 45 seconds before sunrise so he can be hunted down.
- 1.7.10 has no glowing effect, so the mark is made with particles and a HUD marker.

### 8.3 Death and failure

- The party runs from dusk until sunrise and always finishes.
- Dying does not end it. After respawn the player keeps fighting until the sun rises. It cannot be skipped.
- Next week's budget always grows, whatever the result.
- After sunrise the player waits for the next Friday.

### 8.4 The General

- Every Friday has a General. This is a rule. Champions can also appear as mini-bosses, but the main one is always the General.
- Leads the horde. Killing him does not end the night but causes a big loss of strength: less coordinated, weaker enemies.
- At sunrise his work ends: he loses interest and retreats until lost from sight.
- Killing him gives a reward and counts for the grade, but is not easy.
- Look: in 1.7.10 he is a zombie with a distinct blue outfit, a name and the marker. A bigger body (golem size) and a custom skin need a client-side renderer and come later. Illagers do not exist in 1.7.10; an illager-style General is a candidate for the 1.21.1 port.
- Later idea: Shadow of Mordor style memory (he remembers killing the player, returns stronger). Saved per world. Not in the first build.

### 8.5 General ranks

Rank affects strength, loot and the reward multiplier.

| Rank | Color | Reward multiplier |
|---|---|---|
| Normal | Gray | x1.0 |
| Little rare | Green | x1.2 |
| Rare | Blue | x1.5 |
| Epic | Purple | x2.0 |
| Legend | Red | x3.0 |
| Gold | Gold | x5.0 |

Chance of each rank by day (percent, each row sums to 100). Progress moves share from lower ranks to higher ones. Gold never rolls from this table; it is only earned by ascension.

| Days | Gray | Green | Blue | Purple | Red |
|---|---|---|---|---|---|
| 5-24 | 85 | 14 | 1 | 0 | 0 |
| 25-49 | 65 | 28 | 6 | 1 | 0 |
| 50-74 | 40 | 35 | 18 | 6 | 1 |
| 75-99 | 20 | 33 | 28 | 15 | 4 |
| 100+ | 5 | 20 | 30 | 30 | 15 |

Ascension: if the General is not killed, the next Friday's General is one rank higher.
- Gray, Green, Blue: one Friday alive to go up one rank.
- Purple to Red: needs 2 Fridays alive.
- Red to Gold: needs 3 Fridays alive.
- Gold stays Gold and only gets harder (Gold+, Gold++, ...). The reward does not increase, only the difficulty.
- When a General is killed, the next one is rolled from the day table again.

All numbers are tunable in config.

### 8.6 Grade and reward

Title from the outcome:

| Title | Base | Condition |
|---|---|---|
| Perfect | 100% | No deaths, General killed |
| Revenger | 80% | Died, General killed |
| Survivor | 70% | No deaths, General alive |
| Loser | 50% | Died, General alive |

Modifiers on the percentage (tunable):
- Kills: up to +10, scaled to the size of the Friday.
- Every enemy killed (clean sweep): +5 extra.
- Villager lost: -5 each.
- Golem lost: -2 each (a villager matters more than a golem).
- Clamped to 0-100.
- Villager and golem deaths are only counted (read), never changed by this mod.

Reward chest:
- A chest appears in front of the player with a sign showing the title and percentage.
- Loot is bought from a points pool: pool = grade % x General rank multiplier.
- The pool is randomly split across categories: unique gear (random unique enchantments), enchanted books, rare items, potions, materials, valuables.
- Rarer items cost more points, so a better grade and a better General mean more and better loot. Diamonds can appear but have a price, so they are not guaranteed.
- Killing the General adds the General drop (8.8) on top of the chest.

### 8.7 First diamond Friday

The first Friday after day 100 is special: only zombies, all in full diamond.

### 8.8 General drop (points system)

Every rank can drop anything. Items cost points and the rank's pool decides what it can afford, so cheap ranks simply cannot choose expensive items.

| Rank | Drop pool |
|---|---|
| Gray | 40 |
| Green | 70 |
| Blue | 110 |
| Purple | 170 |
| Red | 260 |
| Gold | 400 |

The pool and the chance of expensive items grow with the tier, the grades of previous Fridays and, when the companion mod is present, village reputation. Gold+ does not add to the pool.

| Item | Cost |
|---|---|
| Iron or gold stack, arrows | 5 |
| Obsidian x4, golden carrots x8 | 5-6 |
| Bottles o' Enchanting x8 (on top of normal XP) | 6 |
| Golden apple | 12 |
| Diamonds x3 | 15 |
| Saddle | 15 |
| Enchanted book I-II / III+ / max | 20 / 35 / 50 |
| Enchanted golden apple | 60 |
| Unique gear: Rare / Epic / Legendary | 90 / 150 / 240 |
| God piece | 400 |

What each rank can afford: Gray and Green cannot afford unique gear (Green can afford an enchanted golden apple). Blue can afford one Rare unique, Purple an Epic one, Red a Legendary one, and Gold a god piece. Each draw is weighted, so expensive items are rare even when affordable.

### 8.9 Unique gear and god armor

- Unique gear has a name and special enchantments; higher tiers have more and stronger ones.
- Legendary items may exceed vanilla enchantment caps (example: Sharpness 8). Levels above vanilla are set directly on the item.
- **Good armor** means each piece carries level IV of all these at the same time: Protection, Blast Protection, Fire Protection, Projectile Protection, Unbreaking and Thorns, plus Feather Falling on boots. Normally exclusive enchantments are combined directly on the item.
- **God armor:** only a Gold General can drop it, about 10% per kill, and only one piece at a time. A god piece is good armor plus a special bonus (extra hearts, speed, ...). A god weapon is a separate, equally rare drop.

## 9. Mob classes

Each class costs budget points and unlocks by tier. Each class has its own gear colors or headwear so it can be told apart from a normal mob. A custom texture overlay (client-side renderer) can come in a later step.

| Class | Mob | Role |
|---|---|---|
| Tank | Zombie | Heavy armor, slow, knockback resistant, leads the push. |
| Runner | Zombie | Light armor, strong lunge, low health. |
| Miner / Builder | Zombie | Dig, pillar, bridge. |
| Breacher | Zombie | Breaks doors fast; iron doors at high tiers. |
| Sniper | Skeleton | Slow fire rate, about 32 blocks, accurate, high damage, likes high ground, weak up close. Long bow draw is the tell. |
| Skirmisher | Skeleton | Fast short-range shots, inaccurate, weak; suppression. |
| Sapper | Creeper | Goes for walls, not the player; charged at high tiers. |
| Ambusher | Spider | Waits on roofs/walls, drops on the player. |
| Medic | Witch | Heals and buffs the horde. |
| General | Zombie | Leads big Fridays (see 8.4). |

More classes can be added later.

### 9.1 Class mix and nametags

- On Fridays, when the plan includes a mob type (for example zombies), the game rolls a class for each mob of that type, so one Friday shows a mix of classes, not only plain mobs.
- Each class mob shows its class as a nametag (for example "Tank Zombie") so the player can tell it at a glance.
- Each class has a weight per mob type. Common classes (Tank, Runner) are frequent, uncommon ones (Breacher, Miner/Builder) less so, and special ones are rare.
- The weights of rarer classes grow with the tier, so late Fridays have more variety and more dangerous mixes.
- A class costs budget points (8.1), so the mix is limited by the Friday budget.
- Plain mobs without a class still appear, fewer as the tiers go up.
- Weights are tunable in config.

## 10. Villages (companion mod, NOT part of this mod)

This mod does not touch villages, villagers or golems. This section is the design for a separate companion mod that will depend on this one. This mod only exposes what the companion needs: the Friday result (grade, General killed, deaths) and its own events.

In the companion, villages are tied to the Fridays: saving villagers, improving the village and killing Generals build the player's reputation there. Reputation drives prices, respect, offers and the village economy.

### 10.1 Villagers

- Names and professions are shown (names come from Village Names when installed, see section 11).
- Routine like newer versions: work at the job site, farmers harvest, meeting point, go home. Earlier bedtime at high tiers.
- Can climb ladders.
- In danger: alarm, run to the nearest closed safe shelter, close doors behind them, use buttons, levers, pressure plates, trapdoors and fence gates. Avoid lava, fire, cliffs. Known mechanisms only.
- Villagers flee from zombie villagers and from zombies.

### 10.2 Zombie villagers

- A villager becomes a zombie villager only by being killed by a zombie.
- Zombie villagers do not burn in sunlight and never despawn. They stay a constant danger to their former friends, who run from them.
- Golems hesitate to attack them.
- A zombie villager caged behind iron bars (metal grate) is left alone by golems, so the player can keep it safe until cured.
- Curing works like vanilla (weakness potion plus golden apple) and gives the player a permanent personal discount with that villager.

### 10.3 Reputation

- One reputation score per village (and a personal bonus per cured villager).
- Raised by: surviving a Friday (scaled by the grade), saving villagers, killing the General, killing mobs near the village while a villager witnesses it, helping with favors, trading, repairing golems.
- Lowered by: villagers lost, village blocks destroyed, lost Fridays.
- Effects: prices, how villagers greet and treat the player, which offers and trades are unlocked, and the village economy.
- Starting numbers (all tunable): hero discount up to -20% on all trades in the village, cured-villager discount -15%, total discount capped at -35%.
- `/sleepless village` shows prosperity and the player's reputation.

### 10.4 Professions and tiers

- Five levels per profession: Novice, Apprentice, Journeyman, Expert, Master.
- Each villager gains experience from trades and unlocks better trades per level.
- Modded professions are left alone.

### 10.5 New trading system

Replaces the inconsistent 1.7.10 trading.
- Fixed, readable trade lists per profession and level, defined in a data file so they are easy to tune and other mods can add to them.
- No random trade locking: trades restock every morning.
- Villager name, profession and level are shown. Quick-trade with shift-click.
- Prices follow reputation (10.3).

### 10.6 Favors

- Simple requests from villagers: bring items, clear zombies near the farm, repair a golem.
- Reward: reputation, and sometimes an item.
- Trust per villager grows with completed favors.

### 10.7 Golems

- Guards: patrol the village edge at night, protect villagers first.
- Repair with an iron ingot.
- Losing a golem lowers the grade less than losing a villager.

### 10.8 Village economy

- A prosperity score. It grows with trades, harvests, new villagers and the player's help (building, lighting, killing mobs near the village, repairing golems). It falls with dead villagers, destroyed blocks and lost raids.
- Prosperity pays for more and stronger golems, then upgrades: repairs, lights, fences; walls and lookout posts later.
- Ignored villages keep a small base income (weak, not helpless).

### 10.9 Later version

Villagers building whole new structures.

## 11. Compatibility and versions

### 11.1 Built for several versions

- The rules (budget, grades, ranks, reputation, prosperity, trade tables) are plain Java with no Minecraft imports, in the `core/` layer.
- A thin adapter per Minecraft version connects `core/` to the game. Target now: 1.7.10. Planned next: 1.21.1 (fewer limits), and other relevant versions later.
- Anything that only one version can do lives in its adapter, never in `core/`.

### 11.2 Rules for living with other mods

1. Extend, never replace: we use the vanilla villager and keep our data on it. Other mods keep their own entities, names and jobs.
2. Auto-yield: when another mod handles the same thing (names, professions, trading screen), our version of that feature switches off.
3. Never buff, re-gear or count other mods' bosses and mobs in our caps.
4. Every feature has a config switch.
5. Block rule (section 5) is by material, never by mod ID.

### 11.3 Per mod

Villager rows describe the companion mod. This mod itself only has to avoid breaking these mods.

| Mod | Versions | What we do |
|---|---|---|
| Minecraft Comes Alive (MCA) | 1.7.10 and newer | Its villagers keep their interaction, family and names. We add reputation and Friday rules on top and yield the interaction UI. |
| Village Names | 1.7.10 and newer | We read its names and never generate our own when it is present. Names carry over when a villager is zombified and cured. |
| Helpful Villagers | 1.7.10 | Its working professions and guild halls win. We skip our routine for those villagers; reputation and discounts still apply. |
| Millénaire | 1.7.10 | Its NPCs are untouched. Compatibility not verified yet. |
| Mutant Creatures (1.7.10) / Mutant Beasts (newer) | all | Never buffed or re-geared, not counted in our caps. Optional idea: buyable boss class for Fridays (off by default, undecided). |
| MineColonies | 1.12.2 and newer, not 1.7.10 | Citizens are not villagers, so our villager features skip them. A setting decides how Fridays treat a colony. |
| Twilight Forest | 1.7.10 and newer | Untouched. |
| Village worldgen mods (for example Pinchbus Alive Villages, 1.19 to 1.20 only) | newer | Our rules read villages by structure, so they work on bigger villages. |

## 12. Commands and config

- `/sleepless` commands carry over from v1.
- `sleepless100.cfg`: tier days, budget start and growth, class costs, unlock days, curiosity limits, lunge timings, grade modifiers, rank odds, reward costs, breakable materials and protected blocks.

## 13. Build order (draft, finalized in the build plan)

1. Verify v1 builds and runs in a Prism 1.7.10 Forge instance. Fix what is broken.
2. Remove old rules and village code (no-diamond-before-150, fixed Friday scaling, "never break other mods' blocks", golem and villager tweaks).
3. Normal mob changes, spawn fixes, material block rule.
4. Classes, gear levels and class look (keep rules in `core/`, no Minecraft imports).
5. Point-budget Friday engine with the death rule, announcement, General and ranks.
6. Grade and reward chest.
7. Speed lunge.
8. Curiosity.
9. Polish, balance, release.

Each step is small, tested in game, and committed on its own.

## 14. Open items

- v1 status: release 1.0.0 jar exists on GitHub and the CI build and tests pass. Still untested in game: run it in a Prism 1.7.10 Forge instance.
- Millénaire compatibility check.
- Reward point costs per item and category: set during balancing.
- Exact budget growth curve and class point costs: set during balancing.
- Class look: exact colors and headwear per class.
- Favors: exact list of requests and rewards.
- Villager trade tables: exact trades per profession and level.
- Mutants as buyable Friday bosses: undecided (off by default).
- Which Minecraft versions after 1.7.10 get an adapter first (1.21.1 planned).
