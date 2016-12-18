### Antenna
Antenna modules should go to parts that transmit data.

| PROPERTY     | DESCRIPTION                  | TYPE     | DEFAULT 
| -------------|------------------------------|----------|---------
| AntennaType  | type of antenna - one of 'low_gain' or 'high_gain' | string 
| cost         | cost of transmission in EC/s | double | 
| rate         | transmission rate at zero distance in Mb/s | double |
| dist         | distance at which transmission rate drop to zero | double |

### Comfort
Add the comform module to parts that provide comforts, in some sense.

| PROPERTY     | DESCRIPTION                  | TYPE     | DEFAULT 
| -------------|------------------------------|----------|---------
| bonus        | the comfort bonus provided   |
| desc         | short description shown in part tooltip |

These are the comfort bonuses supported. Their actual contribution to the _comfort_factor_ is determined from user settings. Some of the bonuses are provide from environmental conditions, but can also be provided by parts.

| COMFORT     | CONDITION
| ------------|------------------------
| firm-ground | vessel is landed
| not-alone   | more than 1 crew member in the vessel
| call-home   | vessel can communicate with DSN
| exercise    | no conditions, provided only by parts 
| panorama    | no conditions, provided only by parts

Some stock parts provide a comfort bonus, if the feature is enabled.

| PART        | BONUS
|-------------|--------------
| Hithiker    | exercise
| Cupola      | panorama
| Octo2 probe core | not-alone

