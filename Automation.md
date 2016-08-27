###Computer
All vessels have a computer that store files and accept commands.

###Console
The console is used to send commands to a computer. It can be opened by clicking on the respective icon or by middle-clicking the vessel name in the [[monitor]].

![](https://github.com/ShotgunNinja/Kerbalism/blob/master/misc/console.png)

###Commands
This is a list of the available commands. An argument inside [...] represent a mandatory one, while an argument inside {...} represent a facultative one. Arguments named '_file_' accept a filename to be specified. Arguments named '_dir_' accept a directory, and it usually mean the command is applied to all files in that directory. Arguments named '_file/dir_' can accept both a filename or a directory. Arguments containing spaces must be specified inside "" or ''.

| Command | Arguments | Description
|---     |---                    |---
| list   | {dir}                 | Show a list of files or directories
| info   | [file/dir]            | Get a status string from device(s)
| ctrl   | [file/dir] [value]    | Interact with device(s), value is a number or the shortcuts 'on'/'off' for '1.0'/'0.0'
| run    | [file]                | Execute the file as a script
| send   | [file/dir] {target}   | Flag the file(s) for transmission to specified target
| copy   | [file/dir] [file/dir] | Copy files(s)
| move   | [file/dir] [file/dir] | Move or rename file(s)
| del    | [file/dir]            | Delete file(s)
| switch | [target]              | Move the console to another computer
| edit   | [file]                | Edit the text file specified, creating it if necessary
| log    | [text]                | Append a text line to _doc/log_
| msg    | [text] {subtext}      | Show a message on screen
| help   | {command}             | Show a list of available commands, or help for a specific one
| clear  |                       | Clear the console text buffer
| exit   |                       | Close the console

###Devices
Supported components in the vessel are exposed as _device files_ in the filesystem. This is similar, to some extent, to how Linux manage its /dev directory. It is possible to query the status of the devices and to control them using commands.

| Device | Interaction
|---|---
| Scrubber | Enable and disable
| Recycler | Enable and disable
| Greenhouse | Tweak artificial lighting
| GravityRing | Deploy, tweak rotation speed
| Emitter | Tweak intensity
| Solar panel | Extend and retract
| Generator | Enable and disable
| Converter | Enable and disable
| Drill | Deploy, enable and disable
| Light | Turn on and off


###Scripts
Computers store text files that can be modified with the text editor provided and executed as a script. There is no scripting language, instead the files contain console commands similar to bash scripts on Linux or batch files on Windows. Everything in a line after _'//'_ is considered a comment and ignored.

```
// turn off all lights
ctrl light off

// extend panel 2
ctrl panel/2 on

// extend drill, start mining and converting
ctrl drill/0 on
ctrl converter/0 on

// set artificial lighting to 20% in all greenhouses
ctrl greenhouse 0.2
```

###Automation
Some specific text files are executed as scripts when a condition is met, if they exist.

| Filename | Condition |
|---|---|
| auto/situation_landed   | The vessel has landed
| auto/situation_atmo     | The vessel has entered atmospheric flight
| auto/situation_space    | The vessel has reached space
| auto/sun_visible        | The vessel is in sunlight, and it was in shadow before
| auto/sun_occluded       | The vessel is in shadow, and it was in sunlight before
| auto/power_nominal      | ElectricCharge level goes above 10%
| auto/power_low          | ElectricCharge level goes below 10%
| auto/radiation_nominal  | Environment radiation goes below 0.05 rad/h
| auto/radiation_high     | Environment radiation goes above 0.05 rad/h
| auto/signal_linked      | Link with mission control is obtained
| auto/signal_unlinked    | Link with mission control is lost
| auto/eva_out            | A crew member goes out in EVA
| auto/eva_in             | A crew member re-enter from EVA

###Networking
Networks are defined between interconnected vessels. All computers in the network are exposed as _device files_ inside the net/ directory. Files can be transfered to other machines in the network.

###Crew devices
All crew members are exposed as _device files_ inside the crew/ directory, so that the health of each one of them can be queried as a status string like for other devices.