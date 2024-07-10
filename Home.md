![ph2_header](https://github.com/photonle/Photon-v2/assets/5350086/82fe0c62-00d8-4a5d-9dcc-15e78361b2be)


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
> When exiting a vehicle, the front wheel positions will remain exactly as they were.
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
Photon 2 introduces several all-new sirens. Using specialized, proprietary digital audio effects and exclusive sound synthesis techniques, sirens in Photon 2 are the highest-fidelity sounds of any emergency lighting system on any platform.

Notable new sirens made for Photon 2 include:

* **SoundOff Signal (nErgy)** (Single and dual tone configurations.)
* **Whelen Epsilon Series** (Used on new CenCom Core controllers.)
* **Whelen Alpha Series**
* **Whelen 295HFSA6**
* **Federal Signal PathFinder SSP** (Modern SmartSiren tones.)
* **Federal Signal PathFinder Unitrol** (Modern Touchmaster tones.)
* **Code 3 Z3**
* **Code 3 Mastercom B**
* **Motorola Astro Spectra**
* **D&R IQ Elite (Modern Intimidator tones.)**

## New Lighting Components

* **Code 3 RX2700** (47", 52", 58")
* **Federal Signal Valor** (45" and 51")
* **Federal Signal Integrity (45" and 51")**
* **Federal Signal Vision SLR** (LVMPD configuration by default)
* **Federal Signal X-Stream** (single and dual)
* **Federal Signal MB1 Message Board**
* **Federal Signal Smart Controller** (animated with realistic button behavior)
* **Federal Signal Legend (45")** (with HotFeet)
* **SoundOff Signal nForce** (48" and 54")
* **SoundOff Signal Observe Interior Light**
* **SoundOff Signal mPower Fascia** (multiple sizes)
* **Whelen Legacy (42", 48", 54")**
* **Whelen PAR46 LED Spotlights** (with up/down animations)
* **Whelen Liberty (48")**
* **Ford 96T Rear FPIU Spoiler Lights**

## Demonstrator Vehicles
To showcase Photon 2's functionality, components, and sirens, a collection of demonstrator vehicles are included. (Final touches are still being added and more vehicles are planned.)

>[!TIP]
>You _are_ free to copy or reuse any part of the demonstrator vehicles' code when making your own.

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
* **Fort Collins Police Services (Colorado, USA) - 2013 Chevrolet Caprice PPV**
  * Whelen Liberty Lightbar
  * Whelen Epsilon Siren
* **Fort Collins Community Service Officer (Colorado, USA) - 2013 Chevrolet Caprice PPV**
  * Whelen Liberty Lightbar
  * Whelen Epsilon Siren
* **Colorado State Patrol (Colorado, USA) - 2021 Dodge Durango Pursuit**
  * Whelen Liberty II Lightbar
  * Whelen Inner-Edge front interior bar and Whelen Dominator rear interior bar
  * Whelen CenCom Core Siren (Epsilon tones)
* **Loveland Police Department (Colorado, USA) - 2013 Chevrolet Caprice PPV**
  * Whelen Liberty II Lightbar
  * Whelen Epsilon Siren
* **Seattle Police Department (Washington, USA) - 2013 Ford Police Interceptor Utility**
  * Federal Signal Legend (with HotFeet)
  * Motorola Astro Spectra Siren
  * 3 Livery Variants (Classic [2013], Refreshed [2014], Updated [2015])
* **United States Capitol Police (USA) - 2020 Ford Police Interceptor Utility**
  * Whelen Legacy 48" Lightbar
  * Whelen Epsilon Siren
  * Ford "Ready for the Road" Lighting
* **Washington State Patrol (Washington, USA) - 2013 Chevrolet Caprice PPV**
  * Whelen Liberty Lightbar
  * Whelen Epsilon Siren

## Why Use Photon 2?
|Feature|Photon 2|Photon Legacy|VCMod ELS|
|--|---------|-------------|---------|
|Emergency Lighting|Yes|Yes|Yes|
|Independent Component Architecture|Yes|Yes|No|
|Open Source|Yes|Yes|No|
|Support for newest vehicles|Yes|Yes|No|
|Dedicated Traffic Advisory Functions|Yes|Yes|No|
|Dedicated Illumination Functions|Yes|Yes|No|
|Dedicated Cruise Mode Functions|Yes|No|No|
|_Fully_ Customizable Controls|Yes|No|No|
|3D Mesh Lights|Yes|No|No|
|Integrated Brake/Signal/Park Lighting|Yes|No|No|
|Engine Idling|Yes|No|No|
|Automatic Vehicle Lighting|Yes|No|No|
|Complete fading light control|Yes|No|No|
|Model Animation Support|Yes|No|No|

# Task List

To see most current tasks and known bugs, visit the [Photon 2 project page](https://github.com/orgs/photonle/projects/2/views/1).

![chrome_Q192NuvJSj](https://github.com/photonle/Photon-v2/assets/5350086/3e93d987-f1b1-4b7e-832b-7918bcd68d98)

# Default Controls

> [!IMPORTANT] 
> Visit the [Controls](Controls,-Commands-&-Actions) page to view the default controls.

# Acknowledgements

Photon 2 would not be possible without volunteer contributors.

A special thank you to all those who helped develop and test this project with me (Schmal):

Sentry, Mighty, Rin, Blake, Gandhi, Afro Man, German, Sk3leCreeper, W4nou, GoodMannSamm, Creator, Noble, Doctor Internet, German, Fink, RebS, Dustinobot, Anemolis



