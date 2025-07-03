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