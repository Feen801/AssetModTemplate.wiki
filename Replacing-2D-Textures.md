# Example 1: Eyes

## Removing hearts

If you replace the eye texture, you may find that the mood-based hearts that can appear in her eyes don't fit with what you are going for. If that is the case, it is possible to prevent them from appearing. The AssetModTemplate includes code to do this.

Look for the "DISABLE_HEARTS" flag in the plugin.cs file.

## Removing eye glow

If you replace the eye texture, you may also want to change the eye glow that occurs with the furious and mischievous moods.The AssetModTemplate includes code to disable them outright, but I haven't found a way to just change the colors yet per mood. You can edit the code that disables them in the LateUpdate function, to give a permanent glow of your choice.

Look for the "CUSTOM_GLOW" flag and the "CUSTOM_GLOW_COLOR" color in the plugin.cs file. By default it is disabled, but if enabled, the color is fully transparent resulting in no glow.

## Eye texture
If you have imported a VRM model, you can find its eye texture in its "###...###.Textures" folder.

![image](https://github.com/user-attachments/assets/44b380b9-5601-48af-9ea9-c50560aa6fd8)

If you did not import a VRM model, you can modify the eye texture from the base game. If you haven't downloaded AssetStudio, you'll need to now.
* Run AssetStudioGUI.exe
* File -> Load File, VSXXRX PCFULL\Virtual Succubus_Data\level1
* Switch to the "Asset List" tab.
* Search for "F00_000_EyeIris_00"
* Export -> Selected Assets
* The eye png file will now be in a folder called "Texture2D"

I use [GIMP](https://www.gimp.org/downloads/) to edit the textures. "Colors -> Color Balance" is the easiest way to quickly change the eye color.
# Example 2: Skin Color

To change the skin texture, you will need to extract the existing one from the game and edit it in an image editor. If you haven't downloaded AssetStudio, you'll need to now. I have not tried to use a skin texture from a VRM model, but that may also work.

NOTE: You _might_ be able to get away with just changing the color values of the texture object, but it likely won't look very good.

* Run AssetStudioGUI.exe
* File -> Load File, VSXXRX PCFULL\Virtual Succubus_Data\level1
* Switch to the "Asset List" tab.
* Search for "DarkRedBaseSkinSprite"
* Export -> Selected Assets
* The red skin png file will now be in a folder called "Texture2D"

I use [GIMP](https://www.gimp.org/downloads/) to edit the textures. "Colors -> Color Balance" and "Colors -> Hue-Chroma" are the easiest way to quickly change the skin color.