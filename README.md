# Pokémon Champions Team Builder

A browser-based team builder and damage-calculation prototype for Pokémon Champions VGC Doubles.

## Open the app

- [Launch Pokémon Champions Team Builder](./pokemon-champions.html)

## Features

- Six-Pokémon team builder with moves, abilities, held items, and Stat Point allocation.
- Regulation M-D roster with 292 normal/alternate forms and 88 Mega forms.
- Champions-specific base stats for every roster entry.
- Level-50 damage calculator with weather, terrain, doubles spread modifiers, and HP-dependent move power.
- Mega Evolution support and speed comparisons.
- Team data is stored locally in the browser.

## Data

The bundled roster/stat dataset is version 1.2.0 and targets Regulation M-D Doubles. Base stats, form-specific stats, types, and abilities are sourced from a pinned Pokémon Showdown Champions dataset; roster eligibility is based on the Champions Dex M-D snapshot. The calculator applies Champions Stat Point and Alignment formulas to those base stats.

Move, ability, item, and per-Pokémon learnset catalogs remain separate datasets and may need further M-D-specific updates. See [data/champions/ATTRIBUTION.md](./data/champions/ATTRIBUTION.md) for sources and licensing.

## Status

This is an evolving fan-made prototype. Some battle mechanics and item/ability modifiers are not yet fully implemented. Verify important calculations against the game or a current trusted reference.
