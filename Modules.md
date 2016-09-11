If you are developing some parts and want to add support for Kerbalism, here you'll find a reference to all the modules provided.

###Recycler
A *recycler* convert an arbitrary resource into another one, at the expense of *ElectricCharge*.

| PROPERTY      | DEFAULT       | DESCRIPTION
| ------------- |:-------------:| ---
| resource_name |               | Name of the resource produced
| waste_name    |               | Name of the resource consumed
| ec_rate       |               | ElectricCharge consumption per-second, when enabled
| waste_rate    |               | Amount of waste consumed per-second, when enabled
| waste_ratio   | *1.0*         | Proportion of waste recycled into resource
| filter_name   |               | Name of an optional filter resource used by the recycler
| filter_rate   |               | Amount of filter resource consumed per-second, if any
| display_name  | *Recycler*    | A short description for the recycler
| use_efficiency| *false*       | If the recycler efficiency depend on technology progression
| is_enabled    | *true*        | If the recycler is enabled when this part is added to a vessel

###Scrubber
A *scrubber* is very similar to a *recycler*, with special behavior inside breathable atmospheres.

| PROPERTY      | DEFAULT       | DESCRIPTION
| ------------- |:-------------:| ---
| resource_name | Oxygen        | Name of the resource recycled
| waste_name    | CO2           | Name of the resource scrubbed
| ec_rate       |               | ElectricCharge consumption per-second, when enabled
| co2_rate      |               | Amount of waste consumed per-second
| co2_ratio     | 1.0           | Proportion of waste transformed into resource
| intake_rate   | 1.0           | Amount of resource produced per-second when inside a breathable atmosphere
| is_enabled    | *true*        | If the scrubber is enabled when this part is added to a vessel

###Greenhouse
Add the *Greenhouse* module to, well, things that grow food.

| PROPERTY       | DEFAULT       | DESCRIPTION
| -------------- |:-------------:| ---
| resource_name  | *Food*        | Name of the resource produced
| waste_name     | *Crap*        | Name of the resource used for the waste bonus
| ec_rate        |               | ElectricCharge consumption per-second at max lamps intensity
| waste_rate     |               | Amount of waste resource required per-second to activate the waste bonus
| harvest_size   |               | Amount of resource produced at harvest time
| growth_rate    |               | Grow rate per-second in average light conditions
| waste_bonus    | *0.2*         | bonus applied to growth if waste is available
| soil_bonus     | *0.5*         | bonus applied to growth if landed on a celestial body
| animation_name |               | Animation used to open/close the shutters (optional)
| emissive_object|               | Object with emissive texture used for the lamps (optional)

###Entertainment
Add the *Entertainment* module to a part that somehow should provide comfort to Kerbals, for the [[Quality of Life]] mechanic.

| PROPERTY      | DEFAULT       | DESCRIPTION
| ------------- |:-------------:| ---
| description   |               | A *(possibly funny)* description of how the part is providing relief to the Kerbals
| rate          | *1.5*         | How much the part is improving the quality of life of the kerbals
| vessel_wide   | *false*       | If true, the component provide entertainment to the whole vessel, irregardless of the internal space that include it. This option is meaningless if CLS is not used to determine the internal spaces.

*Note thar entertainment rates of components are multiplied together, so you may want to use values greater than 1.0.*

###GravityRing
Add the *GravityRing* module to parts that implement rotating habitats.

| PROPERTY        | DEFAULT       | DESCRIPTION
| ---             | :-:           | ---
| description     |               | A description of how the part is providing relief to the Kerbals
| entertainment_rate |            | Comfort rate at max rotation speed
| ec_rate         |               | *EC/s* consumed at max rotation speed
| open_animation  |               | An animation to inflate or otherwise 'prepare' the habitat
| rotate_animation |              | An animation to rotate the habitat, will be played on loop

###Reliability
This module allow a component in the part to malfunction, be repaired and inspected.

| PROPERTY      | DEFAULT        | DESCRIPTION
| ------------- |:--------------:| ---
| type          |                | Type of component
| mtbf          | *21600000.0*   | Mean time between failures, in seconds
| trait         |                | Trait required to repair
| level         |                | Experience level required to repair
| desc          |                | Short description of malfunction effect

