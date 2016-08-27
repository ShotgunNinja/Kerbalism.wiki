Under the hood, Kerbalism is a framework running arbitrary rules that consume resources and accumulate a value per-kerbal. These rules can be influenced by environment values like temperature, radiation or quality of life.

Without any rules, Kerbalism degenerate into a background resource simulation with an EC monitor/planner ui.


###Settings
In Settings.cfg you can tweak the environment simulation and other stuff.

| PROPERTY                 | DEFAULT  | DESCRIPTION
| ----------------|:--------:| ---
| SurvivalTemperature| *295* | Ideal living temperature in Kelvin
| SurvivalRange   | *0.0*    | Sweet spot around survival temperature
| QoL_FirmGround  | *1.0*    | The bonus applied to quality-of-life when landed on a celestial body
| QoL_PhoneHome   | *0.5*    | The bonus applied to quality-of-life when the vessel has a link home
| QoL_NotAlone    | *1.5*    | The bonus applied to quality-of-life when crew count is more than 1
| ShieldingEfficiency | *0.9* | Proportion of radiation blocked by shielding, when amount equal capacity
| StormRadiation  | *5.0* | Radiation during a solar storm, if outside a magnetosphere and in sunlight, in rad/h
| ExternRadiation | *0.04* | Radiation outside all radiation environments in rad/h
| StormMinTime | *2160000.0* | Minimum interval between storms in second, at a distance of 1 AU
| StormMaxTime | *8640000.0* | Maximum interval between storms in second, at a distance of 1 AU
| StormDuration | *21600.0* | Duration in second of a storm, after it hit a planetary system. Set to 0 to disable storms.
| StormEjectionSpeed | *1000000.0* | CME speed in m/s
| RemoteControlLink | *true* | If true, a link home is required to remotely control probes
| MonoPropellantOnEVA | *5.0* | Amount of monopropellant to bring on EVA
| MonoPropellantOnResque | *5.0* | Amount of monopropellant gifted to resque missions
| HeadlightCost | *0.005* | EC/s consumed by the EVA helmet headlights
| DeathReputationPenalty | *50.0* | Reputation penalty in case of death
| BreakdownReputationPenalty | *10.0* | Reputation penalty in case of breakdown
| MessageLength | *6.66* | How long messages remain on screen, in seconds
| AtmosphereDecay | *true* | Decay unloaded vessel orbits when inside an atmosphere
| ShowFlux | *false* | Show data about solar, albedo and celestial body flux in vessel info window
| ShowRates | *false* | Show consumption and production rates in vessel info window
| RelativisticTime | *false* | Enable relativistic time dilation effects on resource consumption and production
| LightSpeedScale | *1.0* | Scale light speed for the relativistic time dilation effect

###Rule
A rule describe a mechanic that increment an accumulator per-kerbal based on the environment and the availability of resources. Have a look in the profiles/ directory to see some examples.

