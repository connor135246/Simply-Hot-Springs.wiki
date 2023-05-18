There are some differences between each version of Simply Hot Springs.  
# Config vs. Datapacks
In the 1.12.2, 1.16.5, 1.18.1, and 1.18.2 versions these settings are controlled in the config:
* Hot Spring generation chance  
* Hot Spring allowed biomes, using Forge's Biome Dictionary ([1.12](https://github.com/MinecraftForge/MinecraftForge/blob/1.12.x/src/main/java/net/minecraftforge/common/BiomeDictionary.java#L42), [1.16](https://github.com/MinecraftForge/MinecraftForge/blob/1.16.x/src/main/java/net/minecraftforge/common/BiomeDictionary.java#L32), [1.18](https://github.com/MinecraftForge/MinecraftForge/blob/1.18.x/src/main/java/net/minecraftforge/common/BiomeDictionary.java#L40))  

In the 1.19.2 version, these settings are controlled with datapacks:
* Hot Spring generation chance -> change the rarity filter in the placed feature  
* Hot Spring allowed biomes, using biome tags -> change the contents of the `simplyhotsprings:hot_springs_blacklist` biome tag  

# Other Differences  
|  | 1.12.2 | 1.16.5, 1.18.1, 1.18.2, 1.19.2 |
|---|---|---|
| Hot Spring generation can be enabled or disabled per dimension | ✅ | ❌ |
| Hot Springs generate properly in dimensions with bedrock ceilings | ❌ | ✅ |
| You can fish in Hot Spring Water | ✅ | ❌ |
| Water mobs (such as Squids) spawn in Hot Spring Water | ✅ | ❌ |
| Grass grows on dirt under Hot Spring Water | ✅ | ❌ |
| Hot Spring Water drip particles are the right color | ❌ | ✅ |

[Custom Hot Springs](https://github.com/connor135246/Simply-Hot-Springs/wiki/Creating-Custom-Hot-Springs) are currently only in 1.19.2.  

Also, for 1.12.2:
- Picking up Biomes O' Plenty Hot Spring Water in a Bucket will turn it into Simply Hot Springs Hot Spring Water.
- See also: [Biomes O' Plenty Generation Info](https://github.com/connor135246/Simply-Hot-Springs/wiki/Biomes-O-Plenty-Generation-Info)