**Supported type of components:**

| TYPE          | MALFUNCTION EFFECT
| ------------- |-------------------
| Engine        | Overheat faster   
| Panel         | Reduced output    
| Generator     | Reduced output    
| Converter     | Reduced output    
| Harvester     | Reduced output    
| ReactionWheel | Reduced torque    
| RCS           | Increased fuel consumption 
| Greenhouse    | Increased EC consumption 
| GravityRing   | Increased EC consumption 
| Emitter       | Increased EC consumption 

*Note: The MTBF specified refer to basic manufacturing quality, and will improve with technology.*

###Antenna
Add the *Antenna* module to parts that can transmit data in some way or another.

| PROPERTY      | DEFAULT       | DESCRIPTION
| ------------- |:-------------:| ---
| scope         |               | One of '_orbit_', '_home_', '_near_', '_medium_', '_far_' or '_extreme_'. The actual ranges are computed from the bodies info
| relay_cost    |               | ElectricCharge per-second when relay is active
| min_transmission_cost|        | ElectricCharge per-Mbit when transmitting data from a distance of zero
| max_transmission_cost|        | ElectricCharge per-Mbit when transmitting data from the max distance

*Note that Antenna inherit ModuleDataTransmitter and you can/should specify all its properties too, with the notable exceptions of packetInterval, packetSize, packetResourceCost and requiredResources that get overwritten by the mod.* 

###Sensor
The *Sensor* module can be used to add an environment reading to a part.

| PROPERTY        | DEFAULT       | DESCRIPTION
| ---             | :-:           | ---
| type            |               | one of the environment values listed below

**Environment readings**

| TYPE | DESCRIPTION | UNIT
| ---  | :--         | :-:
| *temperature* | Display the temperature of the vessel | K
| *radiation* | Display the total ionizing radiation at the vessel position | rad/s
| *solar_flux* | Display the solar radiation flux at the vessel position | W/m²
| *albedo_flux* | Display the albedo radiation flux at the vessel position | W/m²
| *body_flux* | Display the radiative cooling flux from the celestial body | W/m²

###Emitter
An emitter produce or consume radiation in a vessel. Useful to implement radiation emission from a part, or to implement active shielding parts. If the EC rate is specified, a tweakable can be used to turn off/on and regulate the emitter. If specified, an animation is played when part is activated, and played in reverse when it is deactivated

| PROPERTY        | DEFAULT       | DESCRIPTION
| ---             | :-:           | ---
| radiation       |               | radiation in rad/s, can be negative
| ec_rate         | *0.0*         | rate of ElectricCharge consumed per-second at max tweakable
| tooltip         |               | a string to visualize on the part tooltip in the VAB
| animation_name  |               | name of the animation to play

###PlannerController
This module can be added to a part to allow the user to include and exclude it from the [[planner]] estimation calculations by using the RMB UI. The initial state can be specified, and the RMB UI button can be hidden.

| PROPERTY        | DEFAULT       | DESCRIPTION
| ---             | :-:           | ---
| considered      | *false*       | Initial state, indicate if the part is considered or ignored
| toggle          | *false*       | Show or hide the RMB UI button to change the state


###TankLight
The *TankLight* module can be used to play an animation when resources in a part get below a threshold, and play it in reverse when the resource get back above that threshold.

| PROPERTY        | DEFAULT       | DESCRIPTION
| ---             | :-:           | ---
| animation_name  |               | name of the animation to play
| resource_name   |               | name of the resource to check
| threshold       | *0.15*        | threshold in proportion to capacity [0..1]

###Feature tags
To give users the choice of disabling individual mechanics, Kerbalism abuse the NEEDS filter of ModuleManager and you should do the same when adding the *Scrubber*, *Malfunction* or *Antenna* module to a part.

| MODULE          | FEATURE-TAG         | EXAMPLE
| :-:             | :-:                 | ---
| Scrubber        | *EnableScrubber*    | `@PART[myPart]:NEEDS[Kerbalism,EnableScrubber]`
| Malfunction     | *EnableMalfunction* | `@PART[myPart]:NEEDS[Kerbalism,EnableMalfunction]`
| Antenna         | *EnableSignal*      | `@PART[myPart]:NEEDS[Kerbalism,EnableSignal]`