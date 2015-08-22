Plugins are an important method of customisation for Cuberite. There are many different first and third-party plugins available. 

Cubrite plugins are written in Lua, and interact with the server through an extensive API. They are designed to be easy to write for anyone with basic programming experience, so if existing plugins don't fill your need you can easily write your own plugins. If you want to learn how to write your own plugins, check out the guide. 

Cuberite has a [plugin repository](plugins.cuberite.org) where you can upload your plugins publicly and download plugins others have released. We will cover the use of this plugin repository in the next section. 

## Installing plugins
Installing a plugin for Cuberite is pretty easy. First you obtain a plugin, through either the [Plugins Forum](http://forum.mc-server.org/forumdisplay.php?fid=2) or some other way like coding it yourself.

Plugins can be as small as a single .lua file, however most plugins will have multiple files and therefore require their own folder.

Once you get a plugin, like the [BearHomes](http://forum.mc-server.org/showthread.php?tid=847) plugin, you should dump the folder in your Plugins folder.

Now that the files for the plugin are in place, it's time to activate it. To activate, simply add a line in the `settings.ini` file under `[Plugins]` like so

    [Plugins]
    Plugin=BearHomes

Of course, you should change the name to whatever plugin you are installing.

And you're all done :)

### Notes
For some plugins, the order in which Cuberite loads and uses all plugins might be important. Behaviour of plugins might change if you change the order they are loaded in. You should read up on the documentation of your plugins to make sure you load them in the right order otherwise they may not function correctly.

You can also use WebAdmin for plugin management operations if you're using the `Core` plugin.


## Writing a plugin
The [Lua API](http://luaapi.cuberite.org/) is all you need.