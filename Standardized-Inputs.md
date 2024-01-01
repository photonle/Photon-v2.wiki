This is a reference of Photon 2's standard input-naming convention. While Photon 2's naming scheme is fully customizable, it is recommended to use standardized inputs to maximize inter-component compatibility. 

# `Emergency.Warning`
Use for the primary warning lights. 

### `MODE1`
Stage 1 lighting mode. Typically a rear-facing flash pattern with minimal or no forward-facing warning lights activated. Sometimes used to steady-burn all warning lights with a very brief flash on modern setups.

### `MODE2`
Stage 2 lighting mode. Usually flashes forward-facing warning lights. The rear patterns may be the same as `MODE1` or they may flash faster.

### `MODE3`
Stage 3 lighting mode. Often adds white flashing (including headlights) and occasionally disables any rear-facing amber lighting. Sometimes uses faster flash patterns than `MODE2`.

# `Emergency.Scene______`
Used for scene lighting/illumination.
## `Forward`
`Emergency.SceneForward`
### `ON`
Takedown lighting. Adds dedicated forward-facing white lights.
### `FLOOD`
Flood lighting. Typically sets most or all forward-facing lights to steady-burn white and is brighter than takedown lighting.