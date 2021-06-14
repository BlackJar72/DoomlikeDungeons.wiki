# What are Themes?

Themes are a simple way to create dungeon types.  Any of the default themes can be edited however you like, or even deleted (as long as there are some themes available).  You can also create your own themes, as many as you like (just copy one and make changes).  Themes are found in the _config/DLDungeonsJBG/themes_ folder (and must be there to be read).

Technically, themes function more as meta-themes -- they provide elements that the dungeon generator can select from to create a more specific theme for the dungeon being generated.

# The Theme File

The theme file has a variety of section that do different things, each with several fields.  Technically, they don't have to be in any particular order, as long as each field is labelled correctly.  Field names are not case-sensitive, but all are written as a single word (no whitespace). Date for the field follows its name and an equals ('=') sign, though the equals sign is technically optional and white space will work on its own.

## Version

This is simply the version number of the theme file format.  This is important since changes have been made and an older format may not work newer features.  You should not edit this.

## Generation (Spawning) and Type

These fields determine where the dungeons can generate as well as special feature and the kind of dungeon it represents.

### Biomes
**Biomes** lists Forge biome dictionary types where this theme can be used. This is so that they can be added to modded biome without having to know the name of the specific biome.  Note that BEACH is simply considered water and so not really used.

### NotInBiomes
**NotInBiomes** lists Forge biome types where this theme is not allowed to be used.  For example, overworld dungeons will forbit the type NETHER, since some mods add modded nether biomes with other types attached.

### BiomeWhiteList
**BiomeWhiteList** lists specific biome where it should be used by their Minecraft resource location.

### BiomeBlackList
**BiomeBlackList** lists specific biome where it should _not_ be used by their Minecraft resource location.

### Type
**Type** lists type descriptions telling what kind of dungeon it is (sort-of like my own biome dictionary for dungeons).  This is used when other mods add mobs on their own, to make sure the dungeon contains mobs that fit the theme.

Valid type descriptions include: DUNGEON, NECRO (for tomb/crypt dungeons), URBAN, FOREST, PLAINS, MOUNTAIN, SWAMP, WATER, DESERT, WASTELAND, JUNGLE, FROZEN, FIERY, NETHER, END, MUSHROOM, MAGICAL, SHADOW, and PARADISE

### Flags
**Flags** lists optional flag telling something that might be used to help generate the dungeon.  Currently, the only flags are SWAMP (which effects liquid placement) and HARD (which will cause chest loot to be treated as a level higher than normal to represent dungeon-wide challenges such being underwater or have difficult floors).

### DimensionWhitelist
**DimensionWhitelist** lists dimensions this dungeon is restricted to, mostly for dungeons intended to generate in.

### minY and maxY
**minY** and **maxY** define the lowest and highest altitude for the dungeons base floor height.  The dungeon will randomly pick a number between these to use as the Y coordinate for its rooms.

### ChestsFile
**ChestsFile** lists the chest file to use, in case a theme should generate with special loot.

## Style Elements: Dungeon Characteristics and Architecture

These fields determine how common certain architectural features occur.  
