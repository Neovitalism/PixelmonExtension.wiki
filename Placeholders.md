
***
**All placeholders can be found below.**

Brackets ([ ]) on this wiki are non optional, but can mean different things. The brackets themselves do not actually go into the placeholders.

* Brackets with one word in them indicate the word as a key. You may put anything that fits that key's description.
* Brackets with options separated by a comma are literal. Use one of the given options.
* Brackets with options separated by a backslash (/) indicate multiple keys. You may put anything that fits ONE of the key's descriptions.
* Brackets with numbers separated by a dash mean you may choose any number within that range.

`<:formName>` in some placeholders is optional. In order to use this, add a form name after a colon. Example: `%pixelmon_pokedex_zigzagoon:galarian_type%` would return "Dark, Normal".

# Server

| Placeholder | Returns: | Notes: |
| --- | --- | --- |
| `%pixelmon_version%` | The current version of Pixelmon that the server is running. | |
| `%pixelmon_dexsize%` | The size of the national dex. | Excludes MissingNo. |
| `%pixelmon_dexsize_gen_[1-8]%` | The size of the specified generation's dex. | |
| `%pixelmon_next_legend%` | The next time a legendary will attempt to spawn in HH:MM:SS format. | |
| `%pixelmon_next_legend_minutes%` | The next time a legendary will attempt to spawn in MM:SS format. | |
| `%pixelmon_next_legend_minutes_rounded%` | The next time a legendary will attempt to spawn in minutes. | No extra formatting. |
| `%pixelmon_next_legend_seconds%` | The next time a legendary will attempt to spawn in seconds. | No extra formatting. |
| `%pixelmon_last_legend%` | The last time a legendary spawned in HH:MM:SS format. | Returns 00:00:00 if there has not been a legendary spawned since boot. |
| `%pixelmon_last_legend_minutes%` | The last time a legendary spawned in MM:SS format. | Returns 00:00 if there has not been a legendary spawned since boot. |
| `%pixelmon_last_legend_minutes_rounded%` | The last time a legendary spawned in minutes. | Returns 0 if there has not been a legendary spawned since boot. |
| `%pixelmon_last_legend_seconds%` | The last time a legendary spawned in seconds. | Returns 0 if there has not been a legendary spawned since boot. |
| `%pixelmon_next_megaboss%` | The next time a mega boss will attempt to spawn in HH:MM:SS format. | |
| `%pixelmon_next_megaboss_minutes%` | The next time a mega boss will attempt to spawn in MM:SS format. | |
| `%pixelmon_next_megaboss_minutes_rounded%` | The next time a mega boss will attempt to spawn in minutes. | No extra formatting. |
| `%pixelmon_next_megaboss_seconds%` | The next time a mega boss will attempt to spawn in seconds. | No extra formatting. |
| `%pixelmon_last_megaboss%` | The last time a mega boss spawned in HH:MM:SS format. | Returns 00:00:00 if there has not been a mega boss spawned since boot. |
| `%pixelmon_last_megaboss_minutes%` | The last time a mega boss spawned in MM:SS format. | Returns 00:00 if there has not been a mega boss spawned since boot. |
| `%pixelmon_last_megaboss_minutes_rounded%` | The last time a mega boss spawned in minutes. | Returns 0 if there has not been a mega boss spawned since boot. |
| `%pixelmon_last_megaboss_seconds%` | The last time a mega boss spawned in seconds. | Returns 0 if there has not been a mega boss spawned since boot. |

# Trainer

