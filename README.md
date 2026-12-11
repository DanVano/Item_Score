# Item Score

A World of Warcraft 1.12 addon that adds an item score for each class and spec to item tooltips, so
you can tell at a glance whether a piece of gear is an upgrade. Scores come from per-spec stat
weights, including stats that stop being worth much once you hit a cap.

**Type:** Personal project · **Status:** Complete for its scope

## Key features

- **Scores on every tooltip,** coloured by class, for the specs of 9 classes (for example Druid
  Tree, Cat and Bear, or Warrior Prot, Arms and Fury).
- **Per-spec stat weights** kept in their own data file, separate from the logic.
- **Capped stats.** A stat like hit rating is worth less once your current gear reaches the cap, so
  the score reflects what the item actually adds for you.
- **Combined scores** where a spec cares about two roles, like Bear tanking plus damage.

## Engineering highlights

- **Data-driven.** All weights and caps live in `ItemScoreWeights.lua`, so tuning a spec never
  touches the scoring code.
- **Gear-aware math.** Capped-stat scoring compares against the player's current gear totals
  instead of using one flat weight.
- **Small and focused.** About 375 lines of Lua hooked into the game's tooltip API.

## Tech stack

Lua, World of Warcraft 1.12 addon API, BonusScanner addon API

## Core competencies

Lua, game addon development, event-driven programming, data-driven design, UI tooltips

## Install

Copy the folder into `Interface\AddOns\ItemScore` in a 1.12 client. It needs the BonusScanner addon
installed as well.
