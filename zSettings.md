These settings can be used to select a profile, enable/disable features, fine-tune the environment and habitat simulation, and customize the UI.

| SETTING                 | DESCRIPTION                                                         | DEFAULT
|-------------------------|---------------------------------------------------------------------|--------------
| **profile used**        |
| Profile                 | name of profile to use, if any | 'none'
| **user-defined features**|
| Reliability             | component malfunctions and critical failures | false
| Signal                  | communications using low-gain and high-gain antennas | false
| Science                 | science data storage, transmission and analysis | false
| SpaceWeather            | coronal mass ejections | false
| Automation              | control vessel components using scripts | false
| **temperature**
| SurvivalTemperature     | ideal living temperature in K | 295
| SurvivalRange           | sweet spot around survival temperature | 5.0
| **quality-of-life**
| IdealLivingSpace        | ideal living space per-capita in m^3 | 40.0
| ComfortFirmGround       | firm-ground comfort factor | 0.4
| ComfortExercise         | exercise comfort factor | 0.2
| ComfortNotAlone         | not-alone comfort factor | 0.1
| ComfortCallHome         | call-home comfort factor | 0.1
| ComfortPanorama         | panorama comfort factor | 0.1
| **pressure**
| PressureFactor          | pressurized modifier value for vessels below the threshold | 10.0
| PressureThreshold       | level of atmosphere resource that determine pressurized status | 0.9
| **poisoning**
| PoisoningFactor         | poisoning modifier value for vessels below threshold | 0.0
| PoisoningThreshold      | level of waste atmosphere resource that determine co2 poisoning status | 0.02
| **radiation**
| ShieldingEfficiency     | proportion of radiation blocked by shielding (at max amount) | 0.9
| StormRadiation          | radiation during a solar storm, in rad/h | 5.0
| ExternRadiation         | radiation outside the heliopause, in rad/h | 0.04
| **storm**
| StormMinTime            | minimum interval between storms over a system, in seconds | 2160000
| StormMaxTime            | maximum interval between storms over a system, in seconds | 8640000
| StormDuration           | how long a storm last once it hit, in seconds | 21600
| StormEjectionSpeed      | cme speed in m/s | 1000000
| **signal**
| UnlinkedControl         | available control for unlinked vessels: 'none', 'limited' or 'full' | 'none'
| ExtendedAntenna         | antenna only work if extended | true
| ControlRate             | data rate required for control, in Mb/s | 0.000001
| **reliability**
| QualityScale            | scale applied to MTBF for high-quality components | 4.0
| CriticalChance          | proportion of malfunctions that lead to critical failures | 0.25
| SafeModeChance          | proportion of malfunctions fixed remotely for unmanned vessels | 0.5
| IncentiveRedundancy     | if true, each malfunction will increase the MTBF of components in the same redundancy group | false
| **misc**
| TrackingPivot           | simulate tracking solar panel around the pivot | true
| HeadLampsCost           | EC/s cost if eva headlamps are on | 0.002
| DeathReputation         | reputation to remove in case of death | 100
| BreakdownReputation     | reputation to remove in case of breakdown | 10
| StockMessages           | use the stock messages instead of our own message box | false
| MessageLength           | duration of messages on screen in seconds | 6.66
| LowQualityRendering     | use less particles to render the magnetic fields | false
| ShowBodyInfo            | show the body info panel at start, can still be toggled with B | true