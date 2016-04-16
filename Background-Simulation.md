At the core of Kerbalism lie a *coherent background simulation* of the mechanics and the resources. There is no significant difference between the behaviour of a loaded and an unloaded vessel.

###Kerbalism mechanics
*All* mechanics also work in background, in the exact same way they work for loaded vessels. *If a mechanic wasn't possible to implement in background coherently, it was discarded during design.*

###Resource production and consumption
All components that produce or consume resources also work in background, *coherently*. This include all resources and modules introduced by Kerbalism as well as probe cores, solar panels, generators of all kinds, fuel cells, drills, ISRU converters, and even SCANsat modules.

###ISRU
The stock game simulate background ISRU components *post-facto*, after you load them (equivalent to integrating a simulation in a single step at the end). Obviously, this can only work in the simplest cases and indeed does break even in moderately complex setups *(just a drill, an ore container and a converter are enough to break it)*.

Kerbalism **completely replace this behaviour**, simulating the production and consumption of unloaded vessels *over time* (a  proper integration of the simulation). This work in all cases, even the most complex ones. You are welcome.