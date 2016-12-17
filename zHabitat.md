All parts that have an Habitat module will be considered part of the vessel internal habitat. Each habitat part has an internal volume expressed in m^3, and an external surface expressed in m^2. These are deduced automatically from the part bounding box, or specified explicitly by the part author.

From volume and surface, additional properties are deduced and made available as modifiers to the rule framework.

### Atmosphere
This pseudo-resource is added to all habitat parts, in proportion to the internal volume. Its capacity is used to obtain the enabled volume on-the-fly, abusing the resource system. Its amount instead is used by the pressure simulation. The flow is controlled automatically from the habitat enabled/disabled state. 

Its physical properties are set to the equivalent of 1 m^3 of STP Nitrogen per-unit.

### WasteAtmosphere
Capacity for this pseudo-resource is added to all habitat parts, in proportion to the internal volume. It is used by the co2 level simulation. The flow is controlled automatically from the habitat enabled/disabled state.

Its physical properties are set to the equivalent of 1 m^3 of STP CarbonDioxide per-unit.

### Shielding
This pseudo-resource is added to all habitat parts, in proportion to the external surface. Its amount versus capacity is used to obtain a shielding factor for the vessel. The flow is controlled automatically from the habitat enabled/disabled state.

Its physical properties are set to the equivalent of 1 m^2 x 20mm of Pb per-unit.

### Enabling/disabling habitats
The user can enable and disable habitat parts individually, both in flight and in the editor. This is used to configure and reconfigure the vessel internal space, to influence its properties as the need arise.

### Equalization and Venting
When an habitat is enabled or disabled, special care is used to avoid abrupt changes to the overall pressure of the whole vessel internal habitat. This is accomplished by two temporary states that each habitat part can be, in addition to the `enabled `and `disabled `one: `equalizing`, that first match the part pressure with the rest of the vessel, then enable it, and `venting `that instead depressurize the part completely, dumping the removed Atmosphere either in the rest of the vessel or outside.

### Inflatable Habitats
If an habitat is inflatable, its inflate/deflate animation will be driven by the actual pressure of the part.