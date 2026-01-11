# Gamemode

## Get

**Inputs:**

Execution `as <players>`: Players from which you want to get the gamemode.

**Outputs:**

Return | Score `$out main`

```mcfunction
function justlib:api/shared/gamemode/get

execute if score $out main matches 1 run return run say gamemode creative
execute if score $out main matches 0 run say gamemode survival
```

## Set

**Inputs:**

Execution `as <players>`: Players whose gamemode will be changed.

Score `$in main`: Gamemode to be set.

```mcfunction
# Saving Gamemode
function justlib:api/shared/gamemode/get
scoreboard players operation $in main = $out main

# Doing some funny stuff here (e.g player motion)

# Reverting Gamemode
function justlib:api/shared/gamemode/set
```

# ID

## Get

**Outputs:**

Return | Score `#general_ id`

```mcfunction
# tick.mcfunction
execute as @e[type=minecraft:frog,tag=!id_assigned] run function example:assign_id
```

```mcfunction
# assign_id.mcfunction
tag @s add id_assigned
execute store result score @s id run function justlib:api/shared/id/get
```

# Clear

Clears all items on the ground and items from players' inventories with the component `minecraft:custom_data~{“justlib.clear”:true}`

**Inputs:**

Score `#clear main`: Trigger clear function.


```mcfunction
execute unless block ~ ~ ~ minecraft:barrel run return run scoreboard players set #clear main 1
```

# TP Kill

**Inputs:**

Execution `as at <entity>`: Entity that will be teleported to `~ ~-1024 ~` and killed.

```mcfunction
# tick.mcfunction
execute as @e[type=minecraft:pig,tag=!checked] at @s run function example:replace_pig
```

```mcfunction
# replace_pig.mcfunction

# Prevent from checking this entity again
tag @s add checked

execute unless predicate {condition:"minecraft:random_chance",chance:0.25} run return fail

# Replace pig with zombified piglin with chance of 25%
summon minecraft:zombified_piglin ~ ~ ~
function justlib:api/shared/tp_kill
```

> [!TIP]
> This is useful when you need to kill the entity without leaving any traces (death particles, XP, loot, etc.).