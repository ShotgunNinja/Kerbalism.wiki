### Planner
A planner is provided in the editors to help design around the mechanics introduced.

The calculations are done relative to a target body and situation (that can be changed by clicking on the respective labels), assuming the sun is visible or in shadow (can be choosed by clicking on the little sun icon) and considering the crew currently assigned to the vessel in the VAB (keep pressed ALT to consider the whole vessel capacity instead).

Hover the mouse on an entry to show tooltips with explanations and additional informations.

![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/misc/planner_0.png)
![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/misc/planner_1.png)

***
### Monitor
The *vessel monitor* is available in the space center, the tracking station and in flight. It show the state of your vessels and the Kerbals inside them.

<img src='https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/misc/monitor_0.png' align=right />
From left to right:
- vessel name
- body name
- problem icons, if any
- battery level
- food & oxygen level
- malfunctions
- connection status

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
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/recycle-yellow.png) | Scrubber/Recycler is disabled
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/recycle-red.png) | Scrubber/Recycler has not enough *ElectricCharge*
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/plant-yellow.png) | Greenhouse is growing slowly
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/plant-red.png) | Greenhouse is not growing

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
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/wrench-white.png) | No malfunctions
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/wrench-yellow.png) | *Minor* malfunctions
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/wrench-red.png) | *Major* malfunctions


**Signal icon**

|   |   |
|---|---|
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/signal-white.png) | Direct link
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/signal-yellow.png) | Signal relayed by another vessel
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/signal-red.png) | No signal / Blackout

***Vessel Configs***

Clicking on a vessel in the monitor will show the *vessel config* panel. Here is possible to control what kind of warnings are notified about that vessel, to assign it to a group for filtering, and to open secondary UI windows.

![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/misc/monitor_1.png)

**Groups and Filtering**

From the *vessel config* you can see and change the *group* a vessel is assigned to. The group is just a string. When at least one of the vessel is assigned to a group, the *filter bar* will appear at the bottom of the monitor. Click on it and type a group string to hide all vessels except the members of that group.

![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/misc/filter.gif)

***
### Vessel info
Right clicking on a vessel name in the monitor will show the *vessel info* window, containing detailed informations about the vessel and its crew.

![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/misc/new_vessel_info.png)

***
### Body info
When in the tracking station or map view, press **B** to toggle the *body info window*. Here some information about the body atmosphere and radiation environment are provided, and the rendering of radiation fields can be controlled.

***
### Device manager
The device manager UI is opened by clicking on the _scripts_ icon in *vessel config*. It can be used as an editor for scripts, but also to show and control the status of all components in a vessel.

***
### File manager
The file manager UI permit to visualize files stored in a vessel drive, flag them for transmission or analysis, and delete them. Hovering on a file will display a tooltip with additional informations.

***
### Notepad
Finally, it is possible to take some notes for each vessel. To open the notepad, click on the _notes_ icon in *vessel config*.