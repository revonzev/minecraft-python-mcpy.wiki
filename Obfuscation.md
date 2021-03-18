### Generating new obfuscation
Delete "obfuscated_data.json". to turn on obfuscation in user_settings.json change keep_unused_obfuscated_string from false to true. Default: false

### Auto Obfuscate Scoreboards
In the user_settings.json if "obfuscate": true then instead of the variable name it will generate a random 16 character string. You can name the variables as long as you want. This will remove the scoreboards' display names.

If "obfuscate": false you are limited in naming your variables to 16 characters (Minecraft's scoreboard objective name limit).

### Tags or strings
To obfuscate a tag or string use
```
obf tag_name
```
Note: Any string that matches it will be obfuscated

### Disable auto obfuscation for scoreboard objectives
Add a new setting in `user_settings.json`.
```
"auto_obfuscate": true
```
if it is true, then it'll auto obfuscate any scoreboard objective you define with `score objective type "display"`.

if it is false, then it won't. (Manual mode `obf string`.)