## Left4TAS Wiki

All modules and various tools are described here

And some stuff also


## Modules

> [Client](https://github.com/r47t/Left4TAS/wiki/Client)

> [Server](https://github.com/r47t/Left4TAS/wiki/Server)

> [Engine](https://github.com/r47t/Left4TAS/wiki/Engine)

> [VGUI](https://github.com/r47t/Left4TAS/wiki/VGUI)

> [VScript](https://github.com/r47t/Left4TAS/wiki/VScript)

> [VSTDLib](https://github.com/r47t/Left4TAS/wiki/VSTDLib)

## Callbacks

See callbacks page [here](https://github.com/r47t/Left4TAS/wiki/Callbacks)

## Loading plugin

The binary file is Valve Server Plugin that can be loaded freerly in the game (it's recommended to use `-insecure` launch option, because game won't let you load the plugin)

There're two ways to load the plugin:
1. Using the console command `plugin_load <path>`. Place the file in ***Left 4 Dead 2/left4dead2/*** folder and type in console the following: `plugin_load left4tas`, or you can place that command in **autoexec.cfg** config for auto execution, also you can use it in launch options: `+plugin load <path>`

2. Using the special file extension `.vdf`. Create the file with extension *.vdf* (name doesn't matter), open it and place the text below:
```
"Left4TAS"
{
	"file"	"left4tas"
}
```
After that place file in ***Left 4 Dead 2/left4dead2/addons/*** folder and the plugin in ***Left 4 Dead 2/left4dead2/*** folder

## Example

In the project files you can see `checkout` folder, it contains tests for some maps. You can look at scripts/configs I wrote and use it

In file tas_load_plugin.cfg contained 2 binds: first to start script, second to stop all actions