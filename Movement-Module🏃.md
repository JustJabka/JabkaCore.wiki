# Get

## Unit Vector (WASD detection)

> [!TIP]
> Unit Vector is very useful for creating custom vehicles

**Inputs:**

Execution as at `<players>`: Players from which you want to get unit vector.

**Outputs:**

Storage `jabkacore:main movement.unit_vec`

```mcfunction
# tick.mcfunction
execute as @a at @s if predicate jabkacore:has_vehicle run function example:on_passenger
```

```mcfunction
# on_passenger.mcfunction
function jabkacore:api/movement/get/unit_vec
execute rotated as @s on vehicle run rotate @s ~ ~
execute on vehicle run function example:on_vehicle
```

```mcfunction
# on_vehicle.mcfunction
data modify entity @s Motion[0] set from storage jabkacore:main movement.unit_vec[0]
data modify entity @s Motion[2] set from storage jabkacore:main movement.unit_vec[2]
```

# Motion

**Inputs:**

- Execution as `<players>`: Players you want to give motion to.
- Score `$x jabkacore.movement`: Motion along the x-axis.
- Score `$y jabkacore.movement`: Motion along the y-axis.
- Score `$z jabkacore.movement`: Motion along the z-axis.

## Launching a player along its relative coordinates (`~ ~ ~`)

```mcfunction
scoreboard players set $x jabkacore.movement 500
scoreboard players set $y jabkacore.movement 12000
scoreboard players set $z jabkacore.movement -5000

function jabkacore:api/movement/motion/add
```

## Launching a player along local coordinates (`^ ^ ^`)

```mcfunction
# Left/Right
scoreboard players set $x jabkacore.movement 500
# Above/Below
scoreboard players set $y jabkacore.movement 12000
# Forward/Backward
scoreboard players set $z jabkacore.movement -5000

function jabkacore:api/movement/motion/add_rotated
```

> [!NOTE]
> If you need to set a player's motion rather than adding it, you can use functions `jabkacore:api/movement/motion/set` and `jabkacore:api/movement/motion/set_rotated` instead of `.../motion/add` and `.../motion/add_rotated`

> [!IMPORTANT]
> `$x`, `$y`, and `$z` are the strength in blocks/tick to launch the player in the local directions. A `$z` of 10000 will push the player forward at 1 block/tick.

## Reset

**Inputs:**

Execution as at `<players>`: Players you want to reset the motion.

```mcfunction
execute as @a at @s run function jabkacore:api/movement/motion/reset
```