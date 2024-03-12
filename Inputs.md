This is a reference of Photon 2's standardized inputs. While Photon 2's input scheme is fully customizable, it is recommended to use standardized inputs to maximize inter-component compatibility (as this is what default components are based on). 

# Priorities
These are the default input priorities. Inputs with higher numbers override those with lower numbers. Input priorities can be adjusted per component.

```lua
-- These are the approximate default values.

-- As they may occasionally change, the actual values can be
-- found in the lua/photon-v2/meta/base_entity.lua file.

ENT.DefaultInputPriorities = {
   ["Emergency.Cut"]            = 160,
   ["Emergency.Illuminate"]     = 150,
   ["Emergency.SceneForward"]   = 140,
   ["Emergency.SceneLeft"]      = 130,
   ["Emergency.SceneRight"]     = 120,
   ["Vehicle.Signal"]           = 110,
   ["Vehicle.Brake"]            = 100,
   ["Vehicle.Transmission"]     = 90,
   ["Emergency.Directional"]    = 80,
   ["Emergency.Auxiliary"]      = 70,
   ["Emergency.Siren2Override"] = 61,
   ["Emergency.SirenOverride"]  = 60,
   ["Emergency.Siren2"]         = 51,
   ["Emergency.Siren"]          = 50,
   ["Emergency.Warning"]        = 40,
   ["Emergency.Marker"]         = 30,
   ["Vehicle.HighBeam"]         = 20,
   ["Vehicle.Lights"]           = 10,
   ["Vehicle.Ambient"]          = 0
}
```

# `Emergency.Warning`
Use for the primary warning lights. 

* **`MODE1`** Stage 1 lighting mode. Typically a rear-facing flash pattern with minimal or no forward-facing warning lights activated. Sometimes used to steady-burn all warning lights with a very brief flash on modern setups.
* **`MODE2`** Stage 2 lighting mode. Usually flashes forward-facing warning lights. The rear patterns may be the same as mode 1 or they may flash faster.
* **`MODE3`** Stage 3 lighting mode. Often adds white flashing (including headlights) and occasionally disables any rear-facing amber lighting. Sometimes uses faster flash patterns than mode 2.

# `Emergency.Scene...`
Used for scene lighting/illumination.

## `SceneForward`
* **`ON`** Takedown lighting. Adds dedicated forward-facing white lights.
* **`FLOOD`** Flood lighting. Typically sets most or all forward-facing lights to steady-burn white and is brighter than takedown lighting.

## `SceneLeft`
* **`ON`** Left alley/left side.

## `SceneRight`
* **`ON`** Right alley/left side.

# `Emergency.Marker`
For cruise/marker lighting.

* **`ON`** Normal cruise/marker lighting mode.

# `Emergency.Directional`
For traffic advisor patterns.
* **`LEFT`** Arrow left.
* **`RIGHT`** Arrow right.
* **`CENOUT`** Arrow center-out/diverge.

# `Vehicle.Ambient`
* **`OFF`** Vehicle in a bright/daytime environment.
* **`DARK`** Vehicle in a dark/nighttime environment.

# `Vehicle.Lights`
* **`HEADLIGHTS`** Vehicle headlights on.
* **`PARKING`** Vehicle parking lights on.
* ~~DRL~~ **`AUTO`** Daytime running lights and automatic headlights.

# `Vehicle.Brake`
* **`BRAKE`** Vehicle brake lights.

# `Vehicle.Signal`
* **`LEFT`** Left turn signal.
* **`RIGHT`** Right turn signal.
* **`HAZARD`** Hazard lights (four-way flashers).

# `Vehicle.Transmission`
* **`PARK`** Vehicle parked (i.e. no driver).
* **`DRIVE`** Vehicle driving (i.e. has driver).
* **`REVERSE`** Vehicle reversing.

# Virtual Inputs
> [!NOTE] 
> There are no **default** virtual outputs. They must be either manually configured or automatically added using [`COMPONENT.Flags`](https://github.com/photonle/Photon-v2/wiki/Components#flags) as **outputs** to be utilized. Furthermore, virtual inputs added from flags will usually copy from an existing channel mode. You only need to implement these modes manually in unusual circumstances.

## `Emergency.ParkedWarning`
* **`MODE3`** When vehicle is parked and `Emergency.Warning` is set to `MODE3`.

## `Emergency.NightParkedWarning`
* **`MODE3`** When vehicle is parked, `Emergency.Warning` is set to `MODE3`, **and** the vehicle is in a dark environment.

## `Vehicle.AutomaticLighting`
* **`HEADLIGHTS`** Headlights that are automatically activated.

# Creating Custom Channels

For special actions that don't fit the provided default channels, you can use a custom channel instead. Creating and using a new channel requires only three things: a unique name, an input priority, and a command you can bind keys to.

To begin, simply add the desired channel to the `COMPONENT.Inputs` section of a component. For this example, a channel called `Emergency.Command` will be created for the purpose of activating green steady-burn lights on a lightbar.

```lua
COMPONENT.Segments = {
   -- New "Command" segment
   Command = {
      Frames = {
         [1] = "[G] 12 14 16 18 11 13 15 17"
      },
      Sequences = {
         ["ON"] = { 1 }
      }
   }
}
```

Adding a channel to the `COMPONENT.Inputs` section without an assigned input priority will result in an error when saving the component, so the input priority will be added first. To ensure the steady-burn green lights are visible while warning lights are flashing, an input priority number higher than `Emergency.Warning` should be used. In this example, we will use 41.

As it's uncommon to adjust input priorities on components, a new `COMPONENT.InputPriorities` block will likely need to be added.

```lua
COMPONENT.InputPriorities = {
   -- This is the new channel, and 41 means it will take 
   -- priority over Emergency.Warning, which is 40.
   ["Emergency.Command"] = 41
}
```

Now that an input priority has been assigned, the new channel can be safely added to `COMPONENT.Inputs`. As this channel needs only a basic on/off functionality, the mode used will simply be `"ON"`.

```lua
COMPONENT.Inputs = {
   -- This is the new channel
   ["Emergency.Command"] = {
      -- This is the new mode
      ["ON"] = {
         -- And this is the new segment
         Command = "ON"
      }
   }
}
```