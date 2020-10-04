## Table of Contents
- [Overview](#overview)
- [Sources](#sources)
- [Specific Bonuses](#specific-bonuses)
- [Progress](#progress)

## Overview
Attributes are compound stats added by this mod. Each attribute applies different bonuses including some that are not normally available. Some classes and abilities scale based on attributes.

## Sources
Attribute values are the sum of:
1. allocated points
1. per-level bonuses from classes
1. mastery bonuses (see [Classes](./Classes#Mastery))
1. any temporary buffs

## Specific Bonuses
The current attributes are:
**Power** increases all damage dealt
**Vitality** increases life and defense
**Spirit** increases mana (which indirectly increases mana regen)
**Precision** increases critical chance with *all* damage types (including types that cannot normally crit)
**Agility** improves mobility and adds dodge chance
**Dexterity** improves the use-speed of all items and weapons

There are some special cases such as:
* Minion classes gain minion slots based on **Spirit**
* Support classes gain healing instead of damage from **Power** if they are the primary class

## Progress
- [ ] class bonuses
- [ ] allocation system
- [ ] syncing
- [ ] apply bonuses
- [ ] reimplement custom crit
- [ ] reimplement custom use-time bonus
- [ ] reimplement class-specific changes
- [ ] prevent resetting points during combat