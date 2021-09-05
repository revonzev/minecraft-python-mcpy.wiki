Execute are the same as it is in Minecraft, except with a ":" (colon) at the end and a new tabbed line below it to continue the chain or run commands.
```
in nether:
    if block ~ ~ ~ fire:
        say Your burn is in a whole other dimensions

# Compile into:
execute in nether if block ~ ~ ~ fire run say Your burn is in a whole other dimensions
```