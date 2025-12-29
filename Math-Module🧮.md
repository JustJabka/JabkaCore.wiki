# Calculate

## Square Root

**Inputs:**

Score `$in jabkacore.math`

**Outputs:**

Return | Score `$out jabkacore.math`

```mcfunction
scoreboard players set $in jabkacore.math 65536
function jabkacore:api/math/sqrt/calc
```

## Power

**Inputs:**

- Score `$in jabkacore.math`: base number
- Score `$n jabkacore.math`: the power

**Outputs:**

Return | Score `$out jabkacore.math`

```mcfunction
scoreboard players set $in jabkacore.math 11
scoreboard players set $n jabkacore.math 2
function jabkacore:api/math/power/calc
```



## Trigonometry

> [!IMPORTANT]
> Trigonometric functions are shifted by 1 digit for greater accuracy (example: 180 → 1800)

### Cos
```mcfunction
scoreboard players set $in jabkacore.math 1800
function jabkacore:api/math/cos/calc
```

### Sin
```mcfunction
scoreboard players set $in jabkacore.math 1800
function jabkacore:api/math/sin/calc
```