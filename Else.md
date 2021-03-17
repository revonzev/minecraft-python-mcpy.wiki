Works with `if/unless`, `else`. Does not work with `if/unless`, `if/unless`, `else`. `else` will only turn the first `if/unless` before it into `unless/if`.

```
if score @a home matches 0:
    say your score is 0
else:
    say your score is not 0

# Compile into:
execute if score @a home matches 0 run say your score is 0
execute unless score @a home matches 0 run say your score is not 0﻿
```