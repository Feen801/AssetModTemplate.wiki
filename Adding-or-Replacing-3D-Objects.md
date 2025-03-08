# Important!!!
To ensure your assets actually render in game, you will need to create a new layer for "World" on layer 11, and set the final prefab asset to use it (once you have created the prefab). If you are asked if you want to set the layer for all children as well, choose yes.
![image](https://github.com/user-attachments/assets/37b54ba7-75de-4c62-8204-82af4f16a910)
![image](https://github.com/user-attachments/assets/a57f9fac-797e-4195-8c16-56e5e0b3e641)

# Example 1: Hair
Import a VRM model using the VRM0 tab in the toolbar, then drag it into your scene. You can find the hair model here:

![image](https://github.com/user-attachments/assets/fce56190-8af8-4887-935b-ceb09a6f4858)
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
Now set the asset bundle to your asset bundle.
![image](https://github.com/user-attachments/assets/2dd41f26-e791-469e-a126-22d2ba57ed22)