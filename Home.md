To configure which items can be easily placed in your offhand, you need to create or modify the file located in your Minecraft instance directory: `minecraft/config/better-slots.json`. 

Here is the default file: 

```json
{
  "isEnable": true,
  "items": [
    "minecraft:torch",
    "minecraft:soul_torch",
    "minecraft:copper_torch",
    "minecraft:lantern",
    "minecraft:soul_lantern",
    "minecraft:copper_lantern",
    "minecraft:exposed_copper_lantern",
    "minecraft:weathered_copper_lantern",
    "minecraft:oxidized_copper_lantern",
    "minecraft:waxed_copper_lantern",
    "minecraft:waxed_exposed_copper_lantern",
    "minecraft:waxed_weathered_copper_lantern",
    "minecraft:waxed_oxidized_copper_lantern"
  ]
}
```

To add an item, simply add a new line in the following format: `mod_name:item_name` <br />
To remove an item, simply delete the corresponding line.