| PROPERTY          | DEFAULT | DESCRIPTION
| ------------------| :-----: | ------------------------------
| name              |         | Unique name for the rule
| resource_name     | *empty* | Name of resource consumed, if any
| waste_name        | *empty* | Name of waste resource produced, if any
| waste_ratio       | *1.0*   | Amount of waste produced, in proportion to resource
| rate              | *0.0*   | Resource consumed per-second, or per-interval if interval is more than 0
| interval          | *0.0*   | Resource is consumed and property degenerated continuously if interval is 0, and every *interval* seconds if interval is more than 0
| degeneration      | *0.0*   | Rate of degeneration for the Kerbal property per-second, or per-interval if interval is more than 0
| variance          | *0.0*   | If specified, degeneration is influenced by a unique value per-kerbal
| modifier          | *empty* | Influence resource consumption and property degeneration using the environment (*read below*), accept a comma-separed list
| on_pod            | *0.0*   | The amount of resource to add to manned pods, per-kerbal
| on_eva            | *0.0*   | The amount of resource to bring on EVA
| on_resque         | *999.0* | The amount of resource gifted to resque missions
| waste_buffer      | *10.0*  | How many days worth of waste capacity to add to manned pods
| hidden_waste      | *false* | If true, the waste resource in pods will be hidden. If false, the resource definition will determine visibility.
| massless_waste    | *false* | If true, the waste resource in pods will be massless. If false, the resource definition will determine density.
| breakdown         | *false* | If true, a problematic event is generated instead of the Kerbal death
| warning_threshold | *0.33*  | The degeneration threshold that turn the heart/brain icon yellow and display a warning message
| danger_threshold  | *0.66*  | The degeneration threshold that turn the heart/brain icon red and display a danger message
| fatal_threshold   | *1.0*   | The degeneration threshold that trigger Kerbal death, or a problematic event if breakdown is true
| warning_message   | *empty* | If specified, the message to display when degeneration reach the *warning_threshold*. Can contain macros (*read below*).
| danger_message    | *empty* | If specified, the message to display when degeneration reach the *danger_threshold*. Can contain macros (*read below*).
| fatal_message     | *empty* | If specified, the message to display when degeneration reach the *fatal_threshold*. Can contain macros, *read below*
| relax_message     | *empty* | If specified, the message to display when degeneration goes back up to *warning_threshold*. Can contain macros, *read below*
| low_threshold     | *0.15*  | The resource level threshold that turn the supply icon yellow and display a message
| low_message       | *empty* | If specified, the message to display when resource level reach the *low_threshold*. Can contain macros (*read below*).
| empty_message     | *empty* | If specified, the message to display when resource level reach *zero*. Can contain macros (*read below*).
| refill_message    | *empty* | If specified, the message to display when resource level goes back up to *low_threshold*. Can contain macros (*read below*).

###Environment modifiers
The resource consumption and property degeneration rate of a *rule* can be influenced by the environment by specifing a *modifier*. The rates are multiplied by the result of a specific formula.

| MODIFIER          | FORMULA | DESCRIPTION
| ------------------| ------- | ------------------------------ |
| breathable        | `breathable(v) ? 0.0 : 1.0` | Only consume/degenerate outside breathable atmosphere
| temperature       | `max(abs(ext_temperature - survival_temperature) - survival_range, 0.0)` | Influence consumption/degeneration using external temperature
| radiation         | `env_radiation * (1.0 - shielding)` | Influence consumption/degeneration using environment radiation, after shielding is applied
| qol               | `1.0 / max(living_space * entertainment * other_bonuses, 1.0)` | Influence consumption/degeneration using the quality-of-life factor

###Message macros
The messages specified in a *rule* can contain macros.

| MACRO          | REPLACED BY
| ---------------| ------------ 
| $NEWLINE       | The new line character
| $VESSEL        | The vessel name
| $KERBAL        | The Kerbal name. Empty for the resource level messages
| $ON_VESSEL     | Replaced by 'On $VESSEL, ' if the vessel is not the active one, or an empty string otherwise
| $HIS_HER       | Replaced by 'his' or 'her' based on Kerbal gender

###Features
Kerbalism features can be enabled or disabled, and some are disabled automatically if other mods that overlap in functionality are detected. The features need to be explicitly enabled in a profile (or any other .cfg file). The default profile enable all features.

| FEATURE | HOW TO ENABLE | DISABLED AUTOMATICALLY
| ------- | ------------- | ------------------------------
| Signal  | `@Kerbalism:FOR[EnableSignal] {}` | When AntennaRange or RemoteTech are detected
| Malfunction | `@Kerbalism:FOR[EnableMalfunction] {}` | When DangIt is detected
| Scrubber | `@Kerbalism:FOR[EnableScrubber] {}` |
| Shielding | `@Kerbalism:FOR[EnableShielding] {}` |

###Antenna Scopes
It is possible to define new _scopes_ for antenna ranges, as well as redefining the default one.

```
AntennaScope
{
  name = your_custom_scope // create a new scope
  range = 1e12
}

AntennaScope
{
  name = orbit // re-define a default scope
  range = 1e6
}
```

