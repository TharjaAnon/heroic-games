# Heroic Games

A mass-duel, build-sheet and balance simulator for the Heroic Games Fire Emblem Heroes format.

Open it here: [tharjaanon.github.io/heroic-games](https://tharjaanon.github.io/heroic-games/)

It runs entirely in the browser, including offline and on iPhone Safari. Sacred seals are already included in the listed stats and are never added again on top of those numbers. Skill dropdowns follow Fire Emblem Heroes inheritance rules (Arctic Silver Fox / ASF). Kits, locks and Build Sheet progress are saved in the browser.

## Build Sheet

The first tab has one card per unit with exactly what to enter in the FEH app: weapon (tier + refine), special, A, B, C and an optional seal idea (labeled as an extra). Tick **Done in FEH**, set a status (Locked / Needs testing / Draft), filter and search, and use **Copy** or **Plain text view** for a text version. A progress bar shows how many builds are done.

## House rules

- **No Stance skills.** Fierce, Darting, Steady and Warding Stance are out of the pool. Old kits with a Stance are migrated to a legal A on load, keeping A counts even.
- **C is fixed by range.** Range-1 units (sword, lance, axe, beast, dragon) have Close Guard; ranged units (bow, dagger, tomes, staff) have Distant Guard. No other C skill is used.

## Randomizer

**Randomize builds** re-rolls A, B and (optionally) specials for unlocked units. Every pick is ASF-legal, and within each slot skills are spread as evenly as legality allows, counting what locked units hold. Iote's Shield and Wrath stay at or under 4. Staffs keep Imbue and, by default, Wrathful Staff. A per-skill count table appears after each roll. A seed makes rolls reproducible; Reroll picks a new seed; Undo restores the previous kits. Nothing is randomized on page load.

**Locks:** the unit lock keeps a whole kit; the small locks next to A, B or Special keep just that slot. Winter Manuela is always protected.

## Balance tools

The **Balance League** tab ranks all 100 units with role-aware tools: a support score for staffs and dancers (credits dance, Close/Distant Guard, staff heals and Imbue), suggestions for unlocked outliers, and auto-balance in *Weapons only* or *Weapons + skills* mode (C stays fixed). Locked units and Winter Manuela are skipped. A before/after table follows each run.
