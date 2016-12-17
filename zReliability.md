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
todo