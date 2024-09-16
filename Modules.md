Modules use the following .json syntax: 

```
{
    "items": An ingredient as specifiable in a recipe. All matching item stacks will have the behavior of this module in addition to any other modules that apply to that item stack
    "slots": f.e. ["sensor", "core"] A list of slot types this module can fit into. Viable are: "core", "fist", "feet", "sensor", "skin", "reactor". 
             Specifying modules for primary slots is also possible, but currently not supported, use on your own risk: "head", "body", "left_arm", "right_arm", "left_leg", "right_leg"
    "cooldown": Cooldown in ticks, defaults to 0
    "duration": Duration in ticks for any actions that may require it, defaults to 0
    "energyCost": defaults to 0
    "texture": A resource location pointing to an overlay texture, defaults to none
    "perks": [
        {
            "name": Any perk name
            "level": defaults to 1
        }
    ], 
    "action": The most complex one. See built-in modules for examples. For up-to-date syntax, see below. Defaults to none
}
```

Current action syntax is specified [here](https://github.com/Fayenora/Robotics/blob/8e12abe6bfeb7e1c7651dddb4c5f7f027316fcb3/src/main/java/com/io/norabotics/definitions/robotics/ModActions.java#L61)

Some common examples will include:

### An effect module

```
"action": {
    "name": "norabotics:effect"
    "displayColor": Same as for perks, defaults to white
    "effects": [
        {
            "type": See below
            "duration": Effect duration in ticks, defaults to 600 (30 seconds)
            "amplifier": Effect level. Note that 0 -> Level 1, 1 -> Level 2, etc. Defaults to 0
            "visible": Whether the effect should show bubbles, defaults to true
        }
    ]
}
```
A list of effect ids can be found on the [Minecraft Wiki](https://minecraft.fandom.com/wiki/Effect#Effect_list)

### A dash module

```
"action": {
    "name": "norabotics:dash"
    "displayColor": Same as for perks, defaults to green
    "direction": Dash direction: "up", "down" or "look" for entity look direction
    "force": Speed of dash, defaults to 0.5
    "impact": Strength of knockback and knocked up debris on impact, defaults to 0, range 0-20
}
```