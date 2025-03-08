# Important!!!
To ensure your assets actually render in game, you will need to create a new layer for "World" on layer 11, and set the final prefab asset to use it (once you have created the prefab). If you are asked if you want to set the layer for all children as well, choose yes.

![image](https://github.com/user-attachments/assets/37b54ba7-75de-4c62-8204-82af4f16a910)
![image](https://github.com/user-attachments/assets/a57f9fac-797e-4195-8c16-56e5e0b3e641)

# Example 1: Hair
Import a VRM model using the VRM0 tab in the toolbar, then drag it into your scene. You can find the hair model here:

![image](https://github.com/user-attachments/assets/fce56190-8af8-4887-935b-ceb09a6f4858)

Drag the hair back into your assets. This will create a hair prefab. Assign it an assetbundle. Make sure it is on layer 11.

It is very likely that the hair will not be correctly positioned the first time you load it in game.
If it is incorrect, use UnityExplorer to adjust the position of the hair until it looks correct, then copy those position values into the project code.
* Navigate to "Root/SceneContainer/Standing/SceneAnimations/Standing_Position/SuccuPosition/GirlCharacter/Root/J_Bip_C_Hips/J_Bip_C_Spine/J_Bip_C_Chest/J_Bip_C_UpperChest/J_Bip_C_Neck/J_Bip_C_Head/" in the SessionScene.

![image](https://github.com/user-attachments/assets/ab5dd5d6-abed-4bbf-9370-b44cba808784)
* Adjust the transform of the hair until it is correctly positioned. Use local position, not position.

![image](https://github.com/user-attachments/assets/70aaad6e-73a5-4fbc-a1d8-f2bf2b9f1f84)
* Put the relevant changes in the project code

![image](https://github.com/user-attachments/assets/e0172b29-f95b-4057-96ab-70a6a0ed55ff)

## Correcting Location

# Example 2: Background
I used [this modular prison pack](https://assetstore.unity.com/packages/3d/environments/dungeons/modular-prison-asset-pack-232410) to build my scene. It wasn't compatible out of the box with the Built-in render pipeline, so I had to replace some of the materials and [find a different fire effect](https://assetstore.unity.com/packages/vfx/particles/fire-explosions/procedural-fire-141496) for the torches. You will probably have an easier time if you choose a ready made scene (instead of modular assets) and find something compatible with the Built-in render pipeline, especially if you don't have experience with Unity.
![image](https://github.com/user-attachments/assets/adc7905d-6e9b-4dd1-ac73-dc2ba2c326f9)

Once you find something you like, add it to your account and then add it to your project. Go to (Menu Bar) Window -> Package Manager.

**If you don't see the asset, try clicking the refresh button in the bottom left of this window!**
![image](https://github.com/user-attachments/assets/e2503c75-d78d-4757-96c1-2a3f5a1d5f7d)
![image](https://github.com/user-attachments/assets/1fc4d086-dd60-45f9-88f6-b7f70d2bfbf1)


After using the imported prefabs to build something usable, I will save it as a new prefab into my assets. If you used a prebuilt scene, you can probably use that prefab directly.
![image](https://github.com/user-attachments/assets/8236e8ae-d3f4-42de-84e7-01111b92da8a)

Now assign it an assetbundle. Make sure it is on layer 11.

It is very likely that the background will not be correctly positioned the first time you load it in game.
If it is incorrect, use UnityExplorer to adjust the position of the background until it looks correct, then copy those position values into the project code.
Navigate to "Root/[yourbackgroundobject]" to find the background object. Asjust it the same way you adjusted hair.