### Configure
![](https://img.shields.io/badge/Status-TODO-red.svg?style=plastic)

### Emitter
Add the emitter module to the parts that are supposed to generate radiation, or that provide active radiation shielding.

| PROPERTY     | DESCRIPTION                  | TYPE     | DEFAULT 
| -------------|------------------------------|----------|---------
| radiation    | radiation in rad/s, can be negative | double
| ec_rate      | EC consumption rate per-second (optional) | double
| toggle       | true if the effect can be toggled on/off | bool
| active       | name of animation to play when enabling/disabling | string

### GravityRing
The GravityRing module provide the `firm-ground` bonus to a vessel, irregardless of the current situation.

| PROPERTY     | DESCRIPTION                  | TYPE     | DEFAULT 
| -------------|------------------------------|----------|---------
| ec_rate      | ec consumed per-second when deployed | double
| deploy       | a deploy animation can be specified | string
| rotate       |a rotate loop animation can be specified | string

### Greenhouse
The Greenhouse module can simulate interesting greenhouse mechanics. The crop can require specific resources, lighting, pressure and radiation levels. By-product resources are also produced.

| PROPERTY     | DESCRIPTION                  | TYPE     | DEFAULT 
| -------------|------------------------------|----------|---------
| crop_resource        | name of resource produced by harvests | string
| crop_size            | amount of resource produced by harvests | double
| crop_rate            | growth per-second when all conditions apply | double
| ec_rate              | EC/s consumed by the lamp at max capacity, set to 0 to disable the lamp | double
| light_tolerance      | minimum lighting flux required for growth, in W/m^2 | double
| pressure_tolerance   | minimum pressure required for growth, in sea level atmospheres (optional) | double
| radiation_tolerance  | maximum radiation allowed for growth in rad/s, considered after shielding is applied (optional) | double
| lamps                | object with emissive texture used to represent intensity graphically | string
| shutters             | animation to manipulate shutters | string
| plants               | animation to represent plant growth graphically | string

### Habitat
Add the Habitat to parts that can store kerbals, or otherwise make sense as part of the internal, possibly pressurized habitat.

| PROPERTY     | DESCRIPTION                  | TYPE     | DEFAULT 
| -------------|------------------------------|----------|---------
| volume       | habitable volume in m^3, deduced from bounding box if not specified | double
| surface      | external surface in m^2, deduced from bounding box if not specified | double
| inflate      | inflate animation, if any | string
| toggle       | show the enable/disable toggle | bool

### HardDrive
The HardDrive module act as a part interface to access the vessel drive, where data files are stored.

| PROPERTY     | DESCRIPTION                  | TYPE     | DEFAULT 
| -------------|------------------------------|----------|---------
| _no properties_

### Harvester
The Harvester module is similar to the stock resource harvester, with the exception that the extraction rate is as specified if the resource concentration is above a threshold, and zero if below.

| PROPERTY        | DESCRIPTION                  | TYPE     | DEFAULT 
| ----------------|------------------------------|----------|---------
| title           | name to show on ui | string
| type            | type of resource, same values accepted by stock harvester | int
| resource        | resource to extract | string
| min_abundance   | minimal abundance required, in percentual | double
| min_pressure    | minimal pressure required, in kPA | double
| rate            | rate of resource to extract when abundance is above threshold | double
| ec_rate         | rate of ec consumption per-second, irregardless of abundance | double
| drill           | the drill transform | string

### Laboratory
The Laboratory module replace the stock laboratory module. Non-transmissible data is analyzed in a lab, and become transmissible gradually over time.

| PROPERTY        | DESCRIPTION                  | TYPE     | DEFAULT 
| ----------------|------------------------------|----------|---------
| ec_rate         | ec consumed per-second       | double
| analysis_rate   | analysis speed in Mb/s       | double
| researcher      | required crew for analysis, in the format `trait@level` | string

### PlannerController
For some of the modules supported by the simulation and planner, it may be not possible or inconvenient to enable/disable the module in the VAB. This could be useful during design of the vessel. The PlannerController module address this situation: adding it to a part will add a toggle for the part UI, visible only in the editor, to let the planner consider or ignore all the modules in that part.

| PROPERTY        | DESCRIPTION                  | TYPE     | DEFAULT 
| ----------------|------------------------------|----------|---------
| toggle          | true to show the toggle button in editor | bool | true
| considered      | true to consider the part modules in planner by default | bool | false

### ProcessController
This module helps implementing a nice scheme to provide many converter-like modules in a vessel, while keeping the computation independent on the number of individual converters.

The trick is using a Process with a resource level as modifier, using a, hidden pseudo-resource created ad-hoc (eg: _WaterRecycler).

This module then add some amount of that resource to its part automatically, and provide a way to _'start/stop'_ the process by a part UI button. Under the hood, starting and stopping the process is implemented by merely setting the resource flow to true and false respectively.

| PROPERTY        | DESCRIPTION                  | TYPE     | DEFAULT 
| ----------------|------------------------------|----------|---------
| resource        | pseudo-resource to control | string
| title           | name to show on ui | string
| desc            | description to show on tooltip | string
| capacity        | amount of pseudo-resource to add | double | 1.0
| toggle          | show the enable/disable toggle | bool | true
| running         | start the process by default | bool | false

### Reliability
This module can disable other modules when a _failure_ happen.

| PROPERTY        | DESCRIPTION                  | TYPE     | DEFAULT 
| ----------------|------------------------------|----------|---------
| string          | component module name        | string
| mtbf            | mean time between failures, in seconds | double | 21600000.0
| repair          | trait and experience required for repair, in the form `trait@experience` | string
| title           | short description of component | string
| redundancy      | redundancy group             | string
| extra_cost      | extra cost for high-quality, in proportion of part cost | double | 0.0
| extra_mass      | extra mass for high-quality, in proportion of part mass | double | 0.0

### Sensor
Add this module to a part where you want to show some environmental readings in the part UI.

| PROPERTY        | DESCRIPTION                  | TYPE     | DEFAULT 
| ----------------|------------------------------|----------|---------
| type            | type of sensor               | string
| pin             | pin animation driven by readings | string

These type of sensors are available:

| TYPE | READINGS
|------|-----------
| temperature | external vessel temperature in K
| radiation | environment radiation at vessel position, in rad/s (before shielding is applied)
| solar flux | solar flux in W/m^2
| albedo flux | albedo radiation flux in W/m^2
| body flux | radiative cooling flux of the nearest body, in W/m^2