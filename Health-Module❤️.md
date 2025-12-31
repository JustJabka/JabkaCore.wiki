# Get Health

**Inputs:**

Execution as `<players>`: Players from which you want to get health points.

**Outputs:**

Return | Score `@s justlib.health.<max/current/percent>`

```mcfunction
function justlib:api/health/get/<max/current/percent>
```

# Heal Player
**Inputs:**

Execution as `<players>`: Players whose will be healed.

Score `$heal justlib.health`: Health points to heal players.

```mcfunction
scoreboard players set $heal justlib.health 10
function justlib:api/health/heal
```