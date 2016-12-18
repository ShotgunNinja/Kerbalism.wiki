### Profiles
Profiles are just glorified .cfg files that contain a set of rules. These files can contain ConfigNode definitions and MM patches as well, of course. A few profiles are included in the profiles/ directory, including the default one that implement all the mechanics as this wiki describes. Profiles are just a convention used by Kerbalism. Feel free to define the rules and features anywhere, as long as it is inside a .cfg file in the GameData folder.

### Rule
A rule describe a mechanic that increment an accumulator per-kerbal based on the environment and the availability of resources. When the accumulator reach fatal threshold, the kerbal is killed. In alternative is possible to trigger a random unplanned event in the vessel.

| PROPERTY     | DESCRIPTION                  | TYPE     | DEFAULT 
| -------------|------------------------------|----------|---------
| name         | unique name for the rule     | string   |         
| input        | resource consumed, if any    | string   |
| output       | resource produced, if any    | string   |
| interval     | if 0 the rule is executed per-second, else it is executed every 'interval' seconds | double | 0.0
| rate         | amount of input resource to consume at each execution | double | 0.0
| ratio        | ratio of output resource in relation to input consumed, deduced automatically from input and output density ratio if not specified | double | 0.0
| degeneration | amount to add to the property at each execution, when we must degenerate | double | 0.0
| variance     | variance for property rate, unique per-kerbal and in range `[1.0-variance, 1.0+variance]` | double | 0.0
| modifiers    | comma-separed list of modifiers influencing the rule | string | 
| breakdown         | trigger a unplanned random event in the vessel, instead of killing the kerbal | bool | false
| warning_threshold | threshold of degeneration used to show warning messages and yellow status color | double | 0.33
| danger_threshold  | threshold of degeneration used to show danger messages and red status color | double | 0.66
| fatal_threshold   | threshold of degeneration used to show fatal messages and kill/breakdown the kerbal double | 1.0
| warning_message   | messages shown when degeneration goes above warning threshold, you can use _message macros_ here. | string | 
| danger_message    | messages shown when degeneration goes above danger threshold, you can use _message macros_ here. | string | 
| fatal_message     | messages shown when degeneration goes above fatal threshold, you can use _message macros_ here. | string | 
| relax_message     | messages shown when degeneration goes back below warning threshold, you can use _message macros_ here. | string | 

### Supply
A supply definition describe how a specific Resource is:
. amount added to all manned pods, in proportion of crew capacity
. capacity added to EVA Kerbals, that will then take the resources when going out on EVa
. amount gifted to resque contracts victims
. warning and danger levels for the resource, and messages to show

| PROPERTY       | DESCRIPTION                  | TYPE     | DEFAULT 
| ---------------|------------------------------|----------|---------
| resource       | name of resource             | string   | 
| on_pod         | how much resource to add to manned parts, per-kerbal | double | 0.0
| on_eva         | how much resource to take on eva, if any | double | 0.0
| on_resque      | how much resource to gift to resque missions | double | 0.0 
| empty          | set initial amount to zero | bool | false
| low_threshold  | at what level the resource is considered low | double | 0.15
| low_message    | messages shown when level goes below low threshold, you can use _message macros_ here. | string | 
| empty_message  | messages shown when level goes below low threshold, you can use _message macros_ here. | string | 
| refill_message | messages shown when level goes below low threshold, you can use _message macros_ here. | string | 

### Process
Processes are 'vessel-wide' resource conversions, with rates that can be influenced by the environment, habitat conditions, and level of resources.

| PROPERTY       | DESCRIPTION                     | TYPE     | DEFAULT 
| ---------------| ---------------------------------|----------|---------
| name           | unique name for the process     | string   | 
| modifiers      | comma-separed list of modifiers | string   |
| input          | one or more input resource names and rates, in the format `input = resource@rate' | string |
| output         | one or more output resource names and rates, in the format `output = resource@rate' | string |
| dump           | dump excess output overboard | bool | true

### Modifiers
The resource consumption and property degeneration rate of a *rule* can be multiplied by values determined from environment, habitat conditions, and resource levels. Multiple modifiers can be combined together.

| MODIFIER          | RATES ARE MULTIPLIED BY
| ------------------|------------------------------- |
| breathable        | zero inside the atmosphere of the home planet and above 25kPA of atmospheric pressure, 1.0 otherwise
| temperature       | absolute difference between the external temperature, and the survival range that is specificable in settings.
| radiation         | incoming radiation at the vessel position, in rad/s
| shielding         | _shielding factor_, computed from the level of Shielding resource
| volume            | volume in m^3 of all enabled habitats in the vessel
| surface           | surface in m^2 of all enabled habitats in the vessel
| living_space      | the _volume_ per-capita, normalized against an ideal living space
| comfort           | the _comfort factor_, computed from the Comfort providers in the vessel
| pressure          | the _pressure factor_, or 1.0 if _Atmosphere_ level is above threshold (both specified in settings)
| poisoning         | the _poisonign_factor_, or 1.0 if _WasteAtmosphere_ level is above shreshold (both specified in settings)
| per_capita        | the inverse of number of crew members, the effect on rates is a division by number of crew members
| _{resource name}_ | the level of resource specified

### Message macros
The messages specified in a *Rule* or a *Supply* can contain macros.

| MACRO          | REPLACED BY
| ---------------| ------------ 
| $NEWLINE       | The new line character
| $VESSEL        | The vessel name
| $KERBAL        | The Kerbal name. Empty for the resource level messages
| $ON_VESSEL     | Replaced by 'On $VESSEL, ' if the vessel is not the active one, or an empty string otherwise
| $HIS_HER       | Replaced by 'his' or 'her' based on Kerbal gender

###Features
The features enabled are specified by the user in Settings, and detected automatically from the modifiers used in the current profile. It is possible to do conditional MM patching depending on the features enabled by using `:NEEDS[FeatureXXX]`. Likewise it is possible to use `:NEEDS[ProfileYYY]` to do conditional MM patching depending on the current profile.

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