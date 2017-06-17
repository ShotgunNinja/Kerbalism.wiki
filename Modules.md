### Antenna
The part is able to transmit and receive data.

| PROPERTY     | DESCRIPTION                  | DEFAULT 
| -------------|------------------------------|-----
| AntennaType  | type of antenna - one of 'low_gain' or 'high_gain' | 
| cost         | cost of transmission in EC/s |  
| rate         | transmission rate at zero distance in Mb/s | 
| dist         | distance at which transmission rate drop to zero, in meters | 

***
### Comfort
The part provide comfort to the crew.

| PROPERTY     | DESCRIPTION                  | DEFAULT 
| -------------|------------------------------|----
| bonus        | the comfort bonus provided   |
| desc         | short description shown in part tooltip |

***
### Configure
Allow to define different *setups* of modules and resources for the part.

| PROPERTY     | DESCRIPTION                  | DEFAULT 
| -------------|------------------------------|-----
| title        | short string to show on part UI | 
| slots        | number of setups that can be selected | 1
| reconfigure  | a string in the format *'trait@level'*, specifying that the part can be reconfigured in flight by the crew 
| SETUP        | one or more sub-nodes describing the setups |

A *SETUP* sub-node has the following properties:

| PROPERTY     | DESCRIPTION                  | DEFAULT 
| -------------|------------------------------|-----
| name         | short string describing the setup |
| desc         | longer description of the setup |
| tech         | id of technology required to unlock the setup |
| cost         | extra cost, in space-bucks |
| mass         | extra mass, in tons |
| MODULE       | zero or more sub-nodes associating a module with the setup |
| RESOURCE     | zero or more sub-nodes defining a resource included in the setup |

