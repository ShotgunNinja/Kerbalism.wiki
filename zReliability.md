> Components fail and usually they do it just when you need them. Plan for redundancy.

Components don't last forever in the real world. This is modelled in Kerbalism by a simple system that can trigger failures on arbitrary modules. 

### MTBF
This value, specified per-component, indicate how often components fail on average. A component will experience a failure after a time between `0` and `MTBF*2` has elapsed from the last failure.

### Malfunctions and Critical Failures
Failures comes in two variants: malfunctions and critical failures. The former can be repaired, the latter can't. Critical failures happen less frequently than malfunctions. Both types of failure disable the associated module: that is, the module will stop working.

### Safemode
Every time a component fail on an unmanned vessel, there is a chance that the problem will be fixed remotely by mission control.

### Quality
Manufacturing quality can be specified per-component, in the VAB. An high quality will increase the MTBF, but also cost and mass.

### Inspections
All Kerbals can inspect components to reveal some indirect information about the time to next failure.

### Inspections and Repairs
EVA Kerbals can repair malfunctioned components, provided that they have the necessary specialization and experience level.

### Supported components
The reliability of any module can be simulated by simply adding an associated Reliability module. However, that is done automatically for the following types of components:

| COMPONENT                   | MTBF (y)      | REPAIR  | REDUNDANCY GROUP | EXTRA COST | EXTRA MASS
|-----------------------------|---------------|----------|------------------|-----------|-------------
| SolarPanel                  | 4             | Anyone   | Power Generation | 2.5       | 1.0
| Reaction Wheel (standalone) | 4             | Anyone   | Attitude Control | 2.5       | 1.0
| Reaction Wheel (pod)        | 4             | Anyone   | Attitude Control | 0.25      | 0.15
| RCS                         | 8             | Engineer |                  | 2.0       | 1.0
| Light                       | 4             | Anyone   |                  | 5.0       | 1.0
| Parachute                   | 8             | Anyone   | Landing          | 2.5       | 0.5
| Engine                      | 8             | Engineer | Propulsion       | 1.0       | 0.1
| Radiator                    | 8             | Engineer |                  | 2.0       | 0.5
| Resource Converter          | 8             | Engineer |                  | 1.0       | 0.2
| Resource Harvester          | 8             | Engineer |                  | 1.0       | 0.2
| ECLSS (DP)                  | 8             | Anyone   | Life Support     | 2.5       | 0.1
| Fuel Cell (DP)              | 8             | Engineer | Power Generation | 1.0       | 0.5
| Chemical Plant (DP)         | 8             | Engineer |                  | 1.0       | 0.2
| Crustal Harvester (DP)      | 8             | Engineer |                  | 1.0       | 0.2
| Atmospheric Harvester (DP)  | 8             | Engineer |                  | 1.0       | 0.5
| Treadmill (in Hitchiker)    | 4             | Engineer |                  | 0.25      | 0.05
| Low-Gain Antenna            | 8             | Anyone   | Comms            | 2.0       | 1.0
| High-Gain Antenna           | 8             | Engineer | Comms            | 2.0       | 0.5