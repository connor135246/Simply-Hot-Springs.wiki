# `/simplyhotsprings` 
Subcommands:
1. `help`  
2. `locationinfo`  
3. `biomeslist`
4. `biometypes`
5. `placespring`  

Each command sets a useful value to [QueryResult](https://minecraft.fandom.com/wiki/Commands/stats).
## `help`
Explains what each subcommand does.
### Usage
* `/simplyhotsprings help locationinfo`  
* `/simplyhotsprings help biomeslist`  
* `/simplyhotsprings help biometypes`  
* `/simplyhotsprings help placespring`  
## `locationinfo`
Gives information about a location and checks whether hot springs can generate there.  
### Usage
* `/simplyhotsprings locationinfo`  
Checks your current dimension, your current biome, and whether hot springs can generate there.
* `/simplyhotsprings locationinfo <target>`  
Checks the entity's current dimension and biome, and whether hot springs can generate there.
* `/simplyhotpsrings locationinfo <x> <y> <z>`  
Checks your current dimension, the biome at the position, and whether hot springs can generate there.
* `/simplyhotsprings locationinfo <biome>`  
Checks your current dimension, the given biome, and whether hot springs can generate there.  

These are the results that are returned:
1. **The ID of the dimension.**  
You can click on this to put it in the chat box, for easy copy-pasting.
2. **The name of the biome, if hot springs can generate in this dimension.**  
You can click on this to put it in the chat box, for easy copy-pasting.
3. **The biome's Types (from Forge's [Biome Dictionary](https://github.com/MinecraftForge/MinecraftForge/blob/1.12.x/src/main/java/net/minecraftforge/common/BiomeDictionary.java#L42)), if hot springs can generate in this dimension.**  
You can click on these to put them in the chat box, for easy copy-pasting.
4. **Whether Hot Springs can generate here.**  
You can hover over this to see the explanation of why this location can or cannot have hot springs.  
### QueryResult
1 if hot springs can generate here.  
0 if hot springs can't generate here.
## `biomeslist`
Lists biomes.  
### Usage
* `/simplyhotsprings biomeslist all [<page>]`  
Lists all biomes known by Simply Hot Springs.
* `/simplyhotsprings biomeslist with [<page>]`  
Lists all biomes known by Simply Hot Springs that CAN generate hot springs.
* `/simplyhotsprings biomeslist without [<page>]`  
Lists all biomes known by Simply Hot Springs that CANNOT generate hot springs.    

You can click on the listed biomes to check their `locationinfo` for the current dimension.
### QueryResult
The resulting number of biomes.
## `biometypes`
Lists [Biome Dictionary Types](https://github.com/MinecraftForge/MinecraftForge/blob/1.12.x/src/main/java/net/minecraftforge/common/BiomeDictionary.java#L42) and their biomes.
### Usage
* `/simplyhotsprings biometypes [<page>]`  
Lists all Biome Dictionary Types.
* `/simplyhotsprings biometypes <biome_type> [<page>]`  
Lists all biomes that are in the given Biome Dictionary Type.

You can click on the listed Biome Dictionary Types to see all biomes that have that type.  
You can click on the listed biomes to check their `locationinfo` for the current dimension.
### QueryResult
The resulting number of Biome Dictionary Types or biomes.
## `placespring`
Generates a hot spring.
### Usage
* `/simplyhotsprings placespring [<x> <y> <z>]`  
Attempts to generate a hot spring centered at the position.   

Moves 8 blocks north and 8 blocks west of the given position. Then, if the block is air, moves down until it finds the next solid block and generates the hot spring there.  
May fail if there is a liquid in the way that would spill into the hot spring, or if there aren't enough solid blocks to hold the water. Also fails if the position isn't at least 5 blocks above y=0.
### QueryResult
1 if a hot spring was generated.  
0 if a hot spring wasn't generated.