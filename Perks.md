Perks use the following .json syntax: 

```
{
    "name": A name to reference in any module
    "maxLevel": Defaults to infinite
    "visible": Whether the perk shows up in the tooltip for modules. Defaults to true
    "stackable": Whether perk level provided from different modules stack. If not, the highest level counts. Defaults to false
    "displayColor": Either a custom hex color, f.e.: #cd0067, or an inbuilt formatting: "BLACK", "DARK_BLUE", "DARK_GREEN", "DARK_AQUA", "DARK_RED", "DARK_PURPLE", "GOLD", "GRAY", "DARK_GRAY", "BLUE", "GREEN", "AQUA", "RED", "LIGHT_PURPLE", "YELLOW", "WHITE", "OBFUSCATED", "BOLD", "STRIKETHROUGH", "UNDERLINE", "ITALIC", defaults to "gold"
    "attributes": [
        {
            "name": See below
            "modifiers": [
                {
                    "operation": Either 0, 1 or 2: 0 - Add, 1 - Multiply base value, 2 - Multiply total
                    "value": Either the value of the operation or a list of values detailing exact values per level
                    "scalar": A value that scales with this perks level, added to 'value', defaults to 0. Ignored if 'value' is a list
                }
            ]
        }
    ]
}
```


The Minecraft wiki specifies the vanilla attribute ids [here](https://minecraft.fandom.com/wiki/Attribute#Attributes_available_on_all_living_entities)