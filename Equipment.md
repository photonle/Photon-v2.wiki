The `Equipment` table is a fundamental part of Photon 2 profiles (vehicles). It is used to configure what objects should be added to a profile on spawn and offers native selection support based on a "Component -> Option -> Variant" hierarchy.

```lua
COMPONENT.Equipment = {
   {
      Category = "Equipment Category",
      Options = {
         {
            Option = "Category Option",
            Variants = {
               {
                  Variant = "Option Variant 1",
               }
               
            }
         }
      }
   }
}
```

# Equipment Types
## Components
```lua
Components = {
}
```
Components are Photon entities built on Photon's component platform and are directly managed by a `photon_controller` entity.

## Virtual Components
```lua
VirtualComponents = {}
```
Virtual components are nearly identical to normal components, but are wrapped around a non-Photon entity. They must currently be setup separately from normal components due to underlying behavior differences.

## Props
```lua
Props = {}
```
Props are client-side models. They should be used only as decorations and they have no underlying entity logic.

## Body Groups
```lua
    BodyGroups = {
        { BodyGroup = "bodyGroupName", Value = 1 }
    }
```
## Sub Materials
```lua
    SubMaterials = {
        { Id = 0, Material = "materials/my_material" }
    }
```

## UI Components
UI components are used for displaying flash patterns/sequences in the user interface.

It is currently only used for the small lightbar indicator shown on the HUD.

```lua
   UIComponents = {
      {
         -- Adds the animated lightbar indicator on the HUD
         Component = "photon_hud_default"
      }
   }
```

## Interaction Sounds
Changes the user input sound effects when buttons are pressed.
```lua
   InteractionSounds = {
      { Class = "Controller", Profile = "whelen_cencom" }
   }
```
# Inheritance
Profile equipment entries can inherent from each other. To enable inheritance, an entry must have have a `Name` parameter defined with a unique name. To inherit the entry, add the `Inherit` parameter and set it to the name.

Inheritance is component-wide and distinguished by type. Entries that inherit from another entry will adopt all its values by default, by any value can be overridden. For components and props.

```lua
Components = {
        -- Master entry defined as "@pushbar_mpf4"
	{
		Name = "@pushbar_mpf4",
		Component = "photon_sos_mpf4",
		Angles = Angle( 0, 90, 0 ),
		Position = Vector( -11, 120.5, 50.1 ),
		Scale = 1
	},
        -- Inherited entry copies all values from the master, but has the position overridden
	{
		Inherit = "@pushbar_mpf4",
		Position = Vector( 11, 120.5, 50.1 ),
	}
}
```

# Advanced
Internally, component types (normal, virtual, UI) defined in the Equipment table create new components that inherit from the component they're configured to be. This is what allows inheritance and overriding functionality to work consistently in different contexts.

The resulting component is assigned a new, unique readable, name in the format of `component_name<vehicle_name:equipment_index>`. This is done to make tracing the component easier for developers.