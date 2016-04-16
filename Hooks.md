In *Hooks.cs* you can find the class *Kerbalism_Hooks*, designed to permit interaction with Kerbalism from other mods  without compiling against it. Just copy its source somewhere in your code and call the functions.

As you can see, there isn't much there actually. Mostly because I couldn't think of anything else. You can request a new hook by raising an *Issue*.

###`bool HasKerbalism()`
Return true if Kerbalism is installed.

###`void DisableKerbal(string k_name, bool disabled)`
Disable or re-enable Kerbalism mechanics for a specific Kerbal. It does nothing if Kerbalism isn't installed.
This can be useful, for example, if a mod put Kerbals in some special state where life support resource consumption doesn't make sense *(eg: hibernation)*. The disabled state is serialized.