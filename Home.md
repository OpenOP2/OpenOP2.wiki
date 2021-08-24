Welcome to the OpenOP2 wiki!

This page documents some things necessary to get you working with OpenOP2.

- [Getting started with git and Github](Getting-started-with-git-and-Github)
- [Importing Outpost 2 maps](Importing-Outpost-2-maps)
- [Generating rules and sequences from Outpost 2 groups](Generating-rules-and-sequences-from-Outpost-2-groups)
- [Case Study - Turning the Earthworker from an Example Vehicle into an OpenOP2 Vehicle](Case-Study---Turning-the-Earthworker-from-an-Example-Vehicle-into-an-OpenOP2-Vehicle)
- [Creating a release](Creating-a-release)

Information on modding OpenRA can be found at the [OpenRA wiki](https://github.com/OpenRA/OpenRA/wiki).

You'll also want to bookmark the [OpenRA traits page](https://docs.openra.net/en/latest/release/traits/).

There's also info available at the [OpenRAModSDK wiki](https://github.com/OpenRA/OpenRAModSDK/wiki).

### Tips on modding

- [grepWin](https://tools.stefankueng.com/grepWin.html) can really come in handy searching in all the mod yaml for where something is referenced.
- [Notepad++](https://notepad-plus-plus.org/downloads/) is a must. Ensure you enable displaying whitespace when working with yaml by going to View --> Show Symbol --> Show White Space and TAB.
- You can run the code in debug mode if you download [Visual Studio Community](https://visualstudio.microsoft.com/vs/community/). Open `OpenOP2.sln` in Visual Studio, and change the launch settings for the `OpenOP2` project to something like:

```
Exe:
engine\bin\OpenRA.exe

Arguments:
Game.Mod=openop2 Engine.EngineDir=".." Engine.ModSearchPaths=../../mods,../mods

Working directory:
<path-to>/OpenOP2/engine/bin
```

Then you can launch the game in debug mode in Visual Studio by pressing Play.