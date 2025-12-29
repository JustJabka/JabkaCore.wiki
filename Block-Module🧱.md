# Get

## Light Level

**Inputs:**

Execution `at <entity>` or `positioned <x> <y> <z>`: Position to get light level from.

**Outputs:**

Return

```mcfunction
execute positioned 0 0 0 store result score #temp main run function jabkacore:api/block/get/light_level
execute if score #temp main matches 0 run say hostile mobs can spawn at 0 0 0
```

# Custom Blocks

This module also allows you to create custom blocks. The main advantages of my implementation are:
1. Custom blocks react not only to sky light, but also to light from other light sources (e.g., torches).
2. Items do not drop when broken in creative mode, similar to vanilla blocks.
3. Support for multiple templates for blocks, more specifically:
    * **GUI:** `barrel`, `ender_chest`
    * **Full Block:** `spawner`, `barrel` 
    * **Half Block (Slabs):** `campfire`
    * **Non-solid:** `structure_void`
4. Dynamic change of the loot table and block placement. The developer themselves chooses what will drop from the block and how it will be placed.

This list can be changed in the block tag `jabkacore:tags/block/block/custom`



A good example of a custom block using this module is a custom crafting table from the recipes module. So let's use it as an example to see how to create a custom block.

## Placement

First, let's create a function for placing the block. In it, we need to summon `item_display` or `marker`, which must have the tag `jabkacore.block`. In the data of this entity, we need to specify the `jabkacore.block.loot_table` parameter and provide the path to our block's loot table in it.

```mcfunction
# jabkacore:api/recipes/place.mcfunction
setblock ~ ~ ~ minecraft:barrel[facing=up]{CustomName:{translate:"block.jabkacore.crafting_table"},components:{"minecraft:custom_data":{"jabkacore.recipes":true}}}
execute align xyz run summon minecraft:item_display ~0.5 ~0.5 ~0.5 {\
    Tags:["jabkacore.block","jabkacore.recipes"],\
    data:{"jabkacore.block.loot_table":"jabkacore:blocks/crafting_table"},\
    item:{id:"minecraft:poisonous_potato",count:1,components:{"minecraft:item_model":"jabkacore:crafting_table"}},\
    Silent:true,brightness:{sky:15,block:0},width:1f,height:1f,transformation:{left_rotation:[0f,0f,0f,1f],right_rotation:[0f,0f,0f,1f],scale:[1.001f,1.001f,1.001f],translation:[0f,0f,0f]}\
}
```

If you are creating a half block using `campfire` as a template, you need to use `marker` instead of `item_display`. In this case, you need to specify the parameter not only `jabkacore.block.loot_table` but also `jabkacore.block.place` in the data.

```mcfunction
# example:slab/place.mcfunction
setblock ~ ~ ~ minecraft:campfire[lit=false,facing=east]{Items:[\
    {id:"minecraft:poisonous_potato",count:1,Slot:0b,components:{"minecraft:custom_data":{"jabkacore.clear":true},"!minecraft:item_model":{}}},\
    {id:"minecraft:poisonous_potato",count:1,Slot:1b,components:{"minecraft:custom_data":{"jabkacore.clear":true},"minecraft:item_model":"jabkacore:example/slab"}},\
    {id:"minecraft:poisonous_potato",count:1,Slot:2b,components:{"minecraft:custom_data":{"jabkacore.clear":true},"!minecraft:item_model":{}}},\
    {id:"minecraft:poisonous_potato",count:1,Slot:3b,components:{"minecraft:custom_data":{"jabkacore.clear":true},"!minecraft:item_model":{}}},\
]}
# unless entity @s[type=minecraft:marker] is very important in this case, without it a bug will occur when updating the block state!
execute unless entity @s[type=minecraft:marker] align xyz run summon minecraft:marker ~0.5 ~ ~0.5 {\
    Tags:["jabkacore.block"],\
    data:{"jabkacore.block.place":"example:slab/place","jabkacore.block.loot_table":"example:blocks/slab"}\
}
```

> [!NOTE]
> Keep in mind that the scale of `item_display` is 1.001 on all three axis, not precisely 1, which is necessary to avoid [z-fighting](https://en.wikipedia.org/wiki/Z-fighting).

> [!TIP]
> If the template for the block you are using does not have a loot table (for example: `spawner` or `structure_void`), you can add the tag `jabkacore.block.manual_drop` to make it drop an item when destroyed.

## Loot Table

In the loot table of our block, we need to give `glowing_item_frame`, with the component `minecraft:entity_data` having the tag `jabkacore.block`. In the data, we need to specify two parameters:
- `jabkacore.block.place`: the path to the block placement function.
- `jabkacore.block.loot_table`: the path to the loot table for this block (i.e., we reference the loot table that we are currently creating, recursively).

```json
{
    "pools": [
        {
            "rolls": 1,
            "entries": [
                {
                    "type": "minecraft:item",
                    "name": "minecraft:glow_item_frame",
                    "functions": [
                        {
                            "function": "minecraft:set_components",
                            "components": {
                                "minecraft:item_model": "jabkacore:crafting_table",
                                "minecraft:item_name": {
                                    "translate": "block.jabkacore.crafting_table",
                                    "fallback": "Advanced Crafting Table"
                                },
                                "minecraft:entity_data": {
                                    "id": "minecraft:glow_item_frame",
                                    "Tags": [
                                        "jabkacore.block"
                                    ],
                                    "data": {
                                        "jabkacore.block.place": "jabkacore:api/recipes/place",
                                        "jabkacore.block.loot_table": "jabkacore:blocks/crafting_table"
                                    },
                                    "Invisible": true,
                                    "Invulnerable": true,
                                    "Silent": true,
                                    "Fixed": true
                                }
                            }
                        }
                    ]
                }
            ]
        }
    ]
}
```