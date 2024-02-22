> [!IMPORTANT] 
> This wiki is a work-in-progress. Expect articles to be incomplete. For specific questions, please open a support thread in the #v2-support channel of the [Photon Community Discord Server](photon.lighting/discord).

Thanks for checking out Photon 2. Photon is an emergency vehicle lighting, siren and systems platform for Garry's Mod.

Photon 2 is an all-new addon based on Photon Lighting Engine (released in 2014). Written from the ground up, Photon 2 is designed to be more stable, more versatile, more compatible, and much more feature-packed than its predecessor.

Already know what you're doing? Checkout the other pages in this wiki for information on creating content or integrating addons with Photon 2.

# Links
## Workshop Addon
Subscribe to the Photon 2 addon on Workshop at [photon.lighting/v2](https://photon.lighting/v2)

## Discord
Join the official community Discord at [photon.lighting/discord](https://photon.lighting/discord)

## Resources
Looking for high-quality models, components and content? Check out the curated [Resources](Resources) page.

# Features
## Customizability
With Photon 2's library system, very few aspects of Photon 2 are "hard coded."

## Normal Vehicle Lighting
* Daytime running lights
* Configurable, automatic headlights that activate in darkness
* Turn signals, hazard lights, brake lights, reverse lights
* Headlights and parking lights

## Emergency Vehicle Functionality
* Primary warning modes
* Dedicated traffic/directional modes
* Dedicated marker/cruise lighting
* Dedicated, independent forward scene, flood, and alley illumination
* Additional auxiliary modes
* Ability to integrate emergency lights with brake lights, turn signals, etc.
* Configurable park mode lighting
* Configurable park-kill sirens
* Configurable patterns that change with siren tones

<details>
<summary>Functional, animated spotlights</summary>
>
>![gmod_8jSNgx4PUq](https://github.com/photonle/Photon-v2/assets/5350086/891d25c4-b78b-445f-bb73-3dc4fb2d1b61)
>
> Spotlights are stowed when off, then automatically move up and illuminate when activated. They can be used independently or tie in with takedown, flood, and alley lighting.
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

# Help & Troubleshooting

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

# Acknowledgements

Photon 2 would not be possible without volunteer contributors.

A special thank you to all those who helped develop and test this project with me (Schmal):

Sentry, Mighty, Rin, Blake, Gandhi, Afro Man, German, Sk3leCreeper, W4nou, GoodMannSamm, Creator, Noble, Doctor Internet, German, Fink, RebS, Dustinobot



