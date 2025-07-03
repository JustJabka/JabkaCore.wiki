# Calculate
**Inputs:**

Score `$in jabkacore.math`

**Outputs:**

Return | Score `$out jabkacore.math`

## Square Root

```mcfunction
scoreboard players set $in jabkacore.math 65536
function jabkacore:api/math/sqrt/calc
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