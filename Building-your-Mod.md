Make sure you have an [AssetBundle](https://github.com/Feen801/AssetModTemplate/wiki/Creating-an-AssetBundle) in the game if your mod uses any custom assets.

In the Visual Studio project, go to Project -> AssetMod Properties. You will see may fields that you can edit. Change the "Assembly name" under Application/General, and "Product" under Package/General. You can also change "Package Version" to set a version number for your mod, or leave it at 1.0.0.

Now run Build->Build Solution.

The .dll file will be located at AssetModTemplate\bin\Debug\netstandard2.1\[Assembly name].dll. To reach this in file explorer:
![image](https://github.com/user-attachments/assets/955a0749-b23d-4771-a1d4-328786d89c23)

Copy the [Assembly name].dll file to VSXXRX PCFULL\BepInEx\plugins