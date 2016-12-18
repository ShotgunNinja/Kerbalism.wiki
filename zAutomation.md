Components in a vessel can be turned on and off automatically by environmental conditions. When a specified change in conditions is detected, the relative script is executed on a vessel. This work transparently for loaded and unloaded vessels. The set of component changes is stored in scripts, and a simple editor UI is provided.

### Scripts
A script represent a list of changes for all vessel components. Each one can be one of the states _don't care_, _on_ and _off_. 

### Conditions
Scripts are triggered by the following conditions

| CONDITION  | TRIGGER
|------------|-------------------------------------------
| landed     | vessel state switch to landed
| atmo       | entering atmosphere
| space      | reaching space
| sunlight   | sun return visible
| shadow     | sun get occluded
| power_high | called when ec level goes above 15%
| power_low  | called when ec level goes below 15%
| rad_low    | called when radiation goes below 0.05 rad/h
| rad_high   | called when radiation goes above 0.05 rad/h
| linked     | called when signal is regained
| unlinked   | called when signal is lost
| eva_out    | called when going out on eva
| eva_in     | called when coming back from eva
| action[0-5]| called when pressing [0-5], on the active vessel

### Script editor
There is a simple graphical editor for the Scripts conditions. It can be opened by clicking on the 'Scripts' icon in the Monitor UI. Click on the arrows in the window title to select one of the scripts, or the special _direct control_ mode. Then click on the components to change their state.

### Direct control
The Script editor UI can also serve as a simple way to change the state of single components without clicking on the part first. This work even for unloaded vessels. When the UI is in direct control mode, it show the component status. This is not much informative usually, but can act as a sort of summary of the vessel status.

### Supported components
Only some components are supported, as that require special handling. This is a list of what's available for now, and how the _on_ and off_ states are used:

| COMPONENT          | MODULE  | ACTION
|--------------------|---------|----------------------------------
| Antenna            | Antenna | Extend/Retract
| Stock Converter    | ModuleResourceConverter, ModuleKPBSConverter, FissionReactor | Start/Stop
| Stock Harvester    | ModuleResourceHarvester | Start/Stop
| Emitter            | Emitter | Enable/Disable
| Stock Generator    | ModuleGenerator | Start/Stop
| Greenhouse         | Greenhouse | Enable/Disable
| Harvester          | Harvester | Start/Stop
| Laboratory         | Laboratory | Start/Stop
| Light              | ModuleLight, ModuleColoredLensLight, ModuleMultiPointSurfaceLight | Turn on/off
| Panel              | ModuleDeployableSolarPanel | Extend/Retract
| Process Controller | ProcessController | Start/Stop
| Gravity Ring       | GravityRing | Enable/Disable