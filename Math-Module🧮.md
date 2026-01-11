# Calculate

## Square Root

**Inputs:**

Score `$in justlib.math`

**Outputs:**

Return | Score `$out justlib.math`

```mcfunction
scoreboard players set $in justlib.math 65536
function justlib:api/math/sqrt/calc
```

## Power

**Inputs:**

- Score `$in justlib.math`: base number
- Score `$n justlib.math`: the power

**Outputs:**

Return | Score `$out justlib.math`

```mcfunction
scoreboard players set $in justlib.math 11
scoreboard players set $n justlib.math 2
function justlib:api/math/power/calc
```



## Trigonometry

> [!IMPORTANT]
> Trigonometric functions are shifted by 1 digit for greater accuracy (example: 180 → 1800).

### Cos
```mcfunction
scoreboard players set $in justlib.math 1800
function justlib:api/math/cos/calc
```

### Sin
```mcfunction
scoreboard players set $in justlib.math 1800
function justlib:api/math/sin/calc
```