| Placeholder | Returns: | Notes: |
| --- | --- | --- |
| `%pixelmon_trainer_balance%` | The player's Pixelmon balance | Formatted with 2 decimal places. |
| `%pixelmon_trainer_balance_int%` | The player's Pixelmon balance as an integer. | |
| `%pixelmon_trainer_highest_level%` | The highest level in the player's party. | |
| `%pixelmon_trainer_lowest_level%` | The lowest level in the player's party. | |
| `%pixelmon_trainer_average_level%` | The average level of the player's party. | |
| `%pixelmon_trainer_wins%` | Amount of times the player has won battles against other players. | |
| `%pixelmon_trainer_losses%` | Amount of times the player has lost battles against other players. | |
| `%pixelmon_trainer_wl_ratio%` | The player's win/loss ratio in decimal form. | No extra formatting. |
| `%pixelmon_trainer_wl_ratio_rounded%` | The player's win/loss ratio in 0.00 format. | |
| `%pixelmon_trainer_dex_caught%` | The amount of different species that the player has caught. | |
| `%pixelmon_trainer_dex_caught_[pokemonName/dexNumber]%` | Returns "true" if the player has caught the specified pokemon. | Otherwise, returns "false".|
| `%pixelmon_trainer_dex_caught_gen_[1-8]%` | The amount of different species that the player has caught in the specified generation. | |
| `%pixelmon_trainer_dex_seen%` | The amount of different species that the player has seen. | |
| `%pixelmon_trainer_dex_seen_[pokemonName/dexNumber]%` | Returns "true" if the player has seen the specified pokemon. | Otherwise, returns "false". |
| `%pixelmon_trainer_dex_seen_gen_[1-8]%` | The amount of different species that the player has seen in the specified generation. | |
| `%pixelmon_trainer_dex_percent_caught%` | The percent of the national dex the player has caught in decimal form. | Ignores MissingNo. No extra formatting. |
| `%pixelmon_trainer_dex_percent_caught_rounded%` | The percent of the national dex the player has caught in 0.00 format. | |
| `%pixelmon_trainer_dex_percent_caught_int%` | The percent of the national dex the player has caught as an integer. | |
| `%pixelmon_trainer_dex_percent_caught_gen_[1-8]%` | The percent of the specified generation's dex the player has caught in decimal form. | No extra formatting. |
| `%pixelmon_trainer_dex_percent_caught_gen_[1-8]_rounded%` | The percent of the specified generation's dex the player has caught in 0.00 format. | |
| `%pixelmon_trainer_dex_percent_caught_gen_[1-8]_int%` | The percent of the specified generation's dex the player has caught as an integer. | |
| `%pixelmon_trainer_dex_percent_seen%` | The percent of the national dex the player has seen in decimal form. | Ignores MissingNo. No extra formatting. |
| `%pixelmon_trainer_dex_percent_seen_rounded%` | The percent of the national dex the player has seen in 0.00 format. | |
| `%pixelmon_trainer_dex_percent_seen_int%` | The percent of the national dex the player has seen as an integer. | |
| `%pixelmon_trainer_dex_percent_seen_gen_[1-8]%` | The percent of the specified generation's dex the player has seen in decimal form. | No extra formatting. |
| `%pixelmon_trainer_dex_percent_seen_gen_[1-8]_rounded%` | The percent of the specified generation's dex the player has seen in 0.00 format. | |
| `%pixelmon_trainer_dex_percent_seen_gen_[1-8]_int%` | The percent of the specified generation's dex the player has seen as an integer. | |

# Party

