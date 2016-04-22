In *Hooks.cs* you can find the class *Kerbalism_Hooks*, designed to permit interaction with Kerbalism from other mods  without compiling against it. Just copy its source somewhere in your code and call the functions.

As you can see, there isn't much there actually. Mostly because I couldn't think of anything else. You can request a new hook by raising an *Issue*.

###`HasKerbalism()`
Return true if Kerbalism is installed.

###`DisableKerbal(string k_name, bool disabled)`
Disable or re-enable Kerbalism mechanics for a specific Kerbal. It does nothing if Kerbalism isn't installed.
This can be useful, for example, if a mod put Kerbals in some special state where life support resource consumption doesn't make sense *(eg: hibernation)*. The disabled state is serialized.

###`InjectRadiation(string k_name, double rad_amount)`
Expose the specified Kerbal to an arbitrary amount of radiation, in *rad*.
Amount can be negative to remove radiation.
You probably want to scale the amount by TimeWarp.FixedDeltaTime if you are calling this function at every simulation step.