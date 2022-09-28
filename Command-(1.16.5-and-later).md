# `/simplyhotsprings` 
Subcommands:
1. `help`  
2. `locationinfo`  
3. `biomeslist`
4. `biometypes`
5. `placespring`  

Each command returns a useful [result](https://minecraft.fandom.com/wiki/Commands/execute#Store_subcommand).
## `help`
Explains what each subcommand does.
### Usage
* `/simplyhotsprings help locationinfo`  
* `/simplyhotsprings help biomeslist`  
* `/simplyhotsprings help biometypes`  
* `/simplyhotsprings help placespring`  
## `locationinfo`
Gives information about a biome and checks whether hot springs can generate there.  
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
2. **The biome's Types (from Forge's Biome Dictionary ([1.16](https://github.com/MinecraftForge/MinecraftForge/blob/1.16.x/src/main/java/net/minecraftforge/common/BiomeDictionary.java#L32), [1.18](https://github.com/MinecraftForge/MinecraftForge/blob/1.18.x/src/main/java/net/minecraftforge/common/BiomeDictionary.java#L40))).**  
You can click on these to put them in the chat box, for easy copy-pasting.
3. **Whether Hot Springs can generate here.**  
You can hover over this to see the explanation of why this biome can or cannot have Hot Springs.  
### Result
1 if Hot Springs can generate here.  
0 if Hot Springs can't generate here.
## `biomeslist`
Lists biomes.  
### Usage
* `/simplyhotsprings biomeslist all [<page>]`  
Lists all biomes known by Simply Hot Springs.
* `/simplyhotsprings biomeslist with [<page>]`  
Lists all biomes known by Simply Hot Springs that CAN generate Hot Springs.
* `/simplyhotsprings biomeslist without [<page>]`  
Lists all biomes known by Simply Hot Springs that CANNOT generate Hot Springs.    

You can click on the listed biomes to check their `locationinfo`.
### Result
The resulting number of biomes.
## `biometypes`
Lists Biome Dictionary Types ([1.16](https://github.com/MinecraftForge/MinecraftForge/blob/1.16.x/src/main/java/net/minecraftforge/common/BiomeDictionary.java#L32), [1.18](https://github.com/MinecraftForge/MinecraftForge/blob/1.18.x/src/main/java/net/minecraftforge/common/BiomeDictionary.java#L40)) and their biomes.
### Usage
* `/simplyhotsprings biometypes [<page>]`  
Lists all Biome Dictionary Types.
* `/simplyhotsprings biometypes <biome_type> [<page>]`  
Lists all biomes that are in the given Biome Dictionary Type.

You can click on the listed Biome Dictionary Types to see all biomes that have that type.  
You can click on the listed biomes to check their `locationinfo`.
### Result
The resulting number of Biome Dictionary Types or biomes.
## `placespring`
Generates a Hot Spring.
### Usage
* `/simplyhotsprings placespring [<pos>]`  
Attempts to generate a Hot Spring centered at the position. 

Moves 8 blocks north and 8 blocks west of the given position. Then, if the block is air, moves down until it finds the next solid block and generates the Hot Spring there.  
May fail if there is a liquid in the way that would spill into the Hot Spring, or if there aren't enough solid blocks to hold the Hot Spring Water. Also fails if the position isn't at least 5 blocks above the bottom of the world.
### Result
1 if a Hot Spring was generated.  
0 if a Hot Spring wasn't generated.