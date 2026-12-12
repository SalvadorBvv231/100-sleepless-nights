# 100 Sleepless Nights: Design

Minecraft Forge 1.7.10 (GTNH ExampleMod starter), mod ID `sleepless100`, LGPL-3.0.
Status: design v2, written 2026-12-12. This replaces the v1.0.0 design; code is rebuilt step by step to match it.

## 1. Goal

Survive 100 nights against a world that gets smarter, not just bigger. Real danger, but fair: the player can always plan and defend. Inspired by the invader zombies of Apocalipsis Minecraft 3 (many armored, armed, sun-immune zombies that can dig), but built around variety, curiosity and a weekly Friday event.

## 2. Principles

- Fair: every threat has a tell (sound, omen, animation) and a counter.
- Vanilla mobs, new behavior: classes are vanilla mobs defined by gear plus AI, no new models.
- Overworld only. Twilight Forest and other dimensions untouched. Miners never break blocks from other mods.
- Cheap: AI checks run about once per second, with caps. No per-tick scans.
- Everything tunable in `sleepless100.cfg`.

## 3. Progression

| Phase | Days | Effect |
|---|---|---|
| Vanilla | 0-10 | Nothing changes. Friday 1 (day 5) is a small taste only. |
| Tier 1 | 10+ | Suffering starts. Friday 2 (day 12) is the first real party. |
| Tiers 2-5 | 25 / 50 / 75 / 100 | New classes, gear, abilities unlock. |
| Late | 150+ | Diamond gear (also enchanted) becomes possible. |

Three kinds of change:
1. Constant from day 10: spawn fixes, mobs able to enter houses, better aim.
2. Slow daily creep: health, detection range, numbers.
3. Obvious per tier: new gear, abilities, classes.

## 4. Normal mobs

- Zombies do not burn in sunlight but are slow in daylight, so days stay calm. Tougher than vanilla.
- Skeletons aim better and shoot from farther. More charged creepers.
- Diamond gear (also enchanted) allowed from day 150. The old "no diamond ever" rule is gone.
- No mob spawns inside houses (fixes nonsense spawns), but mobs are better at getting in.
- Target priority: player > golem > villager. Villagers are still attacked.

## 5. Speed

- Base walk speed stays vanilla.
- Speed comes as a lunge: the mob sees the player within about 12 blocks, growls (the tell), sprints about 3 s, then rests about 8 s.
- Weight: heavy armor is slower, light armor is faster.
- No sprint in water, on ladders or while digging. Badly hurt mobs slow down.
- Lunge strength grows per tier.

## 6. Curiosity (no tracking, no blood)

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

## 7. Mob classes

Each class costs budget points and unlocks by tier.

| Class | Mob | Role |
|---|---|---|
| Tank | Zombie | Heavy armor, slow, knockback resistant, leads the push. |
| Runner | Zombie | Light armor, strong lunge, low health. |
| Miner / Builder | Zombie | Dig, pillar, bridge (already exist). |
| Breacher | Zombie | Breaks doors fast; iron doors at high tiers. |
| Sniper | Skeleton | Slow fire rate, about 32 blocks, accurate, high damage, likes high ground, weak up close. Long bow draw is the tell. |
| Skirmisher | Skeleton | Fast short-range shots, inaccurate, weak; suppression. |
| Sapper | Creeper | Goes for walls, not the player; charged at high tiers. |
| Ambusher | Spider | Waits on roofs/walls, drops on the player. |
| Medic | Witch | Heals and buffs the horde. |
| General | Zombie | Leads big Fridays. Kill it and the horde breaks and flees. |

More classes can be added later.

## 8. Friday Night Party

### 8.1 Point budget

- Every Friday has a total budget that grows each week (example: 100, then about 110). It must be spent to 100%.
- Points buy variables: number of enemy types, which enemies, classes, gear level, spawn rate (how fast new groups arrive), group size, total enemy count, tactic (surround, one side, waves, siege).
- Stronger options cost more: strong mob, better gear, more types, faster spawning.
- The game randomly splits the budget across the variables, so equal budgets feel different. Random themes and mixes; the same theme never twice in a row.
- Gear levels run from none up to diamond enchanted. Diamond levels unlock after day 150; other things unlock by tier.
- Goal: harder by law, fun, interesting, mysterious, random.

### 8.2 Omens

At dusk the player gets a hint about the theme (example: distant bowstrings for skeletons).

### 8.3 Rewards

Rewards scale with the points spent.

### 8.4 Death and failure (decided)

- The party runs from dusk until sunrise. It always finishes normally.
- Dying does not end it. After respawn the player keeps fighting until the sun rises. The event cannot be skipped.
- Next week's budget always grows. No mercy, no pause, whether the player won, lost or died.
- After sunrise the player waits for the next Friday.

## 9. Villages

### 9.1 Villagers

- Routine like newer versions: work at the job site, farmers harvest, meeting point, go home. Earlier bedtime at high tiers. No trading changes.
- In danger: alarm, run to the nearest closed safe shelter (not specifically the player's house), close doors behind them, use buttons, levers, pressure plates, trapdoors and fence gates. Avoid lava, fire, cliffs.
- Known mechanisms only, no real redstone puzzles.

### 9.2 Golems

- Guards: patrol the village edge at night, protect villagers first.
- Repair with an iron ingot.

### 9.3 Village economy

- A prosperity score. It grows with trades, harvests, new villagers and the player's help (building, lighting, killing mobs near the village, repairing golems). It falls with dead villagers, destroyed blocks and lost raids.
- Prosperity pays for more and stronger golems, then upgrades: repairs, lights, fences; walls and lookout posts later.
- Ignored villages keep a small base income (weak, not helpless).
- `/sleepless village` shows prosperity.

### 9.4 Later version

Villagers building whole new structures.

## 10. Compatibility

- Twilight Forest: untouched.
- Millénaire NPCs: untouched. Compatibility not verified yet.
- Other mods' blocks: miners never break them.

## 11. Commands and config

- `/sleepless` commands carry over from v1 and gain `village`.
- `sleepless100.cfg`: tier days, budget start and growth, class costs, unlock days, curiosity limits, lunge timings.

## 12. Build order (draft, finalized in the build plan)

1. Verify v1 builds and runs in a Prism 1.7.10 Forge instance. Fix what is broken.
2. Remove old rules (no-diamond, fixed Friday scaling).
3. Normal mob changes and spawn fixes.
4. Classes and gear levels.
5. Point-budget Friday engine with the death rule.
6. Speed lunge.
7. Curiosity.
8. Villager routine and shelter.
9. Golem guards and prosperity.
10. Polish, balance, release.

Each step is small, tested in game, and committed on its own.

## 13. Open items

- Verify `sleepless100-1.0.0.jar` exists on the GitHub releases page.
- Millénaire compatibility check.
- Rewards for a player who died during the party (same, reduced, none): undecided.
- Exact budget growth curve and class point costs: set during balancing.
