# Pokémon Champions data attribution

This application bundles Pokémon Champions Data v1.1.0 from [otterlyclueless/pokemon-champions-data](https://github.com/otterlyclueless/pokemon-champions-data), released under the Creative Commons Attribution 4.0 International (CC BY 4.0) license.

The dataset includes Pokémon roster entries and forms (including Mega Evolutions), base stats, moves, abilities, items, learnsets, and metadata. Source data was imported on 23 December 2026. Please consult the upstream repository for corrections and newer releases.

Attribution: Pokémon Champions Data — github.com/otterlyclueless/pokemon-champions-data (CC BY 4.0).

Pokémon is a trademark of Nintendo, Game Freak, and The Pokémon Company International. This project is unofficial and is not affiliated with or endorsed by those companies.


## Additional manual data corrections

- Metagross and Mega Metagross added to the roster and base-stat dataset (December 23, 2026). Base stats and abilities cross-checked against current Pokémon Champions references. Metagross learnset sourced from [Bulbapedia's Champions learnset](https://bulbapedia.bulbagarden.net/wiki/Metagross_(Pok%C3%A9mon)/Champions_learnset) and cross-checked with the [Serebii Champions Pokédex](https://www.serebii.net/pokedex-champions/metagross/).

## Pokémon base-stat data

Base stats for matched forms are sourced from [Pokémon Database's complete Pokédex](https://pokemondb.net/pokedex/all) and its [official Pokémon data repository](https://github.com/pokemondb/database). The repository's `data/pokemon-forms.yaml` contains the corresponding stat records. Unmatched Champions-only or newly introduced forms retain their prior Champions dataset stats until a direct Pokémon Database page entry can be mapped.
