## Configuration Format
## General
## Plugins
## WebAdmin
## Worlds
### What is world.ini?
It is possible to configure many diffent aspects of individual worlds with Cuberite. Configuration options include: 
* Changing the spawn point of a world.
* Changing the world generator, so as to change the terrain generated.
* Changing the types of plants that generate in the world.
* Changing which types of animals are allowed to spawn.
* There are many more things that can be done, and these are just examples.

All this configuration can be done through one file. It is called world.ini and can be found in each world's individual folder. When a world is first created by Cuberite, the file is filled out with default values that are fairly close to vanilla minecraft. 

The world.ini file is split into many different sections, each with a name surrounded in square brackets. For example [SpawnPosition] is a section. Each section contains configuration options related to a specific feature of Cuberite. 


### SpawnPosition

Specifies the spawn point for new players. The coordinates are absolute, in blocks, and may be fractional. If any of the values are missing, Cuberite provides a default. 

**Available Options**



Variable | Meaning | Default
---------|---------|--------
X | X coordinate of the spawn point | 32 
Y | Y coordinate of the spawn point | The height of the terrain at the point (X, Z)
Z | Z coordinate of the spawn point | 32 
 

### GameMode

This section specifies if the world is a Survival mode or a Creative mode world. An administrative in-game command may override this setting temporarily. 

**Available Options**



Variable | Meaning | Default
---------|---------|--------
GameMode | 0 means Survival mode, 1 means Creative mode. | 1 
 

### Storage

Cuberite supports several storage schemas. Note that Cuberite tries to load chunks from all storage schemas, no matter what this setting is set to. But only the storage set here will be used for saving chunks. This means that a world can be primed with MCA files from a Notchian server and still use the Compact schema for saving. 

**Available Options**



Variable | Meaning | Default
---------|---------|--------
Schema | Schema used for saving chunks. May be one of "​Default",​ "​Compact",​ "​Anvil"​ and "​Forgetful"​. See table below for their description. | Default 
CompressionFactor | How much the world files should be compressed. Lower values mean much larger file sizes, but slighly increased performance, and higher values mean slightly smaller file sizes and much lower performance. It is recommeneded just to keep with the default. | 6 

**Schema Options**



Schema | File Type | Description
-------|-----------|------------
Default | .mca | This is just an alias for Anvil at the moment. 
Anvil | .mca | Storage is compatible with other MineCraft-related tools and programs. MCA files are stored in the "​region"​ subfolder of the world folder, and a "​level.dat"​ file is generated inside the world folder. 
Compact | .pak | Native Cuberite schema that takes up a bit less space than Anvil and generally loads and saves a tiny bit faster. This schema is also cached, so it performs less Disk IO operations than Anvil (but takes up more RAM) 
Forgetful | N/A | Doesn'​t save chunks. Changes to the world are lost as soon as the chunks are unloaded, making this useful for read-only public servers. Please note that Cuberite will still load chunks using other schemas.