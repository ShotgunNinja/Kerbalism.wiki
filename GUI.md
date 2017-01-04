### Planner
A planner is provided in the editors to help design around the mechanics introduced.

The calculations are done relative to a target body and situation (that can be changed by clicking on the respective labels), assuming the sun is visible or in shadow (can be choosed by clicking on the little sun icon) and considering the crew currently assigned to the vessel in the VAB (keep pressed ALT to consider the whole vessel capacity instead).

Hover the mouse on an entry to show tooltips with explanations and additional informations.

![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/misc/img/gui/planner.png)

***
### Monitor
The *vessel monitor* is available in the space center, the tracking station and in flight. It show the state of your vessels and the Kerbals inside them.

![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/misc/img/gui/monitor.png)

The monitor will show a list of vessels, and a summary of its state represented with indicator icons.
From left to right:
- vessel name
- body name
- problem icons
- battery level
- supplies level
- reliability status
- signal status

Clicking on a vessel in the list will select it. The monitor will then show a panel about the vessel. Right-clicking anywhere in the monitor to de-select the vessel and go back to the list view.

In the vessel details, select what panel to display by left-clicking on the menu entries. Middle-click on the menu entries instead to popout that panel as a window.

**Groups and Filtering**

Next to the menu entries in *vessel details* you can see and change the *group* a vessel is assigned to. The group is just a string. When at least one of the vessel is assigned to a group, the *filter bar* will appear at the bottom of the monitor. Click on it and type a group string to hide all vessels except the members of that group.

![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/misc/img/gui/monitor-filter.gif)

**Problem icons**

|   |   |
|---|---|
|![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/sun-black.png) | Vessel is not in direct sunlight
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/storm-yellow.png) | Solar storm inbound
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/storm-red.png) | Solar storm in progress
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/radiation-yellow.png) | Exposed to intense radiation
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/radiation-red.png) | Exposed to extreme radiation
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/health-yellow.png) | Kerbal doesn't feel well
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/health-red.png) | Kerbal is about to die
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/brain-yellow.png) | Kerbal is stressed
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/brain-red.png) | Kerbal is breaking down
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/recycle-yellow.png) | CO2 level is above warning level
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/recycle-red.png) | CO2 level is above danger level
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/plant-yellow.png) | Greenhouse is not growing

**Battery icon**

|   |   |
|---|---|
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/battery-white.png) | *ElectricCharge* above warning threshold
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/battery-yellow.png) | *ElectricCharge* below warning threshold
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/battery-red.png) | No *ElectricCharge* left

**Supply icon**

|   |   |
|---|---|
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/box-white.png) | *Supply resources* above warning threshold
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/box-yellow.png) | *Supply resources* below warning threshold
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/box-red.png) | No *Supply resources* left

**Reliability icon**

|   |   |
|---|---|
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/wrench-white.png) | No failures
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/wrench-yellow.png) | One or more *malfunctions*
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/wrench-red.png) | One or more *critical failures*


**Signal icon**

|   |   |
|---|---|
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/signal-white.png) | Transmission rate above 5kbps
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/signal-yellow.png) | Transmission rate below 5kbps
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/signal-red.png) | No signal / Blackout

***
### Telemetry
This panel show readings from the vessel, including: crew vitals, resource supply levels, habitat and environment info. 

![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/misc/img/gui/telemetry.png)

***
### Device manager
This panel can be used as an editor for scripts, but also to show and control the status of all components in a vessel.

![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/misc/img/gui/dev-manager.png)

***
### File manager
This panel permit to visualize files stored in a vessel drive, flag them for transmission or analysis, and delete them. Hovering on a file will display a tooltip with additional informations.

![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/misc/img/gui/file-manager.png)

***
### Body info
When in the tracking station or map view, press **B** to open the *body info window*. Here some information about the body atmosphere and radiation environment are provided, and the rendering of radiation fields can be controlled.

![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/misc/img/gui/body-info.png)