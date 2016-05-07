Under the hood, Kerbalism is a framework running arbitrary rules that consume resources and accumulate a value per-kerbal. These rules can be influenced by environment values like temperature, radiation or quality of life.

Without any rules, Kerbalims degenerate into a background resource simulation with an EC monitor/planner ui.

###Rule
Documentation coming soon

###Profiles
Documentation coming soon

###Settings
In Settings.cfg you can tweak the environment simulation.

| PROPERTY                 | DEFAULT  | DESCRIPTION
| ----------------|:--------:| ---
| SurvivalTemperature| *295* | Ideal living temperature in Kelvin
| SurvivalRange   | *0.0*    | Sweet spot around survival temperature
| QoL_LivingSpace | *1.0*    | Scale the living space factor, for the quality-of-life mechanic
| QoL_FirmGround  | *0.5*    | The bonus applied to quality-of-life when landed on a celestial body
| QoL_PhoneHome   | *0.5*    | The bonus applied to quality-of-life when the vessel has a link home
| QoL_NotAlone    | *0.5*    | The bonus applied to quality-of-life when crew count is more than 1
| CosmicRadiation | *0.0000055555* | Radiation outside a magnetosphere in rad/s
| StormRadiation  | *0.0005555555* | Radiation during a solar storm, if outside a magnetosphere and in sunlight
| BeltRadiation   | *0055555555* | Radiation at the center of a radiation belt, relative to the home body magnetic strength
| ShieldingEfficiency | *0.95* | Proportion of radiation blocked by shielding, when amount equal capacity
| MagnetosphereFalloff | *0.33* | Size of the area outside the magnetopause where the field strength fade off, proportional to magnetosphere radius
| BeltFalloff | *0.1* | Size of the area around the belt center where the radiation strength fade off, proportional to belt distance from the body
| StormMinTime | *2160000.0* | Minimum interval between storms in second, at a distance from the sun equal to the home body one
| StormMaxTime | *8640000.0* | Maximum interval between storms in second, , at a distance from the sun equal to the home body one
| StormDuration | *21600.0* | Duration in second of a storm, after it hit a planetary system. Set to 0 to disable storms.
| StormEjectionSpeed | *1000000.0* | CME speed in m/s
| MonoPropellantOnEVA | *5.0* | Amount of monopropellant to bring on EVA
| MonoPropellantOnResque | *5.0* | Amount of monopropellant gifted to resque missions
| HeadlightCost | *0.005* | EC/s consumed by the EVA helmet headlights
| DeathReputationPenalty | *50.0* | Reputation penalty in case of death
| BreakdownReputationPenalty | *10.0* | Reputation penalty in case of mental breakdown
| MessageLength | *6.66* | How long will messages remain on screen, in seconds