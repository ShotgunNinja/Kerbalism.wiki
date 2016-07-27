The *vessel monitor* is available in the space center, the tracking station and in flight. It show the state of your vessels and Kerbals.

<img src='https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/misc/monitor_0.png' align=right />

From left to right:
- vessel name
- body name
- problem icons, if any
- battery level
- food & oxygen level
- malfunctions
- link status

###Problem icons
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

###Battery icon
|   |   |
|---|---|
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/battery-white.png) | *ElectricCharge* above warning threshold
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/battery-yellow.png) | *ElectricCharge* below warning threshold
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/battery-red.png) | No *ElectricCharge* left

###Supply icon
|   |   |
|---|---|
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/box-white.png) | *Supply resources* above warning threshold
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/box-yellow.png) | *Supply resources* below warning threshold
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/box-red.png) | No *Supply resources* left

###Malfunctions icon
|   |   |
|---|---|
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/wrench-white.png) | No malfunctions
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/wrench-yellow.png) | *Minor* malfunctions
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/wrench-red.png) | *Major* malfunctions


###Signal icon
|   |   |
|---|---|
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/signal-white.png) | Direct link
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/signal-yellow.png) | Signal relayed by another vessel
| ![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/GameData/Kerbalism/Textures/signal-red.png) | No signal / Blackout

###Vessel Config & Notes
Clicking on a vessel in the monitor will show the *vessel config* panel, where is possible to disable and re-enable warning messages per-category, if so desired. It is also possible to show and modify notes per-vessel, useful in some situations.

![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/misc/monitor_1.png)

###Vessel Info Window
Right clicking on a vessel in the monitor will show the *vessel info* window, containing detailed informations about the vessel, the crew and the internal spaces.

![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/misc/new_vessel_info.png)

###Groups and Filtering
From the *vessel config* you can see and change the *group* a vessel is assigned to. The group is just a string. When at least one of the vessel is assigned to a group, the *filter bar* will appear at the bottom of the monitor. Click on it and type a group string to hide all vessels except the members of that group.

![](https://raw.githubusercontent.com/ShotgunNinja/Kerbalism/master/misc/filter.gif)

