![](https://img.shields.io/badge/Kerbalism-1.1.5-green.svg)

> Components fail and usually they do it just when you need them. Plan for redundancy.

Components don't last forever in the real world. This is modelled in Kerbalism by a system that can trigger failures on arbitrary modules. 

### MTBF
The [mean time between failures](https://en.wikipedia.org/wiki/Mean_time_between_failures) is specified per-component and indicate how often it will experience a failure on average.

### Failures
Failures comes in two variants: _malfunctions_ and _critical failures_. The former can be repaired, the latter can't but are less frequent. Both types of failure disable the associated module: that is, the module will stop working.

### Safemode
Every time a component fail on an unmanned vessel, there is a chance that the problem will be fixed remotely by mission control engineers.

### Quality
Manufacturing quality can be specified per-component, in the VAB. An high quality will increase the MTBF, but also require more money and mass. Thus there is a tradeoff between high reliability and cost/mass of components.

### Inspections
All Kerbals can inspect components to reveal some vague information about the time left until the next failure.

### Repairs
EVA Kerbals can repair malfunctioned components, provided that they have the necessary specialization and experience level required.

### Redundancy
The only way to plan around component failures is redundancy. To incentive this behaviour, each component can be assigned to a _redundancy group_. The planner will analyze redundancies on the vessel using this information. In addition, when a component experience a failure all other components in the same redundancy group will be less likely to fail.

### Supported components
The reliability of any component can be simulated by simply adding an associated _Reliability_ module. The following types of components get one automatically:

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
| Low-Gain Antenna            | 8             | Anyone   | Comms            | 2.0       | 1.0
| High-Gain Antenna           | 8             | Engineer | Comms            | 2.0       | 0.5
| Treadmill (in Hitchiker)    | 4             | Engineer |                  | 0.25      | 0.05
| ECLSS (DP)                  | 8             | Anyone   | Life Support     | 2.5       | 0.1
| Fuel Cell (DP)              | 8             | Engineer | Power Generation | 1.0       | 0.5
| Chemical Plant (DP)         | 8             | Engineer |                  | 1.0       | 0.2
| Crustal Harvester (DP)      | 8             | Engineer |                  | 1.0       | 0.2
| Atmospheric Harvester (DP)  | 8             | Engineer |                  | 1.0       | 0.5
*_DP: Default Profile_