## About
Launches a ray from the player's eyes looking for the specified block, when found, runs the specified command, if required, checks additional specified conditions.
- **distance:** ray length (5 = 1 block).
- **step:** ray step.
- **block:** the block that is the target of the ray.
- **condition:** additional conditions for the successful completion of the raycast (Optional field, leave it blank to skip "". Be sure to put a space before the conditions, for example: " if entity @s[tag=raycaster]").
- **result:** the command that will be run when the raycast is successfully completed.

### Examples
Without additional conditions:
```hs
data modify storage jabkacore:main raycast set value {distance:15,step:"0.2",block:"minecraft:dirt",condition:"",result:"say dirt"}
execute as @a at @s run function jabkacore:start/raycast with storage jabkacore:main raycast
```

With additional conditions:
```hs
data modify storage jabkacore:main raycast set value {distance:15,step:"0.2",block:"minecraft:dirt",condition:" if entity @s[tag=raycaster]",result:"say dirt"}
execute as @a at @s run function jabkacore:start/raycast with storage jabkacore:main raycast
```