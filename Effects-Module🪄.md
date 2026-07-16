# Custom Effects
This module allows you to create custom effects that closely mimic vanilla technical behavior.

> [!WARNING]
> The only downside of this implementation is that custom effects are not displayed in the player's inventory or in the top-right corner of the screen.

## Give Effect
**Inputs:**
- Execution as `<players>`: The player who will receive the effect.
- Storage `justlib:main effect.give`: The data object of the effect.

```mcfunction
data modify storage justlib:main effect.give set value {id:"foo:bar",duration:200,amplifier:0,events:{start:"say effect started!",end:"say effect ended!"}}
execute as @a run function justlib:api/effect/custom/give
```

### Data structure
```json
{
    "id": "foo:bar",
    "duration": 200,
    "amplifier": 0,
    "events": {
        "start": "say started",
        "tick": "function example:effect/tick",
        "end": "say ended"
    }
}
```

- `id` (string) - Unique identifier of the effect.
- `duration` (int) - Duration of the effect in ticks.
- `amplifier` (int) - Level of the effect (0 represents Level I).
- `events` (optional compound) - Commands executed on start, end, or every tick of the effect.

> [!NOTE]
> Every command specified in the `events` block preserves the execution context (meaning if you trigger it `as` a player and `positioned` at an entity marker, that context is maintained).

Exception: The `tick` event does not preserve complex context; it is always executed `as` `at` the target player.

> [!NOTE]
> You can access effect's context during any event via storage `justlib:main effect.ctx` **(read-only)**.

> [!TIP]
> Since the engine works directly with NBT, you can attach any custom data to the `effect.give` object before applying it. This custom data will remain in the object and can be accessed in events via `effect.ctx`.

## Clear Effect
**Inputs:**
- Execution as `<players>`: The player from whom the effect will be removed.
- Storage `justlib:main effect.clear`: The effect ID.

```mcfunction
data modify storage justlib:main effect.clear set value {id:"foo:bar"}
execute as @a run function justlib:api/effect/custom/clear
```

### Data structure
```json
{
    "id": "foo:bar"
}
```

- `id` (string) - Identifier of the effect to clear.

## Clear All Effect
**Inputs:**
- Execution as `<players>`: The player whose custom effects will be cleared.

```mcfunction
execute as @a run function justlib:api/effect/custom/clear_all
```

# Vanilla-Like Effects (States)

## Drowning Effect🫧

Check Drowning Effect
```mcfunction
execute if score @s justlib.effect.drowning matches 1
```

## Freezing Effect❄️

Check Freezing Effect
```mcfunction
execute if score @s justlib.effect.freezing matches 1
```

## Give Effect
```mcfunction
function justlib:api/effect/<drowning/freezing>/give
```

## Clear Effect
```mcfunction
function justlib:api/effect/<drowning/freezing>/clear
```

> [!IMPORTANT]  
> Freezing and Drowning effects do not work together.

> [!Warning]
> The implementation of this module is very poor. The effect does not work if the player is standing in not full blocks or moving very fast (e.g. flying on elytra or falling).

> [!Caution]
> During Freezing/Drowning Effect, the player does not take fall damage.