# Get Health

**Inputs:**

Execution as `<players>`: Players from which you want to get health points.

**Outputs:**

Return | Score `@s jabkacore.health.<max/current/percent>`

```mcfunction
function jabkacore:api/health/get/<max/current/percent>
```

# Heal Player
**Inputs:**

Execution as `<players>`: Players whose will be healed.

Score `$heal jabkacore.health`: Health points to heal players.

```mcfunction
scoreboard players set $heal jabkacore.health 10
function jabkacore:api/health/heal
```