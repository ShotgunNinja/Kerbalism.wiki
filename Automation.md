Components in a vessel can be turned on and off automatically by environmental conditions. The set of component changes is stored in scripts, and a simple editor UI is provided. When a specified change in conditions is detected, the relative script is executed on a vessel. This work transparently for loaded and unloaded vessels. 

***
### Scripts
A script represent a list of state changes for all vessel components. Each component can be set in one of three states: _don't care_, _on_ or _off_. 

***
### Editor
There is a simple graphical editor for the Scripts conditions. It can be opened by clicking on the 'Scripts' icon in the Monitor UI. Click on the arrows in the window title to select one of the scripts, or the special _direct control_ mode. Then click on the components to change their state.

***
### Direct control
The Script editor UI can also serve as a simple way to change the state of single components without clicking on the part first. This work even for unloaded vessels. The state of each component is also reported: this is not much informative usually, but can act as a sort of summary of the overall vessel status.

***
### Conditions
Scripts are triggered by the following conditions

| CONDITION  | TRIGGER
|------------|-------------------------------------------
| landed     | vessel state switch to landed
| atmo       | entering atmosphere
| space      | reaching space
| sunlight   | sun return visible
| shadow     | sun get occluded
| power_high | EC level goes above 85%
| power_low  | EC level goes below 15%
| rad_low    | radiation goes below 0.02 rad/h
| rad_high   | radiation goes above 0.05 rad/h
| linked     | signal is regained
| unlinked   | signal is lost
| eva_out    | going out on eva
| eva_in     | coming back from eva
| action[0-5]| press [0-5], on the active vessel

***
### Supported modules
Only these modules are supported by the automation system:

| MODULE  | ACTION
|--------------------|---------|----------------------------------
| Antenna | Extend/Retract
| Emitter | Enable/Disable
| Greenhouse | Enable/Disable
| Harvester | Start/Stop
| Laboratory | Start/Stop
| Process Controller | Start/Stop
| Gravity Ring       | GravityRing | Enable/Disable
| ModuleDeployableSolarPanel | Extend/Retract
| ModuleGenerator | Start/Stop
| ModuleLight (and some derivates) | Turn on/off
| ModuleResourceConverter (and some derivates) | Start/Stop
| ModuleResourceHarvester | Start/Stop
| SCANsat | Start/Stop scanning
| ModuleSCANresourceScanner | Start/Stop scanning

