# 100 Sleepless Nights: Design

Minecraft Forge 1.7.10 (GTNH ExampleMod starter), mod ID `sleepless100`, LGPL-3.0.
Status: design v2.1, updated 2026-12-12. This replaces the v1.0.0 design; code is rebuilt step by step to match it.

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

- Zombies do not burn in sunlight but are slow in daylight, so days stay calm. Tougher than vanilla.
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

- Leads the horde. Killing him does not end the night but causes a big loss of strength: less coordinated, weaker enemies.
- At sunrise his work ends: he loses interest and retreats until lost from sight.
- Killing him gives a reward and counts for the grade, but is not easy.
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

Red is the top rank for now; a gold rank is a possible later addition after balancing.

Chance of each rank by day (percent, each row sums to 100). Progress moves share from lower ranks to higher ones:

| Days | Gray | Green | Blue | Purple | Red |
|---|---|---|---|---|---|
| 5-24 | 85 | 14 | 1 | 0 | 0 |
| 25-49 | 65 | 28 | 6 | 1 | 0 |
| 50-74 | 40 | 35 | 18 | 6 | 1 |
| 75-99 | 20 | 33 | 28 | 15 | 4 |
| 100+ | 5 | 20 | 30 | 30 | 15 |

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

Reward chest:
- A chest appears in front of the player with a sign showing the title and percentage.
- Loot is bought from a points pool: pool = grade % x General rank multiplier.
- The pool is randomly split across categories: unique gear (random unique enchantments), enchanted books, rare items, potions, materials, valuables.
- Rarer items cost more points, so a better grade and a better General mean more and better loot. Diamonds can appear but have a price, so they are not guaranteed.

### 8.7 First diamond Friday

The first Friday after day 100 is special: only zombies, all in full diamond.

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

## 10. Villages

### 10.1 Villagers

- Routine like newer versions: work at the job site, farmers harvest, meeting point, go home. Earlier bedtime at high tiers.
- Can climb ladders.
- In danger: alarm, run to the nearest closed safe shelter, close doors behind them, use buttons, levers, pressure plates, trapdoors and fence gates. Avoid lava, fire, cliffs. Known mechanisms only.
- Later (big feature): profession tiers (Novice to Master) like newer versions, discounts for curing a zombie villager, a "hero" discount for surviving Fridays, easier trading interaction.

### 10.2 Golems

- Guards: patrol the village edge at night, protect villagers first.
- Repair with an iron ingot.

### 10.3 Village economy

- A prosperity score. It grows with trades, harvests, new villagers and the player's help (building, lighting, killing mobs near the village, repairing golems). It falls with dead villagers, destroyed blocks and lost raids.
- Prosperity pays for more and stronger golems, then upgrades: repairs, lights, fences; walls and lookout posts later.
- Ignored villages keep a small base income (weak, not helpless).
- `/sleepless village` shows prosperity.

### 10.4 Later version

Villagers building whole new structures.

## 11. Compatibility

- Twilight Forest: untouched.
- Millénaire NPCs: untouched. Compatibility not verified yet.
- Other mods' blocks: handled by the material rule in section 5.

## 12. Commands and config

- `/sleepless` commands carry over from v1 and gain `village`.
- `sleepless100.cfg`: tier days, budget start and growth, class costs, unlock days, curiosity limits, lunge timings, grade modifiers, rank odds, reward costs, breakable materials and protected blocks.

## 13. Build order (draft, finalized in the build plan)

1. Verify v1 builds and runs in a Prism 1.7.10 Forge instance. Fix what is broken.
2. Remove old rules (no-diamond-before-150, fixed Friday scaling, "never break other mods' blocks").
3. Normal mob changes, spawn fixes, material block rule.
4. Classes, gear levels and class look.
5. Point-budget Friday engine with the death rule, announcement, General and ranks.
6. Grade and reward chest.
7. Speed lunge.
8. Curiosity.
9. Villager routine and shelter.
10. Golem guards and prosperity.
11. Polish, balance, release.

Each step is small, tested in game, and committed on its own.

## 14. Open items

- Verify `sleepless100-1.0.0.jar` exists on the GitHub releases page.
- Millénaire compatibility check.
- Reward point costs per item and category: set during balancing.
- Exact budget growth curve and class point costs: set during balancing.
- Class look: exact colors and headwear per class.
- Villager tiers, discounts and trading changes: design later.
