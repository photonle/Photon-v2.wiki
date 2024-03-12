> [!NOTE] 
> This wiki is a work-in-progress. Expect articles to be incomplete. For specific questions, please open a support thread in the `#v2-support` channel of the [Photon Community Discord Server](photon.lighting/discord).

# Photon 2: Emergency Systems Platform

Thanks for checking out Photon 2. Photon is an emergency vehicle lighting, siren and systems platform for Garry's Mod.

Photon 2 is an all-new addon based on Photon Lighting Engine (released in 2014). Written from the ground up, Photon 2 is designed to be more stable, more versatile, more compatible, and much more feature-packed than its predecessor.

Already know what you're doing? Checkout the other pages in this wiki for information on creating content or integrating addons with Photon 2.

## Links
### Workshop

Subscribe to the Photon 2 addon on Workshop at [photon.lighting/v2](https://photon.lighting/v2).

### Discord

Join the official community Discord at [photon.lighting/discord](https://photon.lighting/discord).

### Resources

Looking for high-quality models, components and content? Check out the curated [Resources](Resources) page.

# Features
## Customizability
With Photon 2's library system, very few aspects of Photon 2 are "hard coded." Lighting components, sirens, controller sounds, commands, input configurations, and more can be easily created, modified and shared or published on Workshop.

## Standard Vehicle Functionality
<details>
<summary>Daytime running lights</summary>

> 
>
> On configured vehicles, daytime running lights (DRLs) activate automatically whenever a driver gets in a vehicle. Consistent with real-world behavior, DRLs are usually tied with automatic headlights. On supported vehicles, this process is entirely automated and seamless.
</details>
<details>
<summary>Configurable, automatic headlights that activate in darkness</summary>

>
>
> On configured vehicles, headlights activate automatically whenever the vehicle is in a dark environment and turn off when the vehicle enters daylight.
</details>
<details>
<summary>Turn signals, hazards, reverse lights, brake lights</summary>

>![2010 Crown Victoria brake, reverse, and hazard lights](https://github.com/photonle/Photon-v2/assets/5350086/f288b477-4925-4176-950a-d5495a0cfb00)
> 
> Vehicle lights can be configured to realistically simulate incandescent and halogen bulbs. Photon 2's input priority functionality enables perfect override behavior for lights that serve multiple purposes.
</details>
<details>
<summary>Headlights and parking lights</summary>

> ![gmod_75MJdTY7S2](https://github.com/photonle/Photon-v2/assets/5350086/5bb45ba4-75ff-4e5d-abac-7de70fb728c2)
> 
> Vehicle lighting can switch between headlights and parking/marker lights
</details>

<details>
<summary>Precise wheel positioning</summary>

>![gmod_MOGzQZlA8d](https://github.com/photonle/Photon-v2/assets/5350086/b56de7a6-e698-427a-a717-c5fd0b95397e) 
>
> When exiting a vehicle, the front wheel positions will remain exactly as they were. Not approximately -- exactly.
</details>

## Emergency Vehicle Functionality
<details>
<summary>Primary warning modes</summary>

>![gmod_7CX9FEQZiG](https://github.com/photonle/Photon-v2/assets/5350086/64662698-4adb-4bdc-b840-e14062f1f4e3)
>
> Primary emergency lights, often with different stages (or modes), each conveying a higher or lower urgency.
>
> Default keys: `F` (toggle on/off), `L-ALT` (change light mode)
</details>
<details>
<summary>Dedicated traffic advisor/directional patterns</summary>

>![Rear portion of lightbar seamlessly changes to arrow patterns when channel is activated](https://github.com/photonle/Photon-v2/assets/5350086/77081d23-c7fa-4286-b20d-4744c281d2dc)
> 
> Directional patterns are separated from primary warning patterns, allowing for forward-facing warning patterns to be operated 
>
> Default keys: `RCtrl+Left Arrow` arrow left, `RCtrl+Up Arrow` center-out arrow, `RCtrl+Right Arrow` right arrow
</details>
<details>
<summary>Dedicated marker/cruise lighting</summary>

> ![Two blue lights serving as cruise lighting](https://github.com/photonle/Photon-v2/assets/5350086/4d4bc2a3-1b9d-4940-abbf-c85750719e51)
>
> Activates steady-burn lighting (usually) to increase visibility. Unlike Photon LE (Legacy), cruise lighting and traffic advisor patterns are operated independently and can be used together. 
</details>
<details>
<summary>Dedicated, independent forward scene, flood, and alley illumination</summary>

>![Demonstrating left alley, takedown, and flood being turned on and off](https://github.com/photonle/Photon-v2/assets/5350086/79bad016-ff2a-455e-8840-2a72ea0d4761)
>
> Independent scene lighting directions allows for forward, left, right, and rear illumination to be activated individually.
</details>
<details>
<summary>Additional auxiliary modes</summary>

>
> Allows for other specialized lighting without interfering with primary channel.
> 
</details>
<details>
<summary>Ability to integrate emergency lights with brake lights, turn signals, etc.</summary>

>![Rear warning lights turn red when the vehicle brakes, and white when the vehicle reverses](https://github.com/photonle/Photon-v2/assets/5350086/9b629b46-cbe3-4da7-84b9-117b4edd2916)
>
> Emergency lights can be configured to augment standard vehicle lighting. This includes special brake patterns on the lightbar, or using perimeter lighting as extra reverse lights.
</details>
<details>
<summary>Configurable park mode lighting</summary>

>![High-intensity flashing changes to steady-burn when the player exits the vehicle](https://github.com/photonle/Photon-v2/assets/5350086/cf84c121-d433-4a49-9f9c-9a93e18876a7)
>
> Flash patterns can be configured to change (such as slowing or steady-burning) when drivers exit their vehicle. When re-entering, the normal pattern will resume.
</details>
<details>
<summary>Configurable park-kill sirens</summary>

>
> Sirens can be configured to pause when drivers exit the vehicle or continue playing on a per-vehicle basis.
> 
</details>
<details>
<summary>Configurable patterns that change with siren tones</summary>

>
> Flash patterns can be tied to siren tones, such as a faster pattern for yelp and a slower one for wail.
> 
</details>
<details>
<summary>Functional, animated spotlights</summary>

>![gmod_8jSNgx4PUq](https://github.com/photonle/Photon-v2/assets/5350086/891d25c4-b78b-445f-bb73-3dc4fb2d1b61)
>
> Spotlights are stowed when off, then automatically move up and illuminate when activated. They can be used independently or tie in with takedown, flood, and alley lighting.
</details>
<details>
<summary>Configurable interior/compartment lighting</summary>

> ![gmod_1sJz3QH7sn](https://github.com/photonle/Photon-v2/assets/5350086/cd486342-4e1d-4623-9c81-057a7b81fb77)
> 
> Lighting components can work inside the same way they do outside. Adding interior lights is as easy as adding a lightbar.
</details>

<details>
<summary>Vehicle engine idling</summary>

> - When exiting a vehicle by quickly tapping `E`, the engine will remain idling. On vehicles in a dark environment with automatic headlights/DRL enabled, this will also activate the parking lights. 
>
> - To turn off the engine and park normally, simply press and **hold** `E`.
</details>

## New Sirens
While a few of Photon's original siren audio files were directly ported as a stop-gap measure, almost all of them are being replaced with brand new, high-fidelity audio samples (handmade by me for Photon 2). 

Notable new sirens made for Photon 2 include:

* **SoundOff Signal (nErgy)** (Single and dual tone configurations.)
* **Whelen Epsilon Series** (Used on new CenCom Core controllers.)
* **Federal Signal PathFinder SSP** (Modern SmartSiren tones.)
* **Federal Signal PathFinder Unitrol** (Modern Touchmaster tones.)
* **Code 3 Z3**
* **Motorola Astro Spectra**
* **D&R IQ Elite (Modern Intimidator tones.)**

## New Lighting Components
* **SoundOff Signal nForce** (48" and 54")
* **Federal Signal Valor** (51")
* **Federal Signal Vision SLR** (LVMPD configuration by default)
* **Whelen PAR46 LED Spotlights** (with up/down animations)
* **SoundOff Signal Observe Interior Light**
* **SoundOff Signal mPower Fascia** (multiple sizes)
* **Federal Signal X-Stream** (single and dual)
* **Federal Signal MB1 Message Board**
* **Federal Signal Smart Controller** (animated with realistic button behavior)
* **Federal Signal Legend (45")** (with HotFeet)

## Demonstrator Vehicles
To showcase Photon 2's functionality, components, and sirens, a collection of demonstrator vehicles are included. (Final touches are still being added and more vehicles are planned.)

All marked demonstrator vehicles are based on real-world cars, featuring 4K liveries, authentic license plates, realistic lighting equipment, sirens, and flash patterns.

* **Washington, D.C. Metropolitan Police (USA) - 2020 Ford Police Interceptor Utility**
  * SoundOff Signal nForce 54" Lightbar
  * SoundOff Signal nErgy 400 Dual-Tone Siren
* **Las Vegas Metropolitan Police Department (Nevada, USA) - 2016 Ford Police Interceptor Utility**
  * Federal Signal Vision SLR Lightbar
  * Federal Signal PathFinder SSP Siren
* **Boulder County Sheriff's Office (Colorado, USA) - 2020 Ford Police Interceptor Utility**
  * SoundOff Signal nForce 48" Lightbar
  * SoundOff Signal nErgy 400 Siren
* **Boulder Police Department (Colorado, USA) - 2020 Ford Police Interceptor Utility**
  * Federal Signal Valor 51" Lightbar
  * Federal Signal PathFinder Unitrol Siren
* **Fort Collins Police Department (Colorado, USA) - 1996 Ford Crown Victoria Police Interceptor**
  * Code 3 MX7000 Lightbar
  * Motorola Astro Spectra Siren
* **Colorado State Patrol (Colorado, USA) - 2021 Dodge Durango Pursuit**
  * Whelen Liberty II Lightbar
  * Whelen Inner-Edge front interior bar and Whelen Dominator rear interior bar
  * Whelen CenCom Core Siren (Epsilon tones)
* **Seattle Police Department (Washington, USA) - 2013 Ford Police Interceptor Utility**
  * Federal Signal Legend (with HotFeet)
  * Motorola Astro Spectra Siren
  * 3 Livery Variants (Classic [2013], Refreshed [2014], Updated [2015])


# Default Controls

> [!IMPORTANT] 
> Visit the [Controls](Controls,-Commands-&-Actions) page to view the default controls.

# Roadmap
Many current objectives and tasks in progress can be viewed [here](https://github.com/orgs/photonle/projects/2/views/1).

# Help & Troubleshooting

## Missing Models and Textures

> [!TIP]
> Seeing error models on Photon 2's demonstrator vehicles? Make sure you're subscribed the [Starter Package](https://steamcommunity.com/sharedfiles/filedetails/?id=3100377468) collection. You can find a link to this collection at the top of the Photon 2 addon description as well as the Welcome Menu that appeared after you first installed Photon 2 (accessible by clicking Photon 2 -> Open Welcome Menu).

![gmod_4QGj7pKd3S](https://github.com/photonle/Photon-v2/assets/5350086/eb0c80c3-8370-442a-bbf9-2c8fa601662e)

In almost every case, seeing error models or black/pink checkers means you either don't have required addons installed, or you have one or more required addons disabled. This can usually be avoided or resolved in two steps:

**1. Check the Required Items**

![chrome_U2nwUTZgL3](https://github.com/photonle/Photon-v2/assets/5350086/b2b70887-5e38-4fc8-89c6-2fbbc4355fc9)

When an addon has required items, they will appear in the sidebar on the right of the addon's Workshop page under a box labeled "REQUIRED ITEMS." A green checkbox will appear next to each item you are subscribed to.

If you have all required items but still see errors, you should make sure you don't have any of the addons disabled. To verify, open Garry's Mod, press `ESC` to open the menu overlay, then click Addons. Next, click the "Search Subscriptions" text box and type in the name of each required addon. If the addon is disabled, it will appear in a faded-green color and will have an "Enable" button when moving your cursor over it. Click the "Enable" button and then reload the map.

![gmod_8dAB1NcFxT](https://github.com/photonle/Photon-v2/assets/5350086/0d7766bc-d946-4a04-9101-022a645741d7)

**2. Read the Addon Description**

Some addons (like Photon 2) do not _require_ other addons per se, but other addons are necessary to enable extra functionality. In Photon 2's case, several addons are required for the demonstrator vehicles to work. However, Photon 2's demonstrator vehicles are optional and generally unnecessary to most users who download Photon 2 because they joined a server that uses it.

In those circumstances, you should check the description. The description is usually a large body of text that explains what the addon is and how to use it. It appears below an addon's title and featured images and can be found by scrolling the page down. Because missing models and textures are a common issue, it is typically directly addressed near the top. However, as reaching the description may have been a challenge as is, it's worth reading the rest of it as you'll likely find relevant information throughout the page.

![chrome_LpmJ0LLxtJ (1)](https://github.com/photonle/Photon-v2/assets/5350086/183c1706-d34e-4a70-9123-c743d11d9853)

After both steps have been exhausted, you should repeat the process again just to be safe.

If you continue to experience problems, check for specific links or sections that discuss help and support. Larger addons often ask you to post questions or issues in a specific place so they can be assessed by the right people. It also indicates that you have made a good-faith effort to resolve the problem on your own because you've read and understood the information provided.

## Check the Logs
Photon 2 recently added an internal [logging system](https://github.com/photonle/Photon-v2/wiki/Logging-&-Errors). If you are experiencing unexpected problems, check the client log file located at:
```
garrysmod/data/photon_v2/cl_log.txt
```
Detected issues will add a `[WARN]` message to the log file with a description of the problem or an associated error. You an also enable these errors to display in your local chat (recommended for content developers). More information is available on the [Logging & Errors](https://github.com/photonle/Photon-v2/wiki/Logging-&-Errors) page.

## Check for Errors

You can look for Photon 2-specific errors using the Garry's Mod Problems menu.

![image](https://github.com/photonle/Photon-v2/assets/5350086/1bce8986-afe5-4413-b2e3-c288d923e894)

Errors originating from Photon 2 will appear in the "photon-2" section.

![image](https://github.com/photonle/Photon-v2/assets/5350086/d237bcaa-54d2-4f36-893d-63620bab5ff7)

## Get Support From the Photon Discord
If you need assistance resolving an issue, create a thread in the `#v2-support` channel on the Photon Community Discord. Please include your `cl_log.txt` file when making a new issue.

![Discord_NW1i22UpKR](https://github.com/photonle/Photon-v2/assets/5350086/a86007f8-9ffb-4ef2-9215-704d79bb5b31)


# Acknowledgements

Photon 2 would not be possible without volunteer contributors.

A special thank you to all those who helped develop and test this project with me (Schmal):

Sentry, Mighty, Rin, Blake, Gandhi, Afro Man, German, Sk3leCreeper, W4nou, GoodMannSamm, Creator, Noble, Doctor Internet, German, Fink, RebS, Dustinobot, Anemolis



