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

**IMPORTANT:** Ensure your vehicle file is **lowercase only** and contains no spaces or special characters. 

![Code_4CAEGSMn4u](https://github.com/photonle/Photon-v2/assets/5350086/035d4c5c-7580-417a-bd8d-7ef64404b5bc)

Copy and paste the code below into your new file.

```lua
if (Photon2.ReloadVehicleFile()) then return end
local VEHICLE = Photon2.LibraryVehicle()

-- The readable title of your vehicle
VEHICLE.Title 		= "My Vehicle's Title"
-- The vehicle from which yours is based upon
VEHICLE.Vehicle		= "sm16fpiu"
-- The vehicle's spawn category
VEHICLE.Category 	= "My Category"
-- Your name
VEHICLE.Author		= "Me"

VEHICLE.Equipment = {
   {
      Category = "Livery",
      Options = {
         {
            Option = "Default",
            SubMaterials = {
               -- You will need to find the skin's sub-material index before utilizing this.
               -- { Id = 1, "models/wireframe" }
            }
         },
         {
            Option = "None"
         }
      }
   },
   {
      Category = "Lightbar",
      Options = {
         {
            Option = "SoundOff Signal nForce",
            Components = {
               {
                  Component = "photon_sos_nforce_48",
                  Position = Vector( 0, 0, 100 ),
                  Angles = Angle( 0, 0, 0 )
               }
            }
         },
         {
            Option = "None"
         }
      }
   },
   {
      Category = "Siren",
      Options = {
         {
            Option = "SoundOff Signal nErgy 400",
            Components = {
               {
                  Component = "siren_prototype",
                  Position = Vector( 0, 130, 50 ),
                  Angles = Angle( 0, 0, 0 ),
                  Siren = "sos_nergy400"
               }
            }
         },
         {
            Option = "None"
         }
      }
   }
}
```

Now, open Garry's Mod and find the vehicle you want yours to be based on in the spawn menu. Once you've found it, right-click and select "Copy to clipboard."

![gmod_qmSGIT6uzk](https://github.com/photonle/Photon-v2/assets/5350086/9c389bda-f594-42b0-ad50-555d21c66ac6)

In your vehicle file on VSCode, erase `enter_vehicle_name_here` and paste in the text you copied from the game.

![Code_zMB7B9okGB](https://github.com/photonle/Photon-v2/assets/5350086/a69542fa-a715-46db-a16a-6a82e32abd07)

Save your file and reload the game (by disconnecting and starting a new singleplayer game, or by using the `retry` console command.)

# 2. Spawn your new vehicle

Unless you've changed the name and category already, you should now see your vehicle in a new "My Category" vehicle category with a single vehicle with the title of "My Vehicle's Title. 

![gmod_tLlNT3HyS2](https://github.com/photonle/Photon-v2/assets/5350086/ef8d4fd3-c6dd-447e-808e-c177c8b7e0fc)

Go ahead and click the icon to spawn it in.


