## About
At startup, it checks the specified item for the player's slots, and if successful, it launches a function in which $(slot) is the slot in which the specified item is located.
- item: the item to be searched
- function: the function that will be run when the item is found
### Examples
Search in armor **(armor.head, armor.chest, armor.legs, armor.feet)**:
```hs
data modify storage jabkacore:main search_item set value {item:"minecraft:dirt",function:"jabkacore:replace"}
execute as @a run function jabkacore:start/search_item/in_armor with storage jabkacore:main search_item
```

Search in the craft grid **(player.crafting.0 - player.crafting.3)**:
```hs
data modify storage jabkacore:main search_item set value {item:"minecraft:dirt",function:"jabkacore:replace"}
execute as @a run function jabkacore:start/search_item/in_crafting with storage jabkacore:main search_item
```

Search in the hands **(weapon.mainhand, weapon.offhand)**:
```hs
data modify storage jabkacore:main search_item set value {item:"minecraft:dirt",function:"jabkacore:replace"}
execute as @a run function jabkacore:start/search_item/in_hand with storage jabkacore:main search_item
```

Search in the hotbar **(hotbar.0 - hotbar.8)**:
```hs
data modify storage jabkacore:main search_item set value {item:"minecraft:dirt",function:"jabkacore:replace"}
execute as @a run function jabkacore:start/search_item/in_hotbar with storage jabkacore:main search_item
```

Search in the inventory **(inventory.0 - inventory.26)**:
```hs
data modify storage jabkacore:main search_item set value {item:"minecraft:dirt",function:"jabkacore:replace"}
execute as @a run function jabkacore:start/search_item/in_inventory with storage jabkacore:main search_item
```

Search in the all slots:
```hs
data modify storage jabkacore:main search_item set value {item:"minecraft:dirt",function:"jabkacore:replace"}
execute as @a run function jabkacore:start/search_item/in_all with storage jabkacore:main search_item
```