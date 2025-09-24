# Installation

The latest build version of the plugin can be found on modrinth: [SkyboxEngine](https://modrinth.com/plugin/skyboxengine/versions)  
  
Additionally, SkyboxEngine requires packetevents to run so you need to place that in your plugins folder too.

# Config

The plugin will create a config file after the first start, this can be used to edit most of the plugin properties and register new skybox effects.

## Prefix
At the top you can define a custom message prefix to use for the plugin and toggle whether some debug messages are printed. The prefix supports Mini-Message formatting.

## Skybox Registry

This is the main section of the config and the place where you add all your skyboxes.  
Each Skybox Entry consists of a name as well a minecraft namespaced item model key.

The format for an entry is:
```yml
skyboxRegistry:
  skyboxname1:
    skyboxId: packnamespace:modelkey
  skyboxname2:
    skyboxId: packnamespace:modelkey2
  skyboxname3:
    skyboxId: packnamespace:modelkey3
```

### Flags
Flags allow you to define options for each skybox or enable some additional data that gets sent to the shader.
This currently only supports daytime but more are planned.
```yml
skyboxRegistry:
  skyboxname:
    skyboxId: packnamespace:modelkey
    flags:
      encodePreciseTime: true
```

`encodeTime` Uses one color channel to allow for a maximum of 256 daytime values or one for a bit less than every 5 seconds.
`encodePreciseTime` Uses two color channels instead to allow for much more precise time values. This will give you one tick precision in daytime.

## Default Skybox
Here you can define a skybox that will always be active if no other is selected. This is optional and will do nothing if left empty.
The value value should be the same as one of the skybox names defined in the skybox registry. 

## Dimension Skyboxes

If you want certain skyboxes to be always active while the player is in a specific dimension, you can add them here.
Each dimension can have one associated skybox name.
The format is as follows:
```yml
dimensionSkyboxes:
  dimensionnamespace:dimensionkey: skyboxname
```
This is an example from the SkyboxTemplate pack:
```yml
dimensionSkyboxes:
  minecraft:overworld: texture
  minecraft:the_end: vortex
```
Dimensions provided by a plugin or datapack work too, just replace the `minecraft` namespace with the plugin or datapack one.  
The current dimension key can be viewed in the F3 screen.

## Biome Skyboxes
Works the same way as dimension skyboxes but allows you to define a skybox for specfic biomes instead.  
Each key should be a valid biome key such as `minecraft:forest`.  
Similarly, Biomes provided by a plugin or datapack also work, just replace the `minecraft` namespace with the plugin or datapack one again.  
You can also always view the biome key of your current biome in the F3 screen.

`biomeCheckInterval` Defines the Time in ticks between checking whether the player has entered a new biome.

## Priorities
This section allows you to change the priorities used by builtin functions such as biome skyboxes. You can usually leave these at the default values but can be useful when working with lots of skyboxes and different priorities. 
A smaller number means that the skybox will be shown above skyboxes with a higher number, 1 being the strongest possible priority.