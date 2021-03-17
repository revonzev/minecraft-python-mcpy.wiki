The file is `user_settings.json`

### Watch delay
The default is every 5 seconds. How much delay before it checks if a file has been modified and compiled. If set to 0, then it is on manual.

### Dist path
The default is `./dist/`. Dist location is in local. That means it cannot do `C:/Users/user/Documents/project/mcpy/dist` but instead `./dist/`.

**WARNING: Files inside dist will get deleted.**

### Project base path
The default is `./mcpy/`. Any Mcpy files that are inside the project base will be generated in the dist path.

### Tabbing style
The default is 4 spaces. Do use the proper tabbing otherwise the compiler will not compile MCPY to mcfunction correctly.

### Keep comment
The default is false.

### Keep the unused obfuscated string
The default is false. If `keep_unused_obfuscated_string` in `user_settings.json` is true then it will keep any unused obfuscated string from `obfuscated_data.json`, if it is false it will automatically remove any unused obfuscated string from obfuscated_data.json.