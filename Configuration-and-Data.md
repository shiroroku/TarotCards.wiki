Nearly all Tarot Cards have config options you can tweak. As of version 1.0 you must restart the game to update a few of the cards configs.

### Basic Config Options:
* **`Tick rate`** : *How many ticks it takes to check if a player has a tarot or not, more = more performance but longer time to activate/deactivate effects*
* **`Default Loot Chance`** : *Chance a tarot card appears in default loot (0.75 = 75%)(1.0 = there will always be a single tarot card in chests)*
* **`Do Loot Generation`** : *If Tarot Cards should be added to the default loot tables specified in data*

### Basic Data Tags:
* **`tarotcards/tags/golden.json`** : *What items The Magician card considers golden. (card ability: golden items wont break)*
* **`tarotcards/tags/upgradable_enchantment.json`** : *What items can be upgraded by The High Priestess. (card ability: upgrades enchantment with experience)*

### Loot Generation:
Default loot generation is contained in `tarotcards/loot_modifiers/`. A basic file looks like this:

```json
{
    "type": "tarotcards:loot_additions",
    "conditions": [
        {
            "condition": "forge:loot_table_id",
            "loot_table_id": "minecraft:chests/desert_pyramid"
        }
    ],
    "items": [
        "tarotcards:death",
        "tarotcards:judgement",
        "tarotcards:justice",
        "tarotcards:strength",
        "tarotcards:temperance",
        "tarotcards:the_chariot",
        "tarotcards:the_devil",
        "tarotcards:the_emperor",
        "tarotcards:the_empress",
        "tarotcards:the_fool",
        "tarotcards:the_hanged_man",
        "tarotcards:the_hermit",
        "tarotcards:the_hierophant",
        "tarotcards:the_high_priestess",
        "tarotcards:the_lovers",
        "tarotcards:the_magician",
        "tarotcards:the_moon",
        "tarotcards:the_star",
        "tarotcards:the_sun",
        "tarotcards:the_tower",
        "tarotcards:the_world",
        "tarotcards:wheel_of_fortune"
    ]
}
```

The `loot_table_id` specifies what chest the cards are generated to. These JSON files use Tarot Cards loot generation that only generates a maximum of one card per chest. The chance of generation is determined by `Default Loot Chance`

By default, Tarot Cards adds cards to the following chests:
* `minecraft:chests/desert_pyramid`
* `minecraft:chests/simple_dungeon`
* `minecraft:chests/end_city_treasure`
* `minecraft:chests/nether_bridge`
* `minecraft:chests/abandoned_mineshaft`
* `minecraft:chests/shipwreck_treasure`
* `minecraft:chests/stronghold_library`
* `minecraft:chests/village/village_temple`

If you're a modpack maker and have custom tables, or don't want players obtaining cards, You can disable all this generation by setting `Do Loot Generation` to false.
