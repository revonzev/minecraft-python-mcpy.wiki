### DEPRECATED
DO NOT USE! WILL BE REMOVE WHEN v3. Use for loop instead.
```
if score @p home matches [0, 2, 4]:
    say your score is 0 or 2 or 4

# Compile into:
execute if score @p home matches 0 run say your score is 0 or 2 or 4
execute if score @p home matches 2 run say your score is 0 or 2 or 4
execute if score @p home matches 4 run say your score is 0 or 2 or 4
```

Use this instead:
```
for $i in [0, 2, 4]:
    if score @p home matches $i:
        say your score is 0 or 2 or 4
```