# `/simplyhotsprings` 
Subcommands:
1. `locationinfo`  
2. `biomeslist`
## `locationinfo`
Tells you three pieces of information about a biome.
1. **The name of the biome.**  
You can click on this to put it in the chat box, for easy copy-pasting.
2. **The biome's types (from Forge's [`BiomeDictionary`](https://github.com/MinecraftForge/MinecraftForge/blob/1.16.x/src/main/java/net/minecraftforge/common/BiomeDictionary.java)).**  
You can click on this to put it in the chat box, for easy copy-pasting.
3. **Whether Hot Springs can generate there.**  
You can hover over this to see the explanation of why this biome can or cannot have Hot Springs.  

If you run it without any options, it will check your current biome.  
If you give it a player selector, it will check that player's current biome.  
If you give it a position, it will check the biome at that position.  
If you give it a biome name, it will check that biome.  

## `biomeslist`
Lists biomes.  
There are three subcommands:
1. **`all`**  
Lists all biomes known by Simply Hot Springs.
2. **`with`**  
Lists all known biomes that CAN generate Hot Springs.
3. **`without`**  
Lists all known biomes that CANNOT generate Hot Springs.  

You can click on the listed biomes to check their `locationinfo`.