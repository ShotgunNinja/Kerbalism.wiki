***
### Consumers and producers
Resource consumers and producers are simulated for unloaded vessels. 

Dependency information is preserved in _recipes_, and all the recipes are then executed using an iterative algorithm that is order-less, work at arbitrary timesteps, and is not limited by storage capacity.

***
### Solar panels
Solar panels output is simulated. Fixed panels orientation is taken into account, and traking panels are simulated around the pivot. A portion of the flux is blocked by the atmosphere, depending on density and path lenght.

***
### Supported modules
These are the consumer and producer modules simulated for unloaded vessels:

| MODULE  | 
|---------|-
| Greenhouse                   |
| GravityRing                  |
| Emitter                      |
| Harvester                    |
| Laboratory                   |
| ModuleCommand                |
| ModuleDeployableSolarPanel   |
| ModuleGenerator              |
| ModuleResourceConverter (and some variants)
| ModuleResourceHarvester
| ModuleAsteroidDrill
| ModuleScienceConverter
| ModuleLight (and some variants)
| SCANsat
| ModuleSCANresourceScanner
| ModuleCurvedSolarPanel
| FissionGenerator
| ModuleRadioisotopeGenerator
| ModuleCryoTank