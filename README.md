# More Great People for Unciv

[Unciv](https://github.com/yairm210/Unciv) mod to add more contextual Great People names.

![Preview](preview.png)

## Requirements

- Unciv 4.22.11 or later
- The *Civ V - Gods & Kings* ruleset

## Installation

1. In Unciv, open *Mods* from the main menu
2. Search for *More Great People*, or download this repository with *Download from URL*
3. Enable the mod when starting a new game

## How it works

Names live in [`jsons/UnitNameGroups.json`](jsons/UnitNameGroups.json). Each group is named `[Type] - [Era]` and is tagged with its Great Person type, so names are only given out during the matching era. Older religious figures are in a `Prophet` group without an era, so they can appear at any time:

```json
{
	"name": "[Engineer] - [Atomic era]",
	"unitNames": ["Norman Foster", "Konrad Zuse", "Soichiro Honda"],
	"uniques": [
		"Only available <during the [Atomic era]>",
		"Engineer"
	]
}
```

Types: General, Khan, Admiral, Scientist, Engineer, Merchant, Artist, Writer, Musician and Prophet. Writer and Musician groups are only used by rulesets that have those Great People. Khan names are available in every era.

## Contributing names

- Real, historical people only, except names from the original *Civ V* lists
- Place them in the era they were most active, and under the type they are best known for:

  | Era | Years |
  |---|---|
  | Ancient | ~4000 BC – 500 BC |
  | Classical | 499 BC – 799 AD |
  | Medieval | 800 – 1399 |
  | Renaissance | 1400 – 1799 |
  | Industrial | 1800 – 1899 |
  | Modern | 1900 – 1949 |
  | Atomic | 1950 – 1990 |
  | Information | 1991 – present |
  | Future | Influential people alive today |

- People without a matching type go where their Great Person ability fits best: heads of state, diplomats and economists under Merchant (trade missions), religious leaders and activists under Prophet, and athletes and filmmakers under Artist (Golden Ages)
- Use one spelling, and don't add someone already listed under the same type
- Keep the file valid JSON, with tabs for indentation

## Sources

- [Civ V historical figures](https://civilization.fandom.com/wiki/List_of_historical_figures_in_Civ5), including *Brave New World*
- [More Great People](https://steamcommunity.com/sharedfiles/filedetails/?id=3425494532) by Gaia
- Artwork by Manitorio
- [Great Prophet list](https://forums.civfanatics.com/threads/1-vt-add-unique-names-for-great-prophets.679785/) by Tomatekh
