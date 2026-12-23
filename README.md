# Pokémon Champions Team Builder

A browser-based team builder and damage-calculation prototype for Pokémon Champions VGC Doubles.

## Open the app

- [Launch Pokémon Champions Team Builder](./pokemon-champions.html)

## Features

- Six-Pokémon team builder with moves, abilities, held items, and Stat Point allocation.
- Champions roster and form data loaded from `data/champions/`.
- Level 50 damage calculator with weather, terrain, doubles spread modifiers, and HP-dependent move power.
- Mega Evolution support and speed comparisons.
- Team data is stored locally in the browser.

## Data

The bundled Champions dataset currently identifies itself as version 1.1.0 (16 April 2026). It predates the Regulation M-D roster update from 2 December 2026, so the roster, learnsets, moves, abilities, and items need an update before the app can be considered current.

Original data attribution and licensing: see [data/champions/ATTRIBUTION.md](./data/champions/ATTRIBUTION.md).

## Status

This is an evolving fan-made prototype. Some battle mechanics and item/ability modifiers are not yet fully implemented. Verify important calculations against the game or a current trusted reference.
