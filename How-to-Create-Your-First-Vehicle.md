A more recent video demonstration is now available: [https://www.youtube.com/watch?v=0q-Hdmeu9WQ](https://www.youtube.com/watch?v=0q-Hdmeu9WQ)


***


In this tutorial you will learn how to create a new vehicle using Photon 2's Lua API.

Vehicles in Photon 2 are spawnable from the default Sandbox spawn menu, and configure lighting, sirens, skins/liveries, and decorative equipment props.

This tutorial assumes you have read and followed the [Getting Started (Creators)](https://github.com/photonle/Photon-v2/wiki/Getting-Started-(Creators)) guide. If you haven't, read that first before coming back.

I will use and provide instructions for VSCode in this tutorial. You may use any text editor you wish, but you may need to adapt some of these instructions for the equivalent features and functions of your editor.

**Note:** Sometimes the example code blocks you see won't exactly match demonstration images/gifs. This is because minor tweaks were made to the code after the images were captured/recorded. Always reference the code text blocks, not the image.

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

We will start by creating a basic vehicle without any special Photon 2 functionality. Copy and paste the code below into your newly created file.

```lua
if (Photon2.ReloadVehicleFile()) then return end
local VEHICLE = Photon2.LibraryVehicle()

-- The readable title of your vehicle
VEHICLE.Title 		= "My Vehicle's Title"
-- The vehicle from which yours is based upon
VEHICLE.Vehicle		= "vehicle_name_here"
-- The vehicle's spawn category
VEHICLE.Category 	= "My Category"
-- Your name
VEHICLE.Author		= "Me"

VEHICLE.Equipment = {}
```

Now, we need to find a normal vehicle to base this Photon 2 vehicle on. Open Garry's Mod and pull up the vehicle spawn menu. Find your desired vehicle, then right-click its icon and select "Copy to clipboard."

In this demonstration I am using Mighty's 2016 Ford Police Interceptor Utility. 

![gmod_qmSGIT6uzk](https://github.com/photonle/Photon-v2/assets/5350086/9c389bda-f594-42b0-ad50-555d21c66ac6)

In your vehicle file on VSCode, erase `enter_vehicle_name_here` and paste in the text you copied from the game.

![Code_zMB7B9okGB](https://github.com/photonle/Photon-v2/assets/5350086/a69542fa-a715-46db-a16a-6a82e32abd07)

*Save* your file and reload the game (by disconnecting and starting a new singleplayer game, or by using the `retry` console command.)

![gmod_b3Ly6fIJeP](https://github.com/photonle/Photon-v2/assets/5350086/45fca8df-d1bd-4a65-ae87-e9ce2eb53f76)


# 2. Spawn your new vehicle

Once you've loaded back in, let's make sure your the new vehicle file was successfully initialized.

Unless you've changed the name and category already, you should now see your vehicle in a new "My Category" vehicle category with a single vehicle with the title of "My Vehicle's Title."

![gmod_tLlNT3HyS2](https://github.com/photonle/Photon-v2/assets/5350086/ef8d4fd3-c6dd-447e-808e-c177c8b7e0fc)

Go ahead and click the icon to spawn it in.

![gmod_S0J6udCWLU](https://github.com/photonle/Photon-v2/assets/5350086/a3e3efd4-b151-40fc-a6e5-993c4132ef8c)

It should appear as a plain vehicle, indistinguishable from the original base vehicle. You can further confirm that Photon 2 successfully loaded the vehicle by getting in and checking for Photon's HUD information in the bottom right of your screen.

![image](https://github.com/photonle/Photon-v2/assets/5350086/09a378bf-fe88-4eec-bb6c-feb121c2ffa8)

You are able to press buttons and hear appropriate interaction sounds, but the vehicle will ultimately do nothing because it has no equipment.

## Troubleshooting
If your vehicle does not appear in the spawn menu, these are the most common causes:

**A. Invalid file name.** 
Ensure you are only using lowercase letters, numbers and underscores.

**B. Incorrect file path.** 
Verify the _exact_ spelling and order of the folders in your project's addons folder using Step 1 for reference.

**C. Lua syntax error.**
You may have accidentally pressed another key while pasting the first block of code. Erase the contents of your file and paste in the example code again.

**D. Incorrect or invalid vehicle name.**
Make sure the vehicle name you pasted in is correct. If it is, try using a different vehicle or test with `"Jeep"`.

# 3. Add a lightbar

To give your car its first piece of emergency vehicle functionality, let's add a lightbar.

As Photon 2 is still undergoing active development, there is unfortunately no component browser at the time of writing this tutorial. To browse available components, look at the [library components folder](https://github.com/photonle/Photon-v2/tree/main/lua/photon-v2/library/components) of the Photon 2 repository. The component's name is usually determined by the file name without the `.lua` extension (exceptions to this are covered later).

For example, the file `library/components/photon_sos_nforce_48.lua` has a component name of `photon_sos_nforce_48`.

Without needing to look these up yourself, here are some default lightbar components you can try:

* Whelen Liberty II: `photon_sm_liberty_ii_suv`
* SoundOff Signal nForce: `photon_sos_nforce_48`
* Federal Signal Valor: `photon_fedsig_valor_suv`
* Federal Signal Legend: `photon_fedsig_legend`
* Federal Signal Vision SLR: `photon_fedsig_visionslr`

For this tutorial, I have selected the SoundOff Signal nForce lightbar. Now, in your vehicle file, replace:

```lua
VEHICLE.Equipment = {}
```

With the code below:

```lua
VEHICLE.Equipment = {
   -- This is an equipment category. You can make categories for anything you want,
   -- but we're just working on the lightbar right now.
   {
      Category = "Lightbar",
      -- Options are different choices within the Lightbar category. We're starting off 
      -- with just a single option.
      Options = {
         {
            -- This is simply the text that players see. It can say whatever you like.
            Option = "SoundOff Signal nForce",
            Components = {
               {
                  -- Lightbar component name
                  Component = "photon_sos_nforce_48",
                  -- The X, Y, Z coordinates of the lightbar
                  Position = Vector( 0, 0, 100 ),
                  -- The pitch, yaw, and roll angle of the lightbar
                  Angles = Angle( 0, 0, 0 ),
                  -- The physical scale of the model. Values greater than one scale up, 
                  -- values less than one scale down.
                  Scale = 1,
               }
            }
         }
      }
   },
}
```

To apply these changes, simply save the file. You should see the lightbar suddenly appear and floating above your car.

![Code_8v04uyYseL](https://github.com/photonle/Photon-v2/assets/5350086/8c1206c9-5ca7-4751-a22f-698f8113b0ad)

# 4. Position the lightbar
To properly place and align the lightbar with the vehicle, we typically need to adjust three properties: the vector position, the orientation angles, and the size.

## Position
The position uses a vector for X, Y and Z coordinates. This corresponds to three directions: left-right, forward-backward, and up-down. Change the individual numbers in the `Position` vector and save the file. Notice where and how the lightbar moves.

![Code_VYxD4kAbnW](https://github.com/photonle/Photon-v2/assets/5350086/1a60c4c2-4c33-4275-89d3-c03ec2f9af56)

## Angles
The orientation is determined by three different angles: the pitch (point up-down), yaw (face left-right), roll (rotate left-right). Note that the exact effect of these individual numbers will change depending on the lightbar's model orientation.

![Code_elpQFyViUL](https://github.com/photonle/Photon-v2/assets/5350086/d869e730-e999-442f-b6a4-a297b7d70cff)

## Scale
The scale affects how large the model is. By default, the scale is always 1 (which is 100%). Due to arbitrary differences in how the lightbar models and vehicle models were made, it is common to need to slightly increase or decrease the scale so it is proportionally realistic.

![Code_2bD5bQ1F33](https://github.com/photonle/Photon-v2/assets/5350086/845405fb-ff0e-46a9-b553-323fe475cb90)

## Result
Once you are acquainted with how these properties work, use them to carefully align the lightbar with the roof of the vehicle. (They are typically centered on the B-pillar, which is the divide between the driver door and passenger door.) Your end result should look similar to this:

![gmod_FL71tslmAz](https://github.com/photonle/Photon-v2/assets/5350086/b6ef135c-63b1-46f5-bac0-979c0e91baf0)

```lua
Position = Vector( 0, -10, 86.7 ),
Angles = Angle( 0, 0, 0 ),
Scale = 1.05
```

Again, beware that different lightbar models have different orientations. The position, angles and scale of one well-placed lightbar won't necessarily be same for another.

(You may also notice that the feet and strap won't fit perfectly. That's okay for now. There are more advanced techniques and options you can explore later.)

To see your new, positioned lightbar in action, simply enter the vehicle activate the lights (F key by default).

![gmod_rEEg3NXP8G](https://github.com/photonle/Photon-v2/assets/5350086/fdebe4b3-d226-4676-b617-a40c2b669dfd)

# 5. Add a siren

In Photon 2, sirens are emitted by siren speaker components. Without a siren speaker, you won't be able to hear any siren. While this is significantly different from Photon LE, it allows siren behavior to be much more flexible and customizable. But for this tutorial, we're keeping it basic.

To start, add a siren index slot by inserting the following code above `VEHICLE.Equipment = {`.

```lua
VEHICLE.Siren = { [1] = "insert_siren_here" }
```

![Code_1X06Xi0ymp](https://github.com/photonle/Photon-v2/assets/5350086/f4fda804-f78d-4735-ae6d-cedf22e2e50f)

Like with components, there is unfortunately no siren asset browser at the moment. You can look at all default sirens here or try one of the following:

* SoundOff Signal nErgy 400: `sos_nergy400`
* Federal Signal PathFinder Unitrol: `fedsig_pathfinder_unitrol`
* Federal Signal PathFinder SSP: `fedsig_pathfinder_ssp`
* Whelen Epsilon Series: `whelen_epsilon`

Once you've chosen a siren set to use, replace `insert_siren_here` with the name. For this tutorial, I have chosen `sos_nergy400`.

![Code_wLeVCbfJ9r](https://github.com/photonle/Photon-v2/assets/5350086/47f06af2-33ea-4dd1-89f2-ad478406549c)

Next, add a siren speaker using a component called `siren_prototype`, which offers generic functionality suitable for most normal emergency vehicles. For this, you will add a new equipment category below the "Lightbar" with the `siren_prototype` component configured.

```lua
VEHICLE.Equipment = {
   {
      Category = "Lightbar",
      -- This is the rest of lightbar code...
   },
   -- Siren code will go here --
}
```

Copy the block of code below in the position described above:

```lua
{
   Category = "Siren",
   Options = {
      {
         Option = "Speaker",
         Components = {
            {
               Component = "siren_prototype",
               Position = Vector( 0, 130, 50 ),
               Angles = Angle( 0, 0, 0 ),
               -- This refers to the the siren defined at VEHICLE.Siren[1]
               Siren = 1,
            }
         }
      },
   }
},
```

![Code_H72qUpalLr](https://github.com/photonle/Photon-v2/assets/5350086/026388bc-9ee3-43cc-9a2f-b2773026ad20)

Now save the file. You should see a siren speaker suddenly appear positioned forward and above the hood of your vehicle.

![Code_PTrWzmW4Re](https://github.com/photonle/Photon-v2/assets/5350086/7148d43e-e1ac-4054-953f-fb54ebc18036)

Just as you did with the lightbar, adjust the siren speaker's position to an appropriate location. This is often just behind the vehicle grille.

![Code_nZ7J1LaGCK](https://github.com/photonle/Photon-v2/assets/5350086/e1c6c5b9-aeee-4649-ad6f-e95e6a3e85d9)

