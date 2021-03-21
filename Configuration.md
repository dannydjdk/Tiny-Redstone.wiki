## Server Configs

There are currently 2 configurable options available:

### Torch Lighting (torch_light)

Set this to "true" if you want redstone torches to output light similarly to how Tiny Redstone Lamps do. The default is false.

### Blueprint Import/Export (json_blueprint)

Set this to false if you want to disable the blueprint import/export to JSON file feature. The default is true.

#### A note about config files

In 1.16.*, server side configs are stored inside the world file in a folder called serverConfig.
You will not find this config file until you create a world.
If you want your config changes to apply to all worlds in a pack, you need to copy it from the
world/serverConfig folder to the defaultconfigs folder at the Minecraft instance root.