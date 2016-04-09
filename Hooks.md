In *Hooks.cs* you can find the class *Kerbalism_Hooks*, designed to permit to other mods to interact with Kerbalism without compiling against it nor depending on it in any way.

As you can see, there isn't much there actually, mostly because I couldn't think of anything else. You can request a new hook by raising an *Issue*.

###`bool HasKerbalism()`
Return true if Kerbalism is installed.

###`void DisableKerbal(string k_name, bool disabled)`
Disable or enable again resource consumption for a specific kerbal. It does nothing if Kerbalism isn't installed.
This can be useful, for example, if a mod put kerbals in some special state where life support resource consumption doesn't make sense *(eg: hibernation)*.