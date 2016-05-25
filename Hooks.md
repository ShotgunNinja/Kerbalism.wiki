In *Hooks.cs* you can find the class *Kerbalism_Hooks*, designed to permit interaction with Kerbalism from other mods  without compiling against it. Just copy its source somewhere in your code and call the functions.
You can request a new hook by raising an *Issue*.

All the functions works coherently if the vessel is loaded or unloaded unless otherwise noted, and are safe to call if Kerbalism isn't installed.

###`HasKerbalism()`
Return true if Kerbalism is installed.

###`Message(string msg)`
Post something using Kerbalism message system.

###`Kill(Vessel v, ProtoCrewMember c)`
Kill a Kerbal. This works with EVA Kerbals too, they'll be left floating in space.

###`Breakdown(Vessel v, ProtoCrewMember c)`
Trigger a problematic event instead of killing the Kerbal.

###`DisableKerbal(string k_name, bool disabled)`
Disable or re-enable Kerbalism mechanics for a specific Kerbal.
This can be useful, for example, if a mod put Kerbals in some special state where life support resource consumption doesn't make sense *(eg: hibernation)*. The disabled state is serialized.

###`InjectRadiation(string k_name, double rad_amount)`
Expose the specified Kerbal to an arbitrary amount of radiation, in *rad*.
Amount can be negative to remove radiation.
You probably want to scale the amount by _TimeWarp.FixedDeltaTime_ if you are calling this function at every simulation step.

###`InSunlight(Vessel v)`
Return true if the vessel is in sunlight.

###`Breathable(Vessel v)`
Return true if the vessel is inside a breathable atmosphere.

###`RadiationLevel(Vessel v)`
Return environment radiation at the vessel position, in rad/s.

###`LinkStatus(Vessel v)`
Return the link state of a vessel:
- 0: no link
- 1: indirect link (relayed)
- 2: direct link

###`Malfunctions(Vessel v)`
Return how badly the malfunction situation is on a vessel:
- 0: no malfunction
- 1: at least a component had a malfunction
- 2: at least a component had a serious malfunction

###`StormIncoming(Vessel v)`
Return true if a CME is inbound toward the planetary system of the specified vessel.

###`StormInProgress(Vessel v)`
Return true if a solar storm is over the planetary system of the specified vessel.

###`InsideMagnetosphere(Vessel v)`
Return true if the vessel is inside a magnetosphere.

###`InsideBelt(Vessel v)`
Return true if the vessel is inside a radiation belt.

###`LivingSpace(string k_name)`
Return the living space factor for the internal space that contain the specified kerbal.

###`Entertainment(string k_name)`
Return the entertainment factor for the internal space that contain the specified kerbal.

###`Shielding(string k_name)`
Return the shielding factor for the internal space that contain the specified kerbal.

###`Malfunctioned(Part part)`
Return true if a part in a loaded vessel has one or more malfunctions.

###`Repair(Part part)`
Repair a malfunctioned part in a loaded vessel.
