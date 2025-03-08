# The default AssetBundle
If you want to get the base version of the template working, you will need to use this [AssetBundle file](https://fq785u71gi.ufs.sh/f/vm7iTZDJzVXupuAlXRozJ2TQm4RG6KYOacxFEsZhWANfMXUL)


# Setup AssetBundles workflow
Add the script to build AssetBundles from [this page](https://docs.unity3d.com/2022.3/Documentation/Manual/AssetBundles-Workflow.html).
Now you can add prefabs to an AssetBundle, and build the AssetBundle with (Menu Bar) Assets -> Build AssetBundles.

Adding a prefab to an AssetBundle:

![image](https://github.com/user-attachments/assets/6ae9150e-5c37-4ba9-90c8-6aef32864de8)

Built AssetBundles will be placed in Assets/AssetBundles in your project. Drag your AssetBundle (NOT the .manifest one) into "VSXXRX PCFULL\Virtual Succubus_Data\StreamingAssets". If the "StreamingAssets" folder does not exist, create it.

In the project code, the Assets/Assets.cs file shows how to load assets from an AssetBundle. Change the strings to match the names you gave your prefabs and AssetBundle.

![image](https://github.com/user-attachments/assets/4b08c2d7-8672-41b8-b8ee-716f998ea7a7)

