### Antenna
Antenna modules should go to parts that transmit data.

### Comfort
Add the comform module to parts that provide comforts, in some sense.

### Configure
![](https://img.shields.io/badge/Status-TODO-red.svg?style=plastic)

### Emitter
Add the emitter module to the parts that are supposed to generate radiation, or that provide active radiation shielding.

### GravityRing
The GravityRing module provide the `firm-ground` bonus to a vessel, irregardless of the current situation.

### Greenhouse
The Greenhouse module can simulate interesting greenhouse mechanics. The crop can require specific resources, lighting, pressure and radiation levels. By-product resources are also produced.

### Habitat
Add the Habitat to parts that can store kerbals, or otherwise make sense as part of the internal, possibly pressurized habitat.

### HardDrive
The HardDrive module act as a part interface to access the vessel drive, where data files are stored.

### Harvester
The Harvester module is similar to the stock resource harvester, with the exception that the extraction rate is as specified if the resource concentration is above a threshold, and zero if below.

### Laboratory
The Laboratory module replace the stock laboratory module. Non-transmissible data is analyzed in a lab, and become transmissible gradually over time.

### PlannerController
For some of the modules supported by the simulation and planner, it may be not possible or inconvenient to enable/disable the module in the VAB. This could be useful during design of the vessel. The PlannerController module address this situation: adding it to a part will add a toggle for the part UI, visible only in the editor, to let the planner consider or ignore all the modules in that part.

### ProcessController
This module helps implementing a nice scheme to provide many converter-like modules in a vessel, while keeping the computation independent on the number of individual converters.

The trick is using a Process with a resource level as modifier, using a, hidden pseudo-resource created ad-hoc (eg: _WaterRecycler).

This module then add some amount of that resource to its part automatically, and provide a way to _'start/stop'_ the process by a part UI button. Under the hood, starting and stopping the process is implemented by merely setting the resource flow to true and false respectively.

### Reliability
This module can disable other modules when a _failure_ happen.

### Sensor
Add this module to a part where you want to show some environmental readings in the part UI.