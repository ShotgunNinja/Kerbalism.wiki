The internal habitat of a vessel is modelled as a set of individual parts flagged as habitats using the relative module. Each part has an internal volume and an external surface, deduced automatically from their bounding box or specified by the part author.

From these basic properties, more complex ones are deduced and made available as modifiers to the rule framework.

***
### Pseudo-resources
Some pseudo-resources are added to each habitat. Each one is used to simulate additional properties of the vessel internal habitat. Their flow state is synchronized automatically from the habitat enabled/disabled state.

| RESOURCE        | CAPACITY                 | USE                          | DENSITY (per-unit)
|-----------------|--------------------------|------------------------------|-------------------------
| Atmosphere      | Set from habitat volume  | Simulate pressure            | 1 m^3 of Nitrogen at STP
| WasteAtmosphere | Set from habitat volume  | Simulate co2 level           | 1 m^3 of CarbonDioxide at STP
| Shielding       | Set from habitat surface | Simulate radiation shielding | 1 m^2 of 20mm Pb layer

***
### Atmosphere control
The internal atmosphere pressure can be regulated by consuming or producing the Atmosphere resource. This is used, for example, in the Pressure Control process defined in Default Profile.

Likewise, the CO2 level can be regulated by consuming or producing the WasteAtmosphere resource. Used by the Scrubber process in Default Profile.

***
### Radiation shielding
The environment radiation is shielded by the _shielding factor_, determined as the level of Shielding resource so that `factor = env_radiation * shielding_amount / shielding_capacity`. The user can choose the level of Shielding in the editor. It is possible to influence the level by producing or consuming the Shielding resource.

***
### Enabling/disabling habitats
The user can enable and disable habitat parts individually, both in flight and in the editor. This is used to configure and reconfigure the vessel internal space, to influence its properties as the need arise.

***
### Equalization and venting
When an habitat transition from the enabled to disabled state or viceversa, special care is used to avoid abrupt changes to the overall pressure of the whole vessel internal habitat. This is accomplished by two temporary states, in addition to the `enabled` and `disabled` ones: `equalizing`, that first match the part pressure with the rest of the vessel and then enable it, and `venting`, that instead depressurize the part completely by dumping the removed Atmosphere either in the rest of the vessel or outside.

***
### Inflatable habitats
If an habitat is inflatable, its inflate/deflate animation will be driven by the actual pressure of the part.

***
### Comforts
Comforts are provided by some vessel conditions, or by parts implementing the *Comfort* module. The contributions are specified in *Settings*.

| COMFORT     | CONDITION                                     | PART
| ------------|-----------------------------------------------|----------
| firm-ground | vessel is landed                              | Gravity Ring
| not-alone   | more than 1 crew member in the vessel         | 
| call-home   | vessel can communicate with DSN               |
| exercise    |          | Hitchiker
| panorama    |          | Cupola
