### DEPRECATED
DO NOT USE! WILL BE REMOVE WHEN v3. Use for loop instead.
```
if score @a home matches [0, 2, 4]:
    say your score is 0 or 2 or 4

# Compile into:
execute unless score @a home matches 0 run say your score is 0 or 2 or 4
execute unless score @a home matches 2 run say your score is 0 or 2 or 4
execute unless score @a home matches 4 run say your score is 0 or 2 or 4
```

Use this instead:
```
for $i in [0, 2, 4]:
    if score @a home matches $i:
        say your score is 0 or 2 or 4
```