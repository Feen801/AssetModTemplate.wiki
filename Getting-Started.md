# Unity
1. Download the [Unity Hub](https://unity.com/download)
2. Sign in or create an account
3. Download Unity 2022.3.8f1 from the [Unity download archive](https://unity.com/releases/editor/archive)
4. Create a new project with editor version 2022.3.8f1, with the "3D (Built-in Render Pipeline)" template. This project is where you will edit and package custom assets.

### AssetBundles
[Read how to setup, create, and use assetbundles here](https://github.com/Feen801/AssetModTemplate/wiki/Creating-an-AssetBundle)

# Visual Studio
1. Download and install [Visual Studio](https://visualstudio.microsoft.com/vs/) community 2022
   * During setup, install the ".NET desktop development" workload
2. Download the latest [.NET SDK](https://dotnet.microsoft.com/en-us/download)
3. Run Visual Studio and choose "Clone a repository" to create a new project
   * Use "https://github.com/Feen801/AssetModTemplate.git" as the repository location
4. Once the project loads, you should be able to run Build->Build Solution without getting any errors

Take a look at [Building your Mod](https://github.com/Feen801/AssetModTemplate/wiki/Building-your-Mod) for information about how to apply it to the game.

# BepInEx and UnityExplorer
1. Install [BepInEx](https://docs.bepinex.dev/master/articles/user_guide/installation/unity_mono.html) into Virtual Succubus
2. Download [UnityExplorer](https://github.com/yukieiji/UnityExplorer/releases/tag/v4.12.2) "UnityExplorer.BepInEx6.Unity.Mono.zip" and put the "sinai-dev-UnityExplorer" folder in "BepInEx/plugins"

# AssetStudio (Optional)
**This is only necessary if you want to extract and modify base game assets.**
1. Download and extract [AssetStudio](https://github.com/zhangjiequan/AssetStudio)

# Obtaining Assets
### Importing VRM models
It is useful to obtaining assets like eye textures and hair models from existing models. Virtual Succubus uses a VRM modeled character, so it will generally be easier to import assets from other VRM characters.
You can find obtain VRM assets for characters from models on [VRoid Hub](https://hub.vroid.com/en?lang=en) (please make sure the "Can you use this model?" section of a models page says "YES" and is allowed for your usage.)
You need to install a [UniVRM](https://github.com/vrm-c/UniVRM/releases), a Unity plugin, to support VRM models. 

### Other Assets
You can get other assets from the [Unity asset store](https://assetstore.unity.com). Most cost money, but there is plenty of free stuff. Check if any asset you choose has compatibility with the "Built-in" render pipeline. If not, it may still be possible to use it, but you will need to make some changes.

# Making the Mod
Look through the Plugin.cs file in the project, and read the guides for [3D objects](https://github.com/Feen801/AssetModTemplate/wiki/Adding-or-Replacing-3D-Objects) and [2D textures](https://github.com/Feen801/AssetModTemplate/wiki/Replacing-2D-Textures)