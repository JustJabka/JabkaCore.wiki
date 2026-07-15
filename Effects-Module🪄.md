# Custom Effects
This module also allows you to create custom effects.

## Give Effect
**Inputs:**
- Execution as `<players>`: Player for which you want to give effect.
- Storage `justlib:main effects.give`: Effect that you want to give.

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

- `id` (string) - Identifier of the effect
- `duration` (int) - Duration of the effect in ticks
- `amplifier` (int) - Amplifier of the effects
- `events` (optional compound) - Events that ran on start/end or every tick of effect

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