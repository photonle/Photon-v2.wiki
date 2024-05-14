Sirens are integrated with Photon 2's library platform.

# Registering

Siren files should be placed in `lua/photon-v2/library/sirens/`.

They are registered using the following syntax:

```lua
Photon2.RegisterSiren(
    {
        Name = "fedsig_smartsiren",
        Make = "Federal Signal",
        Model = "SmartSiren",
        Author = "Schmal",
        Sounds = {
            ["WAIL"]     = { Sound = "photon/sirens/fedsig_ss/wail.wav", Default = "T1" },
            ["YELP"]     = { Sound = "photon/sirens/fedsig_ss/yelp.wav", Default = "T2" },
            ["PRIORITY"] = { Sound = "photon/sirens/fedsig_ss/priority.wav", Icon = "bolt", Default = "T3", Label = "PRTY" },
            ["HILO"]     = { Sound = "photon/sirens/fedsig_ss/hilo.wav", Default = "T4" },
            ["AIRHORN"]  = { Sound = "photon/sirens/fedsig_ss/airhorn.wav", Default = "AIR", Label = "AIR" },
            ["MANUAL"]   = { Sound = "photon/sirens/fedsig_ss/manual.wav", Default = "MAN", Label = "MAN" },
        }
    }
)
```

# Tones

Siren `Tones` are a loosely-standardized interface that bridges actual sounds to their intended use. Because every real siren amplifier has a different number of tones that may go by different proprietary names, Photon 2 uses `Tones` to enforce consistency for an easier player experience.

Tones are functionally similar to, and work in conjunction with, the `VEHICLE.Schema` system.

The actual mapping and behavior of tones occurs within a siren speaker component. Should you ever need a custom implementation of the default tone structure, you can do so by creating and adjusting a new siren component.

## Default Tones
|Tone|Common Use|Default Control|
---------------------------------
|T1|Wail|`1`|