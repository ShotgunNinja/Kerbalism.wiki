### Introduction
> Living in a tin can is vastly superior to living in a suit.

The internal habitat of a vessel is modelled as a set of individual parts flagged as habitats using the relative module. Each part has an internal volume and an external surface, deduced automatically from their bounding box or specified by the part author.

From these basic properties, more complex ones are deduced and made available as modifiers to the rule framework.

### Pseudo-resources
Some pseudo-resources are added to each habitat. Each one is used to simulate additional properties of the vessel internal habitat. Their flow state is synchronized automatically from the habitat enabled/disabled state.

| RESOURCE        | CAPACITY                 | USE                          | DENSITY (per-unit)
|-----------------|--------------------------|------------------------------|-------------------------
| Atmosphere      | Set from habitat volume  | Simulate pressure            | 1 m^3 of Nitrogen at STP
| WasteAtmosphere | Set from habitat volume  | Simulate co2 level           | 1 m^3 of CarbonDioxide at STP
| Shielding       | Set from habitat surface | Simulate radiation shielding | 1 m^2 of 20mm Pb layer

### Enabling/disabling habitats
The user can enable and disable habitat parts individually, both in flight and in the editor. This is used to configure and reconfigure the vessel internal space, to influence its properties as the need arise.

### Equalization and Venting
When an habitat transition from the enabled to disabled state or viceversa, special care is used to avoid abrupt changes to the overall pressure of the whole vessel internal habitat. This is accomplished by two temporary states, in addition to the `enabled` and `disabled` ones: `equalizing`, that first match the part pressure with the rest of the vessel and then enable it, and `venting`, that instead depressurize the part completely by dumping the removed Atmosphere either in the rest of the vessel or outside.

### Inflatable Habitats
If an habitat is inflatable, its inflate/deflate animation will be driven by the actual pressure of the part.