# Biomes O' Plenty Generation Info
Biomes O' Plenty (BOP) already has Hot Springs in 1.12.2, so if all settings are default, this mod's Hot Springs won't generate. There are a couple steps you have to take to make this mod's Hot Springs generate in BOP worlds.
## v0.2.1 and later
By default, this mod's Hot Springs don't generate in BOP worlds that have BOP Hot Springs enabled (which they are by default).  

### Option 1 - Disable BOP Hot Springs
If you disable BOP Hot Springs, this mod's Hot Springs will generate.

- To disable from the world creation screen:
  1. Change the World Type to "Biomes O' Plenty".
  2. Click "Customize".
  3. Go to Page 3.
  4. Set "Hot Spring Pools" to "No".  

- To disable in an existing world:  
  1. Get an NBT editor, such as [NBT Explorer](https://github.com/jaquadro/NBTExplorer/releases).
  2. Save and close your world.
  3. Open the `level.dat` file in your world's main folder with the NBT editor.
  4. Expand the `Data` section.
  5. Set the `generatorOptions` key to `{"generateHotSprings":false}`.
  6. Save your changes.

- To disable on the dedicated server:
  1. Open the `server.properties` file.
  2. Set the `generator-settings` option to `{"generateHotSprings"\:false}`.
  3. Save your changes.

>Protip: BOP allows you to set the initial generation settings when a world is created from the world creation screen. You can turn BOP Hot Springs off by default so that you don't have to remember to turn them off every time! Simply create a file called `world.json` in `.minecraft/config/biomesoplenty` that contains `{"generateHotSprings":false}`. Note: this doesn't work on the dedicated server since generation settings are loaded from `server.properties`.

### Option 2 - Generate Anyway
Alternatively, you can set the config option "Generate Alongside Biomes O' Plenty Hot Springs" to true. This will make this mod's Hot Springs always generate, no matter if BOP Hot Springs are enabled or not. Of course, then there might be two different types of Hot Springs generating in your world.  

>Note: If you're updating from v0.2.0 to v0.2.1 or later and had "Generate in Biomes O' Plenty World Type" set to true, "Generate Alongside Biomes O' Plenty Hot Springs" will also be set to true.
## v0.2.0
By default, this mod's Hot Springs won't generate in BOP worlds at all.  

To make this mod's Hot Springs generate in BOP worlds:
1. Go to the Simply Hot Springs config.
2. Set "Generate in Biomes O' Plenty World Type" to true.

You probably will also want to disable BOP Hot Springs, so there aren't two types of Hot Springs.  

- To disable from the world creation screen:
  1. Change the World Type to "Biomes O' Plenty".
  2. Click "Customize".
  3. Go to Page 3.
  4. Set "Hot Spring Pools" to "No".  

- To disable in an existing world:  
  1. Get an NBT editor, such as [NBT Explorer](https://github.com/jaquadro/NBTExplorer/releases).
  2. Save and close your world.
  3. Open the `level.dat` file in your world's main folder with the NBT editor.
  4. Expand the `Data` section.
  5. Set the `generatorOptions` key to `{"generateHotSprings":false}`.
  6. Save your changes.

- To disable on the dedicated server:
  1. Open the `server.properties` file.
  2. Set the `generator-settings` option to `{"generateHotSprings"\:false}`.
  3. Save your changes.