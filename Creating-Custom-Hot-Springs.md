In 1.19.2, you can create custom Hot Springs with data packs.  
This page assumes you know how to make a data pack and how configured features and placed features work.  
If you don't, take a look at these:  
https://minecraft.fandom.com/wiki/Data_pack  
https://minecraft.fandom.com/wiki/Custom_feature
# Configured Feature
### How Does It Work?
To create the random shapes of lakes, minecraft creates a bunch of overlapping spheres and excavates them.  
Then, any blocks excavated below a certain height from the bottom of the bounding box are filled with the liquid.  
The spheres aren't perfect spheres and are squashed horizontally and/or vertically - so they're technically "spheroids".  
Spheres are placed randomly within the bounding box. You can choose how many spheres there are and what size they are in the horizontal and vertical directions.  
You can also set the spheres to change diameter at a certain level of the bounding box, which is used to create the [Wellspring](https://github.com/connor135246/Simply-Hot-Springs/wiki/Hot-Spring-Types#wellsprings) features.
### [Configuration](https://github.com/connor135246/Simply-Hot-Springs/blob/1.19.2/src/main/java/connor135246/simplyhotsprings/common/world/gen/feature/HotSpringsConfiguration.java)
* `Feature` _type_  
Use "simplyhotsprings:hot_springs".
* `BlockStateProvider` _fluid_  
The block that will fill the hot spring.
* `int` _feature_size_xz_  
The horizontal size of the hot spring feature bounding box. Must be between 3 and 31.  
  > Important: if you set this value to be greater than 16, your placed feature should not offset its x/z coordinates (for example, using the "minecraft:in_square" placement). This is because features are only supposed to modify blocks in a 3x3 chunk area.
* `int` _feature_size_y_  
The vertical size of the hot spring feature bounding box. Must be between 3 and 63.  
* `int` _fluid_level_  
The height of the fluid, from the bottom of the bounding box.  
If it's zero, there won't be a fluid.  
If it's negative, the fluid will be generated from the top and count downward instead. This is generally only appropriate if the fluid is a gas that flows up instead of down.  
* `int` _solid_check_below_level_  
Ensures there is a solid base for the fluid below this height.  
If there would be holes that would spill the fluid out, the hot spring won't generate. Usually, this should be 1 above the _fluid_level_.  
If it's zero, there won't be any checks for leaks.  
If it's negative, the check will be from the top and count downward instead. This is generally only appropriate if the fluid is a gas that flows up instead of down.
* `IntProvider` _spheres_  
The number of spheres that will be used to make a hot spring. Maximum: 100.
* `FloatProvider` _sphere_diameter_xz_  
The range of possible diameters a sphere can have in the horizontal directions.
* `FloatProvider` _sphere_diameter_y_  
The range of possible diameters a sphere can have in the vertical direction.
* `float` _sphere_padding_xz_  
Sphere padding on the sides. Reduces randomness by keeping the center of the sphere closer to the center of the bounding box.  
You probably don't want this value to be greater than: `feature_size_xz - (sphere_diameter_xz / 2 + 1)`  
Otherwise, spheres may be cut off on the sides of the bounding box.  
* `float` _sphere_padding_y_  
Sphere padding on the top and bottom. Reduces randomness by keeping the center of the sphere closer to the center of the bounding box.  
You probably don't want this value to be greater than: `feature_size_y - (sphere_diameter_y / 2 + 1)`  
Otherwise, spheres may be cut off on the sides of the bounding box.  
* **Optional** `FloatProvider` _sphere_diameter_xz_extra_  
Optional. If omitted, defaults to 0.  
If non-zero, the amount to change the horizontal sphere diameter when it's below _sphere_diameter_xz_extra_below_level_. May be positive or negative.
* **Optional** `IntProvider` _sphere_diameter_xz_extra_below_level_  
Optional. If omitted, defaults to 0.  
If non-zero, spheres with centers below this level in the bounding box will have their sphere diameter changed by _sphere_diameter_xz_extra_.  
If it's negative, the check will be from the top and count downward instead.
* **Optional** `BlockStateProvider` _barrier_  
Optional. If present, this is the block that will surround the hot spring.  
Works like the stone that surrounds vanilla lava lakes - it always replaces blocks touching the fluid, and has a 50% chance of replacing blocks not touching the fluid.  
Note that it's slightly different from lava pool stone in that the block state is sampled each time it wants to be placed, instead of just once at the start.  
* **Optional** `HolderSet<PlacedFeature>` _additional_placed_features_  
Optional. If present, these are additional placed features that will be placed after the hot spring.  
The position passed to the additional placed features is at the bottom-north-west corner of the hot spring.  
  > Important: the "minecraft:biome" placement cannot be used in placed features that are referenced from other configured features!
### Examples
You can find examples [here](https://github.com/connor135246/Simply-Hot-Springs/tree/1.19.2/src/main/resources/data/simplyhotsprings/worldgen/configured_feature). You can test these in-game using `/place feature`.  

# Placed Feature
The position passed to the hot springs feature by its placement will be horizontally in the north-west corner and vertically in the middle of the bounding box. So it's important to consider your _feature_size_y_ and _solid_check_below_level_ when making your placed features. If the feature is tall, you may have use a vertical offset.  
Another factor to consider is rarity. If your feature is very large, you may not have to set the rarity filter very high since its hefty space requirements will cause it to be even rarer than it should be.
### [Ceiling Aware Heightmap Placement](https://github.com/connor135246/Simply-Hot-Springs/blob/1.19.2/src/main/java/connor135246/simplyhotsprings/common/world/gen/placement/CeilingAwareHeightmapPlacement.java)
Simply Hot Springs adds a new placement type called the Ceiling Aware Heightmap Placement. This placement behaves similarly to a normal "minecraft:heightmap" placement. However, if it finds itself in a dimension with a bedrock ceiling, it will move down and find the next surface below the ceiling.
* `Placement` _type_  
Use "simplyhotsprings:ceiling_aware_heightmap".
* `Heightmap.Types` _heightmap_  
Accepts the same values as "[minecraft:heightmap](https://minecraft.fandom.com/wiki/Custom_feature#heightmap)".
* `IntProvider` _roof_offset_  
If the dimension has a ceiling, the y position will be moved down by this amount before searching for a new surface.
* **Optional** `VerticalAnchor` _max_height_if_below_roof_  
Optional. If omitted, defaults to the top of the world.  
If the dimension has a ceiling and the y position is above this height, the y position will be set to this height before using the _roof_offset_.
* **Optional** `VerticalAnchor` _min_height_  
Optional. If omitted, defaults to the bottom of the world.  
If the y position ends up below this height, the placement is skipped.
### Examples
You can find examples [here](https://github.com/connor135246/Simply-Hot-Springs/tree/1.19.2/src/main/resources/data/simplyhotsprings/worldgen/placed_feature).  

# Biome Modifier
Use [biome modifiers](https://forge.gemwire.uk/wiki/Biome_Modifiers) to add placed feautes to biomes.  
Instead of using one of Forge's built-in biome modifiers, it's recommended to use the Simply Hot Springs biome modifier to add your hot springs to biomes. This will make your modifier show up in the [command](https://github.com/connor135246/Simply-Hot-Springs/wiki/Command-(1.19.2)), so you can easily test which biomes it shows up in.
### [Add Hot Springs](https://github.com/connor135246/Simply-Hot-Springs/blob/1.19.2/src/main/java/connor135246/simplyhotsprings/common/world/gen/AddHotSpringsBiomeModifier.java)
* `BiomeModifier` _type_  
Use "simplyhotsprings:add_hot_springs".
* `HolderSet<PlacedFeature>` _hot_springs_  
The placed features to be added.  
Accepts a placed feature id, [list of placed feature ids], or #namespace:feature_tag.
* `HolderSet<Biome>` _biomes_  
The biomes.  
Accepts a biome id, [list of biome ids], or #namespace:biome_tag.
* `boolean` _is_blacklist_  
Whether _biomes_ is a blacklist.  
If false, hot springs will be added to all the biomes in _biomes_.  
If true, hot springs will be added to all the biomes NOT in _biomes_.
* **Optional** `GenerationStep.Decoration` _step_  
Optional. If omitted, defaults to "lakes".  
The generation step the features will be generated in.  
### Examples
You can find examples [here](https://github.com/connor135246/Simply-Hot-Springs/tree/1.19.2/src/main/resources/data/simplyhotsprings/forge/biome_modifier). [You can enable or disable these in the config](https://github.com/connor135246/Simply-Hot-Springs/wiki/Hot-Spring-Types).