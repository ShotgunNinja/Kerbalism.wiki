Ah, the *Scrubber*. That wonderful piece of technology that our engineers managed to put together, somehow not distracted by spherical cows for once.

Embedded in all manned pods, it will reclaim back some of the used *Oxygen* at the expense of *ElectricCharge*, when enabled.

###State
Right click on any pod that has an embedded scrubber to see its current state and to enable or disable it.

You can also enable and disable Scrubbers in the editor, both to set the initial state at launch and to have the [[Planner]] include it in its calculations or not. It is enabled by default.

| STATE          | DESCRIPTION
| ---------------| -----------
| Off            | Disabled by the player
| No power       | There is not enough *ElectricCharge*
| No CO2         | There is not enough *CO2* (a pseudo-resource produced by Kerbals, you don't see it)
| Running        | The *Scrubber* is running, all values nominal
| Intake         | The vessel is inside a breathable atmosphere, *Oxygen* tanks are refilling

###Efficiency
All scrubbers have a level of *efficiency*, determined at time of launch by the techonological progress of your space agency. You can't upgrade a scrubber after its vessel has been launched.

Efficiency *does* make the difference: it start at a modest level but rise rapidly with each new related technology.

| TECHNOLOGY                  | EFFICIENCY    | EFFECT ON LIFE EXPECTANCY **
| --------------------------- |:-------------:| --:
| start                       | *50%*         | 2.0
| miniaturization             | *60%*         | 2.5
| precision engineering       | *70%*         | 3.3
| science tech                | *80%*         | 5.0
| experimental science        | *90%*         | 10.0
** *compared to not having a scrubber*