| Placeholder | Returns: | Notes: |
| --- | --- | --- |
| `%pixelmon_party_has_[pokemonName/dexNumber]<:formName><:paletteName>%` | Returns true if the target's party includes the specified pokemon. | Otherwise, returns false. |
| `%pixelmon_party_[1-6]_nickname%` | Nickname of the pokemon. | If no nickname, returns the species name. |
| `%pixelmon_party_[1-6]_nickname_formatted%` | Nickname of the pokemon. | If no nickname, returns the species name formatted with the form name. |
| `%pixelmon_party_[1-6]_level%` | The pokemon's current level. | |
| `%pixelmon_party_[1-6]_exp%` | Current amount of experience that the pokemon has. | |
| `%pixelmon_party_[1-6]_exp_to_level%` | Amount of experience needed to reach the next level. | |
| `%pixelmon_party_[1-6]_hp%` | The current amount of health that the pokemon has. | |
| `%pixelmon_party_[1-6]_maxhp%` | The maximum amount of health that the pokemon can currently have. | |
| `%pixelmon_party_[1-6]_atk%` | The current attack stat of the pokemon. | |
| `%pixelmon_party_[1-6]_def%` | The current defense stat of the pokemon. | |
| `%pixelmon_party_[1-6]_spatk%` | The current special attack stat of the pokemon. | |
| `%pixelmon_party_[1-6]_spdef%` | The current special defense stat of the pokemon. | |
| `%pixelmon_party_[1-6]_speed%` | The current speed stat of the pokemon. | |
| `%pixelmon_party_[1-6]_iv_hp%` | The HP IV of the pokemon. | |
| `%pixelmon_party_[1-6]_iv_atk%` | The attack IV of the pokemon. | |
| `%pixelmon_party_[1-6]_iv_def%` | The defense IV of the pokemon. | |
| `%pixelmon_party_[1-6]_iv_spatk%` | The special attack IV of the pokemon. | |
| `%pixelmon_party_[1-6]_iv_spdef%` | The special defense IV of the pokemon. | |
| `%pixelmon_party_[1-6]_iv_speed%` | The speed IV of the pokemon. | |
| `%pixelmon_party_[1-6]_iv_total%` | The total amount of IVs the pokemon has. | |
| `%pixelmon_party_[1-6]_iv_total_percent%` | The percent of total IVs the pokemon has out of 186 in 0.00 format. | |
| `%pixelmon_party_[1-6]_iv_total_percent_int%` | The percent of total IVs the pokemon has out of 186 as an integer. | |
| `%pixelmon_party_[1-6]_ev_hp%` | The HP EV of the pokemon. | |
| `%pixelmon_party_[1-6]_ev_atk%` | The attack EV of the pokemon. | |
| `%pixelmon_party_[1-6]_ev_def%` | The defense EV of the pokemon. | |
| `%pixelmon_party_[1-6]_ev_spatk%` | The special attack EV of the pokemon. | |
| `%pixelmon_party_[1-6]_ev_spdef%` | The special defense EV of the pokemon. | |
| `%pixelmon_party_[1-6]_ev_speed%` | The speed EV of the pokemon. | |
| `%pixelmon_party_[1-6]_ev_total%` | The total amount of EVs the pokemon has. | |
| `%pixelmon_party_[1-6]_ev_total_percent%` | The percent of total EVs the pokemon has out of 510 in 0.00 format. | |
| `%pixelmon_party_[1-6]_ev_total_percent_int%` | The percent of total EVs the pokemon has out of 510 as an integer. | |
| `%pixelmon_party_[1-6]_moves%` | All moves the pokemon has as a list. | See [Lists](https://github.com/Neovitalism/PixelmonExtension/wiki/Lists) for more information on lists. |
| `%pixelmon_party_[1-6]_moves_unlocalized%` | All moves the pokemon has as a list. Removes all spaces from move names. | See [Lists](https://github.com/Neovitalism/PixelmonExtension/wiki/Lists) for more information on lists. |
| `%pixelmon_party_[1-6]_move_[1-4]%` | The move in the specified slot. | Returns "None" if the slot has no move. |
| `%pixelmon_party_[1-6]_move_count%` | The amount of moves the pokemon has. | |
| `%pixelmon_party_[1-6]_move_[1-4]_unlocalized%` | The move in the specified slot without spaces. | Returns "None" if the slot has no move. |
| `%pixelmon_party_[1-6]_friendship%` | The friendship value of the pokemon. | |
| `%pixelmon_party_[1-6]_ability%` | The ability of the pokemon. | |
| `%pixelmon_party_[1-6]_ability_unlocalized%` | The ability of the pokemon without spaces. | |
| `%pixelmon_party_[1-6]_ability_isHA%` | Returns true if the pokemon has it's hidden ability. | Otherwise, returns false. |
| `%pixelmon_party_[1-6]_gender%` | The gender of the pokemon. | |
| `%pixelmon_party_[1-6]_gender_int%` | The gender of the pokemon by integer. | Used for NBT data of sprite images. |
| `%pixelmon_party_[1-6]_ball%` | The pokeball the pokemon was caught in. | |
| `%pixelmon_party_[1-6]_ball_unlocalized%` | The pokeball the pokemon was caught in without spaces. | |
| `%pixelmon_party_[1-6]_nature%` | The acting nature of the pokemon. | If the pokemon has been minted, it will display that nature. |
| `%pixelmon_party_[1-6]_nature_base%` | The base nature of the pokemon before mints. | |
| `%pixelmon_party_[1-6]_nature_minted%` | Returns "true" if the pokemon has been minted. | Otherwise, returns "false". |
| `%pixelmon_party_[1-6]_nature_mint%` | The mint nature of the pokemon. | Returns "None" if there is not one. |
| `%pixelmon_party_[1-6]_form%` | The localized name of the form of the pokemon. | Returns the parsed lang key of the form. |
| `%pixelmon_party_[1-6]_form_unlocalized%` | The internal form name of the pokemon. | Returns a blank string if there is no form. |
| `%pixelmon_party_[1-6]_palette%` | The localized name of the palette of the pokemon. | Returns the parsed lang key of the palette. |
| `%pixelmon_party_[1-6]_palette_unlocalized%` | The internal name of the palette of the pokemon. | |
| `%pixelmon_party_[1-6]_growth%` | The growth of the pokemon. | |
| `%pixelmon_party_[1-6]_hiddenpower%` | The hidden power type of the pokemon. | |
| `%pixelmon_party_[1-6]_shiny%` | Returns "true" if the pokemon is shiny. | Otherwise, returns "false". |
| `%pixelmon_party_[1-6]_unbreedable%` | Returns "true" if the pokemon has the unbreedable flag. | Otherwise, returns "false". |
| `%pixelmon_party_[1-6]_untradeable%` | Returns "true" if the pokemon has the untradeable flag. | Otherwise, returns "false". |
| `%pixelmon_party_[1-6]_OT%` | The OT of the pokemon. | |
| `%pixelmon_party_[1-6]_OT_UUID%` | The OT of the pokemon's UUID. | |
| `%pixelmon_party_[1-6]_OT_check%` | Returns "true" if the player parsing the placeholder is the OT of the pokemon. | Otherwise, returns "false". |
| `%pixelmon_party_[1-6]_egg%` | Returns "true" if the pokemon is an egg. | Otherwise, returns "false". |
| `%pixelmon_party_[1-6]_egg_steps_taken%` | The amount of steps taken towards the egg. | If the pokemon is not an egg, returns "This pokemon is not an egg." |
| `%pixelmon_party_[1-6]_egg_steps_left%` | The amount of steps needed left to hatch the egg. | If the pokemon is not an egg, returns "This pokemon is not an egg." |
| `%pixelmon_party_[1-6]_mew_clones%` | The amount of times the specified mew has been cloned. | Returns "Invalid Pokemon." if the pokemon is not a Mew. |
| `%pixelmon_party_[1-6]_mew_clones_left%` | The amount of times the specified mew can still be cloned. | Returns "Invalid Pokemon." if the pokemon is not a Mew. |
| `%pixelmon_party_[1-6]_laketrio_rubies%` | The amount of times the specified Lake Guardian has had a ruby taken from it. | Returns "Invalid Pokemon." if the pokemon is not one of the Lake Guardians. |
| `%pixelmon_party_[1-6]_laketrio_rubies_left%` | The amount of rubies the specified Lake Guardian can still produce. | Returns "Invalid Pokemon." if the pokemon is not one of the Lake Guardians. |
| `%pixelmon_party_[1-6]_meltan_ores%` | The amount of ores you've smelted with the specified Meltan in your party. | Returns "Invalid Pokemon." if the pokemon is not a Meltan. |
| `%pixelmon_party_[1-6]_meltan_ores_left%` | The amount of ores that you still need to smelt to evolve the specified Meltan. | Returns "Invalid Pokemon." if the pokemon is not a Meltan. |
| `%pixelmon_party_[1-6]_held_item%` | The item the pokemon is holding. | Returns "None" if the pokemon is not holding an item. |

# Pokedex
For all placeholders in this category, you can replace the `pokedex_[pokemonName/dexNumber]<:formName>` with `party_[1-6]` and it will function the same.

In this category, "species" refers to the pokemon without the form, and "pokemon" refers to it with the form.

| Placeholder | Returns: | Notes: |
| --- | --- | --- |
| `%pixelmon_pokedex_[pokemonName/dexNumber]<:formName>_name%` | The species name of the pokemon. | |
| `%pixelmon_pokedex_[pokemonName/dexNumber]<:formName>_name_formatted%` | The species name of the pokemon, formatted with the form name if applicable. | |
| `%pixelmon_pokedex_[pokemonName/dexNumber]<:formName>_dex_number%` | The national dex number of the species. | |
| `%pixelmon_pokedex_[pokemonName/dexNumber]<:formName>_gen%` | The generation the species comes from. | |
| `%pixelmon_pokedex_[pokemonName/dexNumber]<:formName>_basestat_hp%` | The HP base stat of the pokemon. | |
| `%pixelmon_pokedex_[pokemonName/dexNumber]<:formName>_basestat_atk%` | The attack base stat of the pokemon. | |
| `%pixelmon_pokedex_[pokemonName/dexNumber]<:formName>_basestat_def%` | The defense base stat of the pokemon. | |
| `%pixelmon_pokedex_[pokemonName/dexNumber]<:formName>_basestat_spatk%` | The special attack base stat of the pokemon. | |
| `%pixelmon_pokedex_[pokemonName/dexNumber]<:formName>_basestat_spdef%` | The special defense base stat of the pokemon. | |
| `%pixelmon_pokedex_[pokemonName/dexNumber]<:formName>_basestat_speed%` | The speed base stat of the pokemon. | |
| `%pixelmon_pokedex_[pokemonName/dexNumber]<:formName>_basestat_total%` | The base stat total of the pokemon. | |
| `%pixelmon_pokedex_[pokemonName/dexNumber]<:formName>_abilities%` | A list of the pokemon's abilities. | See [Lists](https://github.com/Neovitalism/PixelmonExtension/wiki/Lists) for more information on lists. |
| `%pixelmon_pokedex_[pokemonName/dexNumber]<:formName>_abilities_unlocalized%` | A list of the pokemon's abilities, but the abilities do not have spaces. | See [Lists](https://github.com/Neovitalism/PixelmonExtension/wiki/Lists) for more information on lists. |
| `%pixelmon_pokedex_[pokemonName/dexNumber]<:formName>_ability_[1,2,HA]%` | The pokemon's ability in the specified slot. | Returns "None" if the pokemon does not have an ability in the specified slot. |
| `%pixelmon_pokedex_[pokemonName/dexNumber]<:formName>_ability_[1,2,HA]_unlocalized%` | The pokemon's ability in the specified slot, without spaces. | Returns "None" if the pokemon does not have an ability in the specified slot. |
| `%pixelmon_pokedex_[pokemonName/dexNumber]<:formName>_isLegend%` | Returns "true" if the species is legendary. | Otherwise, returns "false". All mythical pokemon are legendaries. |
| `%pixelmon_pokedex_[pokemonName/dexNumber]<:formName>_isMythical%` | Returns "true" if the species is mythical. | Otherwise, returns "false". |
| `%pixelmon_pokedex_[pokemonName/dexNumber]<:formName>_isUB%` | Returns "true" if the species is an Ultra Beast. | Otherwise, returns "false". |
| `%pixelmon_pokedex_[pokemonName/dexNumber]<:formName>_isLegendOrUB%` | Returns "true" if the species is legendary, mythical, or an Ultra Beast. | Otherwise, returns "false". |
| `%pixelmon_pokedex_[pokemonName/dexNumber]<:formName>_egg_groups%` | A list of egg groups the pokemon has. | See [Lists](https://github.com/Neovitalism/PixelmonExtension/wiki/Lists) for more information on lists. |
| `%pixelmon_pokedex_[pokemonName/dexNumber]<:formName>_egg_steps_max%` | The full amount of steps the pokemon as an egg would require. | |
| `%pixelmon_pokedex_[pokemonName/dexNumber]<:formName>_type%` | A list of the pokemon's types. | See [Lists](https://github.com/Neovitalism/PixelmonExtension/wiki/Lists) for more information on lists. |
| `%pixelmon_pokedex_[pokemonName/dexNumber]<:formName>_type_[1,2]%` | The specified type of the pokemon. | If the pokemon is monotype, type_2 will return "None". |
| `%pixelmon_pokedex_[pokemonName/dexNumber]<:formName>_type_isMono%` | Returns "true" if the pokemon is monotype. | Otherwise, returns "false". |
| `%pixelmon_pokedex_[pokemonName/dexNumber]<:formName>_type_has_[type]%` | Returns "true" if the pokemon has the specified type. | Otherwise, returns "false". |
| `%pixelmon_pokedex_[pokemonName/dexNumber]<:formName>_catch_rate%` | The catch rate of the pokemon. | |
| `%pixelmon_pokedex_[pokemonName/dexNumber]<:formName>_ev_yield%` | The total amount of EVs the pokemon yields. | |
| `%pixelmon_pokedex_[pokemonName/dexNumber]<:formName>_ev_yield_hp%` | The amount of HP EVs the pokemon yields. | |
| `%pixelmon_pokedex_[pokemonName/dexNumber]<:formName>_ev_yield_atk%` | The amount of attack EVs the pokemon yields. | |
| `%pixelmon_pokedex_[pokemonName/dexNumber]<:formName>_ev_yield_def%` | The amount of defense EVs the pokemon yields. | |
| `%pixelmon_pokedex_[pokemonName/dexNumber]<:formName>_ev_yield_spatk%` | The amount of special attack EVs the pokemon yields. | |
| `%pixelmon_pokedex_[pokemonName/dexNumber]<:formName>_ev_yield_spdef%` | The amount of special defense EVs the pokemon yields. | |
| `%pixelmon_pokedex_[pokemonName/dexNumber]<:formName>_ev_yield_speed%` | The amount of speed EVs the pokemon yields. | |
| `%pixelmon_pokedex_[pokemonName/dexNumber]<:formName>_mew_clones_max%` | The total amount of clones a mew could possibly make. | Returns "Invalid Pokemon." if the species is not Mew. |
| `%pixelmon_pokedex_[pokemonName/dexNumber]<:formName>_laketrio_rubies_max%` | The total amount of rubies a Lake Guardian can produce. | Returns "Invalid Pokemon." if the species is not a Lake Guardian. |
| `%pixelmon_pokedex_[pokemonName/dexNumber]<:formName>_meltan_ores_max%` | The total amount of ores to smelt in order to evolve a Meltan. | Returns "Invalid Pokemon." if the species is not Meltan. |