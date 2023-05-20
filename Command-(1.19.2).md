# `/simplyhotsprings` 
Subcommands:
1. `help`  
2. `locationinfo`  
3. `biomeslist`  
4. `biometags`  

Each command returns a useful [result](https://minecraft.fandom.com/wiki/Commands/execute#Store_subcommand).  

## `help`
Explains what each subcommand does.
### Usage
* `/simplyhotsprings help locationinfo`  
* `/simplyhotsprings help biomeslist`  
* `/simplyhotsprings help biometags`  
* `/simplyhotsprings help place` - Tells you about `/place feature`.   

## `locationinfo`
Gives information about a biome and checks whether Hot Springs can generate there.  
### Usage
* `/simplyhotsprings locationinfo`  
Checks your current biome and whether Hot Springs can generate there.
* `/simplyhotsprings locationinfo <target>`  
Checks the entity's current biome and whether Hot Springs can generate there.
* `/simplyhotpsrings locationinfo <pos>`  
Checks the biome at the position and whether Hot Springs can generate there.
* `/simplyhotsprings locationinfo <biome>`  
Checks the given biome and whether Hot Springs can generate there.

These are the results that are returned:
1. **The name of the biome.**  
You can click on this to put it in the chat box, for easy copy-pasting.
2. **The biome's tags.**  
You can click on these to put them in the chat box, for easy copy-pasting.
3. **All enabled kinds of Hot Springs and whether they can generate here.**  
You can hover over these to see the explanation of why this biome can or cannot have these Hot Springs.  

### Result
The number of different kinds Hot Springs that can generate here.  

## `biomeslist`
Lists biomes. If no Hot Springs are enabled, it fails.  
### Usage
* `/simplyhotsprings biomeslist all [<page>]`  
Lists all biomes known by Simply Hot Springs.
* `/simplyhotsprings biomeslist with <modifier> [<page>]`  
Lists all biomes known by Simply Hot Springs that CAN generate the given kind of Hot Springs.
* `/simplyhotsprings biomeslist without <modifier> [<page>]`  
Lists all biomes known by Simply Hot Springs that CANNOT generate the given kind of Hot Springs.    

You can click on the listed biomes to check their `locationinfo`.  

### Result
The resulting number of biomes.  

## `biometags`
Lists biome tags and their biomes.
### Usage
* `/simplyhotsprings biometags [<page>]`  
Lists all biome tags.
* `/simplyhotsprings biometags <biome_tag> [<page>]`  
Lists all biomes that are in the given biome tag.

You can click on the listed biome tags to see all biomes that have that tag.  
You can click on the listed biomes to check their `locationinfo`.  

### Result
The resulting number of biome tags or biomes.  

# `/place feature <configured_feature>`
There are various configured Hot Spring examples under the "simplyhotsprings" namespace.  
You can place [the different types of Hot Springs from the config](https://github.com/connor135246/Simply-Hot-Springs/wiki/Hot-Spring-Types) as well as a couple others.  
If the feature fails to place, make sure you have enough solid blocks around you. The wellspring features require you to be ~15-20 blocks underground to have enough space.