###Profiles
Profiles are just glorified .cfg files that contain a set of rules. These files can contain ConfigNode definitions and MM patches as well, of course. A few profiles are included in the profiles/ directory, including the default one that implement all the mechanics as this wiki describes. Profiles are just a convention used by Kerbalism. Feel free to define the rules and features anywhere, as long as it is inside a .cfg file in the GameData folder.


###Radiation environments
The radiation environments of celestial bodies are specified by defining 'models' and associating them to 'bodies'.

```
// create a model
RadiationModel
{
  name = irregular

  has_pause = true
  pause_radius = 1.25
  pause_compression = 1.1
  pause_extension = 0.75
  pause_height_scale = 1.0
  pause_deform = 0.1
  pause_quality = 60
}

// assign it to one or more bodies
RadiationBody
{
  name = Duna
  radiation_model = irregular
  radiation_pause = -0.003
}
```
###RadiationModel
A radiation model define the signed distance functions that determine the shapes of the inner belt, outer belt and magnetopause. The model can then be assigned to one or more celestial bodies using _RadiationBody_.

The inner belt is a torus. The 'a' radius define the distance from the section center to the origin. The 'b' radius define the radius of the section.

The outer belt is the boolean subtraction of a torus with another one. The second torus is equal to the first, except for the fact that the 'b' radius is reduced by a border factor. This in turn is not constant everywhere but fade from 'outer_border_start' at the origin to 'outer_border_end' at the domain boundary.

The magnetopause is simply a sphere. Deform it along the body->sun vector to define a magnetotail.

All values are in body radii.

| PROPERTY                 | DEFAULT  | DESCRIPTION
| ----------------|:--------:| ---
| name| | Unique name for the radiation model
| has_inner | *false* | True if the model has an inner radiation belt
| inner_dist | | Inner belt torus 'a' radius
| inner_radius | | Inner belt torus 'b' radius
| inner_compression | *1.0* | Deform space along the body->sun vector, in direction of the sun
| inner_extension | *1.0* | Deform space along the body->sun vector, in opposite direction of the sun
| inner_quality | *30.0* | Quality of border for rendering purposes, only influence precomputation time
| inner_deform | *0.0* | Deform the surface using a sum of sine waves
| has_outer | *false* | True if the model has an outer radiation belt
| outer_dist | | Outer belt torus 'a' radius
| outer_radius | | Outer belt torus 'b' radius
| outer_compression | *1.0* | Deform space along the body->sun vector, in direction of the sun
| outer_extension | *1.0* | Deform space along the body->sun vector, in opposite direction of the sun
| outer_border_start | *0.1* | Outer belt border extension at the origin
| outer_border_end | *1.0* | Outer belt border extension at the domain boundary
| outer_deform | *0.0* | Deform the surface using a sum of sine waves
| outer_quality | *40.0* | Quality of border for rendering purposes, only influence precomputation time
| has_pause | *false* | True if the model has a magnetopause
| pause_radius | | Magnetopause radius
| pause_compression | *1.0* | Deform space along the body->sun vector, in direction of the sun
| pause_extension | *1.0* | Deform space along the body->sun vector, in opposite direction of the sun
| pause_height_scale | *1.0* | Deform space along the magnetic axis vector
| pause_deform | *0.0* | Deform the surface using a sum of sine waves
| pause_quality | *20.0* | Quality of border for rendering purposes, only influence precomputation time

###RadiationBody
Assign a _RadiationModel_ to a celestial body, and define the strength of the radiation inside the zones delimited by the signed distance functions.

The final environment radiation at a point is determined by walking the 'body chain' and summing all contributions for that point. When the top of the chain is reached the radiation value from Settings.ExternRadiation is added.

Radiation values in a zone can be negative.

| PROPERTY                 | DEFAULT  | DESCRIPTION
| ----------------|:--------:| ---
| name| | Name of the celestial body
| model | | Name of the _RadiationModel_
| radiation_inner | | Radiation contribution inside the inner belt, in rad/h
| radiation_outer | | Radiation contribution inside the outer belt, in rad/h
| radiation_pause | | Radiation contribution inside the magnetopause, in rad/h
