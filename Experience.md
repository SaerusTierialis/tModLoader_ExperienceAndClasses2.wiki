## Table of Contents
  * [Types of XP and Levels](#types-of-xp-and-levels)
  * [Sources of XP](#sources-of-xp)
    + [Monsters](#monsters)
    + [Fishing](#fishing)
    + [Chopping Trees](#chopping-trees)
    + [Mining Ore / Smashing Valuables](#mining-ore---smashing-valuables)
  * [Multiplayer](#multiplayer)
  * [Modifiers to XP](#modifiers-to-xp)
    + [Consumables](#consumables)
    + [Global Multiplier](#global-multiplier)
    + [Catch-Up System (multiplayer)](#catch-up-system--multiplayer-)
- [Progress](#progress)

## Types of XP and Levels
Whenever you are awarded XP, you gain equal amounts of **character XP** and **class XP**. Character levels unlock additional attribute points to allocate. Class XP is earned for the current active class. Class levels unlock features of the class and scale those features.

## Sources of XP
Combat is the primary source of experience, but there are also several non-combat sources. These non-combat sources grant less experience, but scale with character level to remain somewhat relevant.

### Monsters
Defeating monsters is the main source of XP. The value of a monster is determined by its life, damage, and defense. Some monsters, such as those spawned by statues, do not award XP. Monsters with extreme defense (e.g., certain segments of crawltipedes) use an alternative value calculation to keep their value reasonable. The value calculation is performed before any modifiers to monster stats (e.g., expert mode).

To improve performance, monster value uses a lookup system. In the event that a change is made during gameplay that affects monster value, the system can take up to a minute to update. In the meantime, the prior values would be used.

### Fishing
Successfully catching anything awards XP based on the fish/item's rarity.

### Chopping Trees
When a tree is chopped, each segment has a chance to award a small amount of XP.

### Mining Ore / Smashing Valuables
Mining ores and smashing valuables (e.g., pots) awards an amount of XP based on the tool power requirement of the tile. There is a system in place to prevent awarding XP from tiles that have been placed back down. **Due to a tricky bug/limitation, this source of experience may need to be removed.**

## Multiplayer
When playing in multiplayer, all XP rewards are shared. Experience awards are divided by the number of eligible players, but there is a small bonus applied for each player after the first. Final values are rounded up. This system is intended to keep players from falling behind (e.g., when one player is spending time building or organizing).

## Modifiers to XP

### Consumables
Food buffs will provide a small bonus to experience gain. There will also be at least one craftable potion that provides a larger bonus.

### Global Multiplier
There is a setting in the server-side ModConfig that acts as a global multiplier for all XP rewards.

### Catch-Up System (multiplayer)
There is a setting in the server-side ModConfig that toggles catch-up mode. When enabled, low level players receive bonus XP while playing with high level players.

# Progress
- [x] system for tracking xp / levels
- [x] global multiplier
- [x] multiplayer modifier
- [x] catch-up system
- [x] save/load
- [x] grant character xp
- [ ] grant class xp (active class only)
- [x] monster rewards
- [x] fishing rewards
- [ ] tree chopping rewards
- [ ] mining / smashing rewards
- [ ] prevent duplicate rewards when replacing tiles
- [ ] resolve mining xp bug (grants massive xp in certain circumstances)
- [ ] console commands
- [ ] food bonus
- [ ] add xp rate potions
- [ ] scale non-combat xp based on character level to keep it relevant