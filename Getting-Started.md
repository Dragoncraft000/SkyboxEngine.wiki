# Installation

The latest build version of the plugin can be found on modrinth: [SkyboxEngine](https://modrinth.com/plugin/skyboxengine/versions)  
  
Additionally, SkyboxEngine requires packetevents to run so you need to place that in your plugins folder too.

# Config

The plugin will create a config file after the first start, this can be used to edit most of the plugin properties and register new skybox effects.
On the first startup the config will include registered syboxes for all the effects from [SkyboxTemplate](https://github.com/Dragoncraft000/SkyboxTemplate).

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

### Tint Providers
Tint Providers allow you to enable some additional data that gets sent to the shader.

**Currently Available Tint Providers**  
`daytime` Uses two color channels to encode the current time in ticks since the start of the day. This will give you one tick precision in daytime.  
`basic_daytime` *[Obsolete]* Uses just one color channel instead to allow for a maximum of 256 daytime values or one for a bit less than every 5 seconds.   
`playerheight` Uses all three color channels to encode the precise player position accurate down to 0.01 blocks for values from y=-82.000 to y=82.000.
`combined_time_height` Encodes both the basic daytime as well as a slightly less accurate player height into the tint color at once.

More Tint Providers are planned and you can also define your own ones through the api.

**Example Configuration:**
```yml
skyboxRegistry:
  skyboxname:
    skyboxId: packnamespace:modelkey
    tintProvider: daytime
      encodePreciseTime: true
```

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