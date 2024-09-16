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

Action syntax is specified [here](https://github.com/Fayenora/Robotics/blob/8e12abe6bfeb7e1c7651dddb4c5f7f027316fcb3/src/main/java/com/io/norabotics/definitions/robotics/ModActions.java#L61)