## First Steps

To add the plugin to your code, you must add it by jar. There currently is not a maven repository (coming soon). Once you have added the jar file, you must edit your plugin.yml to include ``depend: [McMines]`` or ``softdepend: [McMines]`` depending if the hook is optional or not. 

## Usage

To begin with the API, first declare the api object, `McMinesAPI mineAPI = new McMinesAPI((McMines) getServer().getPluginManager().getPlugin("McMines");`