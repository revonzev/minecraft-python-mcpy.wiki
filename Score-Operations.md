```
home @a *= home @p
home @a *= home
home *= home @p
home *= home

# Compile into:
scoreboard players operation @a home *= @p home
scoreboard players operation @a home *= @s home
scoreboard players operation @s home *= @p home
scoreboard players operation @s home *= @s home
```
Operations: %=, *=, +=, -=, /=, <, >, =, ><