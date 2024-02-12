In this tutorial you will learn how to create a new vehicle using Photon 2's Lua API.

Vehicles in Photon 2 are spawnable from the default Sandbox spawn menu, and configure lighting, sirens, skins/liveries, and decorative equipment props.

This tutorial assumes you have read and followed the Getting Started guide. If you haven't, read that first before coming back.

# 1. Create a new file

Ensure Garry's Mod is open and you're loaded into a singleplayer game. Now minimize or move the window aside for now.

Browse to your custom addons folder you created during the setup tutorial. If you're on Windows, it's probably something like this:

```
C:\Program Files (x86)\Steam\steamapps\common\GarrysMod\garrysmod\addons\my-photon-2-addons\
```

Open the folder in VSCode. You can do that by right-clicking anywhere in the window in Explorer.

(If on Windows 11, click Show more options)

![explorer_DctY3O5olD](https://github.com/photonle/Photon-v2/assets/5350086/05318b03-7bba-4769-854d-7fad2223adc7)

Then click "Open with Code" to open the folder as a workspace in a new VSCode window. 

![image](https://github.com/photonle/Photon-v2/assets/5350086/0afff169-2260-41d1-8121-c9b86e23b824)

VSCode should load and you will see a window that looks like this:

![image](https://github.com/photonle/Photon-v2/assets/5350086/7de85556-f3e6-4212-b193-05f499e286eb)

Next, right-click on the `vehicles` folder and select "New File." Then give your file a name, like `schmals_vehicle.lua`.

![image](https://github.com/photonle/Photon-v2/assets/5350086/ab56deb1-9563-40c6-a669-ab4ab953dd60)
![image](https://github.com/photonle/Photon-v2/assets/5350086/0739fcfb-6580-407b-9695-ad3a4fb30205)

**IMPORTANT:** Ensure your vehicle file is **lowercase only** and contains no spaces or special characters. 

