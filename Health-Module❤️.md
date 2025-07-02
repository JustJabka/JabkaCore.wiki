# Get Health
```hs
# Using store result
execute store result ... run function jabkacore:api/health/get/<max/current/percent>

# Using scoreboard
function jabkacore:api/health/get/<max/current/percent>
scoreboard players get @s jabkacore.health.<max/current/percent>
```

# Heal Player
```hs
# Heal 5 hearts
scoreboard players set $heal jabkacore.health 10
function jabkacore:api/health/heal
```