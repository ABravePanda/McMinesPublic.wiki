## First Steps

To add the plugin to your code, you must add it by jar. There currently is not a maven repository (coming soon). Once you have added the jar file, you must edit your plugin.yml to include ``depend: [McMines]`` or ``softdepend: [McMines]`` depending if the hook is optional or not. 

## Usage

To begin with the API, first declare the api object, `McMinesAPI mineAPI = new McMinesAPI((McMines) getServer().getPluginManager().getPlugin("McMines");`
Now you can view all the available functions by looking at the autocomplete with `minesAPI.(usage)`.

## Events

McMines throws a few custom events,
* MineBlockBreakEvent - Thrown when a block inside a mine has been broken
* MineResetEvent - Thrown when a mine has been reset
* MineCreateEvent - Thrown when a mine has been created