A *MODULE* sub-node, inside a *SETUP* node, associate a specific module (that is already defined in the part) to that particular setup. The module will then be disabled (effectively acting like it wasn't there) unless the user select the setup. A module can be associated to only a setup. Not all modules in the part need to be associated to a setup, and those that aren't will behave as usual.

| PROPERTY     | DESCRIPTION                  | DEFAULT 
| -------------|------------------------------|-----
| type         | module name                  |
| id_field/id_value | the name of a field in the module definition and its value respectively, used to identify a module in particular if multiple ones of the same type exist in the part |
| id_index     | the zero-based index, selecting a specific module of *type* among all the ones present in the part

A *RESOURCE* sub-node, inside a *SETUP* node, add a specific resource amount and/or capacity to the setup. The resource definition is the same as the stock one you are familiar with. The resource doesn't need to be defined in the part directly, but only in the setup. When the setup is selected, the resource will be added to the part. If the part already contain the same resource, the amount and/or capacity will simply increase when the setup is selected.

***
### Emitter
The part emit radiation. Use negative rate for absorption.

| PROPERTY     | DESCRIPTION                  | DEFAULT 
| -------------|------------------------------|-----
| radiation    | radiation in rad/s, can be negative | 
| ec_rate      | EC consumption rate per-second (optional) | 
| toggle       | true if the effect can be toggled on/off | false
| active       | name of animation to play when enabling/disabling | 

***
### GravityRing
Used by the *Gravity Ring* part.

| PROPERTY     | DESCRIPTION                  | DEFAULT 
| -------------|------------------------------|------
| ec_rate      | ec consumed per-second when deployed | 
| deploy       | a deploy animation can be specified | 
| rotate       |a rotate loop animation can be specified | 

***
### Greenhouse
Simulate a greenhouse. The crop grow over time, then it is harvested as a resource. Growth has lighting requirements, that can be satisfied from the environment and from the integrated lamps. Additional requirements can be specified, such as input resources, minimal pressure and maximal radiation. By-product resources can be produced.

| PROPERTY     | DESCRIPTION                  | DEFAULT 
| -------------|------------------------------|-----------
| crop_resource        | name of resource produced by harvests | 
| crop_size            | amount of resource produced by harvests | 
| crop_rate            | growth per-second when all conditions apply | 
| ec_rate              | EC/s consumed by the lamp at max capacity, set to 0 to disable the lamp | 
| light_tolerance      | minimum lighting flux required for growth, in W/m^2 | 
| pressure_tolerance   | minimum pressure required for growth, in sea level atmospheres (optional) | 
| radiation_tolerance  | maximum radiation allowed for growth in rad/s, considered after shielding is applied (optional) | 
| lamps                | object with emissive texture used to represent intensity graphically | 
| shutters             | animation to manipulate shutters | 
| plants               | animation to represent plant growth graphically | 

Resources requirements (other than EC for the lamps) and by-products are specified using the stock *resHandler* specification:
```
INPUT_RESOURCE
{
  name = Water
  rate = 0.00023148
}

OUTPUT_RESOURCE
{
  name = Oxygen
  rate = 0.00463
}
```

***
### Habitat
The part has an internal habitat.

| PROPERTY     | DESCRIPTION                  |  DEFAULT 
| -------------|------------------------------|-----------
| volume       | habitable volume in m³, deduced from bounding box if not specified | 
| surface      | external surface in m², deduced from bounding box if not specified | 
| inflate      | inflate animation, if any | 
| toggle       | show the enable/disable toggle | true

***
### HardDrive
Act as a part interface to access the vessel drive, where data files are stored.

_It has no properties_.

***
### Harvester
Similar to the stock resource harvester. The differences are that the output doesn't scale with concentration, instead it is as specified above a threshold and zero below it.

| PROPERTY        | DESCRIPTION                  | DEFAULT 
| ----------------|------------------------------|-----
| title           | name to show on ui | 
| type            | type of resource, same values accepted by stock harvester | 0
| resource        | resource to extract | 
| min_abundance   | minimal abundance required, in the range [0,1] |
| min_pressure    | minimal pressure required, in kPA |
| rate            | amount of resource to extract per-second, when abundance is above threshold |
| ec_rate         | amount of EC consumed per-second, irregardless of abundance |
| drill           | the drill transform | 

***
### Laboratory
Transform non-transmissible data into transmissible data, over time.

| PROPERTY        | DESCRIPTION                  | DEFAULT 
| ----------------|------------------------------|----
| ec_rate         | ec consumed per-second       | 
| analysis_rate   | analysis speed in Mb/s       | 
| researcher      | required crew for analysis, in the format `trait@level` | 

***
### PlannerController
The *Planner* simulate resource consumption and production for many types of modules, and most of the time it is useful to being able to toggle these on and off in the VAB to simulate different scenarios for the vessel.

Some modules do not offer any way to toggle them on and off in the VAB, and that's where the *PlannerController* comes in: once added to a part, it will add an editor-only toggle button. The *Planner* will then consider or ignore all modules in that part depending on the toggle button state.

| PROPERTY        | DESCRIPTION                  | DEFAULT 
| ----------------|------------------------------|--------
| toggle          | true to show the toggle button in editor |  true
| considered      | true to consider the part modules in planner by default | false

***
### ProcessController
This module helps implementing a nice scheme to provide converter-like modules in a vessel, while keeping the computation independent on the number of individual converters.

The trick is using a Process with a resource level as modifier, using an hidden pseudo-resource created ad-hoc (eg: _WaterRecycler_).

This module then add that resource to its part automatically, and provide a way to _'start/stop'_ the process by a part UI button. Under the hood, starting and stopping the process is implemented by merely setting the resource flow to true and false respectively.

| PROPERTY        | DESCRIPTION                  | DEFAULT 
| ----------------|------------------------------|-----
| resource        | pseudo-resource to control | 
| title           | name to show on ui | 
| desc            | description to show on tooltip | 
| capacity        | amount of pseudo-resource to add | 1.0
| toggle          | show the enable/disable toggle | true
| running         | start the process by default | false

***
### Reliability
Disable other modules when a _failure_ happen.

| PROPERTY        | DESCRIPTION                  | DEFAULT 
| ----------------|------------------------------|------
| string          | component module name        | 
| mtbf            | mean time between failures, in seconds |  21600000.0
| repair          | trait and experience required for repair, in the form `trait@experience` | 
| title           | short description of component | 
| redundancy      | redundancy group             | 
| extra_cost      | extra cost for high-quality, in proportion of part cost | 0.0
| extra_mass      | extra mass for high-quality, in proportion of part mass | 0.0

***
### Sensor
Add environmental readings to a part UI, and to the *telemetry* panel in *Monitor*.

| PROPERTY        | DESCRIPTION                  | DEFAULT 
| ----------------|------------------------------|------
| type            | type of sensor               | 
| pin             | pin animation driven by telemetry value | 

These type of sensors are available:

| TYPE | READINGS
|------|-----------
| temperature | external vessel temperature in K
| radiation | environment radiation at vessel position, in rad/s (before shielding is applied)
| pressure | environment pressure in kPA
| gravioli | number of negative gravioli particles detected

***
### Patch injection
The features enabled are specified by the user in Settings, and detected automatically from the modifiers used in the current profile. Then they are used to inject MM patches on-the-fly at loading time, so that it is possible to do conditional MM patching depending on the features enabled by using `:NEEDS[FeatureXXX]`. Likewise it is possible to use `:NEEDS[ProfileYYY]` to do conditional MM patching depending on the current profile.

| FEATURE      | HOW IS DEFINED | WHAT DOES ENABLE
|--------------|----------------|----
| Reliability  | user-specified | component malfunctions and critical failures
| Signal       | user-specified | the signal system
| Science      | user-specified | the science system
| SpaceWeather | user-specified | coronal mass ejections
| Automation   | user-specified | script ui and automatic execution
| Radiation    | detected from modifiers used | simulation and rendering of radiation
| Shielding    | detected from modifiers used | shielding resource added to habitats
| LivingSpace  | detected from modifiers used | volume is calculated for habitats
| Comfort      | detected from modifiers used | comforts parts are added
| Poisoning    | detected from modifiers used | co2 level is simulated in habitats
| Pressure     | detected from modifiers used | atmosphere pressure is simulated in habitats
| Habitat      | one or more other features require it  | the habitat module is added to parts