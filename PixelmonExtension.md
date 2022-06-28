**All placeholders can be found below.**

# Server Placeholders

| Placeholder | Returns: | Notes: |
| --- | --- | --- |
| `%pixelmon_version%` | The current version of Pixelmon that the server is running. | |
| `%pixelmon_dexsize%` | The size of the national dex. | Excludes MissingNo. |
| `%pixelmon_dexsize_gen_[1-8]%` | The size of the specified generation's dex. | |
| `%pixelmon_next_legend%` | The next time a legendary will attempt to spawn in HH:MM:SS format. | |
| `%pixelmon_next_legend_minutes%` | The next time a legendary will attempt to spawn in MM:SS format. | |
| `%pixelmon_next_legend_minutes_rounded%` | The next time a legendary will attempt to spawn in minutes. | No extra formatting. |
| `%pixelmon_next_legend_seconds%` | The next time a legendary will attempt to spawn in seconds. | No extra formatting. |

# Trainer Placeholders

| Placeholder | Returns: | Notes: |
| --- | --- | --- |
| `%pixelmon_trainer_balance%` | The player's Pixelmon balance | |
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

# Party Placeholders

| Placeholder | Returns: | Notes: |
| --- | --- | --- |
| `%pixelmon_party_[1-6]_nickname%` | Nickname of the specified pokemon. | If no nickname, returns the species name. |

