## Drowning Effect🫧

Check Drowning Effect
```mcfunction
execute if score @s jabkacore.effect.drowning matches 1
```

## Freezing Effect❄️

Check Freezing Effect
```mcfunction
execute if score @s jabkacore.effect.freezing matches 1
```

## Give Effect
```mcfunction
function jabkacore:api/effect/<drowning/freezing>/give
```

## Clear Effect
```hs
function jabkacore:api/effect/<drowning/freezing>/clear
```

> [!IMPORTANT]  
> Freezing and Drowning effects do not work together.

> [!Warning]
> The implementation of this module is very poor. The effect does not work if the player is standing in not full blocks or moving very fast (e.g. flying on elytra or falling).

> [!Caution]
> During Freezing/Drowning Effect, the player does not take fall damage.