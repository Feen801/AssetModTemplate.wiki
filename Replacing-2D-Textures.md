# Example 1: Eyes

## Removing hearts

If you replace the eye texture, you may find that the mood-based hearts that can appear in her eyes don't fit with what you are going for. If that is the case, it is possible to prevent them from appearing. The AssetModTemplate includes code to do this.

Look for the "DISABLE_HEARTS" flag in the plugin.cs file.

## Removing eye glow

If you replace the eye texture, you may also want to change the eye glow that occurs with the furious and mischievous moods.The AssetModTemplate includes code to disable them outright, but I haven't found a way to just change the colors yet per mood. You can edit the code that disables them in the LateUpdate function, to give a permanent glow of your choice.

Look for the "CUSTOM_GLOW" flag and the "CUSTOM_GLOW_COLOR" color in the plugin.cs file. By default it is disabled, but if enabled, the color is fully transparent resulting in no glow.

## Eye texture
If you have imported a VRM model, you can find its eye texture in its "[probabalyalongnumber].Textures" folder.

![image](https://github.com/user-attachments/assets/44b380b9-5601-48af-9ea9-c50560aa6fd8)

If you did not import a VRM model, you can modify the eye texture from the base game. If you haven't downloaded AssetStudio, you'll need to now.
* Run AssetStudioGUI.exe
* File -> Load File, VSXXRX PCFULL\Virtual Succubus_Data\level1
* Switch to the "Asset List" tab.
* Search for "F00_000_EyeIris_00"
* Export -> Selected Assets
* The eye png file will now be in a folder called "Texture2D"

I use [GIMP](https://www.gimp.org/downloads/) to edit the textures. "Colors -> Color Balance" is the easiest way to quickly change the eye color. Once you are done with it, drag it into your asset Unity project and assign it an assetbundle.
# Example 2: Skin Color

You can change the color of many in game assets without needing to extract them. I've included code int Plugin.cs to change skin and nail color in the project. If you want to change something else:
* Find the object you want to change the color of using UnityExplorer.
* Open the SkinnedMeshRenderer attached to that object.
* Look it its "materials" parameter, and find the material.
* Open the material and look at the shader parameter.
* Run AssetStudioGUI.exe
* File -> Load File, VSXXRX PCFULL\Virtual Succubus_Data\level1
* Search for the name of the shader you found in the material
* In the shader text, look for properties that relate to textures or colors.
![image](https://github.com/user-attachments/assets/2058d8ae-be1b-4c25-afa6-70b3c054f37c)
* These property names are the names you give to Material.SetColor and Material.SetTexture. See the project code for example usages.