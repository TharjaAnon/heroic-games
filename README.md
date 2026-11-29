# Heroic Games

A mass-duel and balance simulator for the Heroic Games Fire Emblem Heroes format.

Open it here: [tharjaanon.github.io/heroic-games](https://tharjaanon.github.io/heroic-games/)

It runs entirely in the browser, including offline and on iPhone Safari. Sacred seals are already included in the listed stats and are never added again on top of those numbers. A, B, C, and specials can be edited; skill dropdowns follow Fire Emblem Heroes inheritance rules (Arctic Silver Fox / ASF).

## Balance tools

The **Balance League** tab ranks all 100 units and offers role-aware tools:

- Each unit has a Tank, DPS, or Support role. DPS and Tanks are judged on 1v1 win rate. Supports (staffs and dancers especially) also have a **support score** so Breath of Life, Savage Blow, Close/Distant Guard, Imbue, and dance are not treated as useless just because they do nothing in a raw 1v1. The raw 1v1 win rate stays visible.
- After each league run, **Suggestions** lists unlocked outliers (outside a 38–62% band) with two or three legal kit changes and a predicted impact. Optional sacred-seal ideas are labeled as extras and only apply as temporary modifiers. Winter Manuela is never flagged or auto-changed.
- **Auto-balance** has two modes: *Weapons only* (tier and refine, toward a role-aware 50% target) and *Weapons + skills* (also retunes A/B/C/specials, keeps skill counts even, keeps Iote’s Shield and Wrath rarer, and keeps Breath of Life on staffs). Locked units and Winter Manuela are skipped. The page never overwrites kits just by loading; changes happen when you click. A before/after table follows each run.

Winter Manuela is pre-locked as a favorite. You can unlock the row to edit her by hand; auto-balance and suggestions will still leave her alone.
