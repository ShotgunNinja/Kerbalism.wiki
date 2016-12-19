### Introduction

***
### Biological needs
Kerbals need to eat *Food* and drink *Water*, multiple times a day. *Waste* and *WasteWater* is produced in return.

Kerbals also breath *Oxygen*, and produce *CO2* in the internal habitat. The CO2 level must not exceed 2% or the Kerbals will start suffering from *co2 poisoning*.

***
### Psychological needs
Kerbals will suffer mental breakdown after some time. The inevitable can be delayed by providing ample living space, a pressurized habitat and some basic comforts.

The **living space** is determined from the habitat volume per-capita. To increase it, add more and bigger habitats. Or decrease the crew.

A **pressurized habitat** is important. Kerbals hate suits, and the diaper that comes with it especially. Use *Pressure Control* to keep the pressure above 90 kPA. This will consume *Nitrogen*, as the internal atmosphere will *leak* over time and need to be replaced.

**Comforts** are provided by some vessel conditions, or by specific parts.

| COMFORT     | CONDITION                                     | PART
| ------------|-----------------------------------------------|----------
| firm-ground | vessel is landed                              | Gravity Ring
| not-alone   | more than 1 crew member in the vessel         | 
| call-home   | vessel can communicate with DSN               |
| exercise    |          | Hitchiker
| panorama    |          | Cupola

***
### Environmental hazards
The internal temperature in a vessel is maintained constantly inside the survival range. This **climatization** cost *ElectricCharge* in proportion to the volume of the habitat to climatize, and the difference between the external temperature and the survival range. Kerbals die if exposed to temperatures outide the survival range for too long. 

The **environment radiation** level need to be considered. Radiation belts will have extremely high levels. Solar storms will dramatically increase the levels for all vessels involved, if exposed to the sun. Outside the heliopause radiation levels are also considerably high. Kerbals die if exposed to high level of radiation for too long. *Shielding* can be specified per-part, in the VAB, to reduce the environment radiation reaching the internal habitat.

***
### ECLSS
Each pod can be configured with 2 ECLSS setups among the following:

| ECLSS SETUP | DESCRIPTION | TECH REQUIRED | EXTRA COST | EXTRA MASS
|-------------|-------------|---------------|------------|-----------------
| Scrubber    | Sequester CO2 from the internal atmosphere | (start) | 250 | 0.01
| Pressure Control | Consume Nitrogen to keep the internal pressure at an acceptable level | Engineering 101 | 250 | 0.01
| Water Recycler | Extract potable water out of waste water | Space Exploration | 500 | 0.05
| Waste Processor | Extract ammonia out of organic waste | Advanced Exploration | 500 | 0.05

***
### Greenhouse
The greenhouse growth is configured to:
* consume *Water* and *Ammonia*
* produce *WasteWater* and *Oxygen* as a by-product
* consume *ElectricCharge* for the artificial lighting lamps, when their use is required
* require a pressure of at least 10kPA
* require radiation level not in excess of 0.03 rad/h

***
### Containers
The containers are configurable in the VAB. The inline supply containers can store *Food*, *Water*, *Waste* or *WasteWater*. The radial pressurized containers instead can store *Oxygen*, *Nitrogen*, *Hydrogen*, *Ammonia* or *CarbonDioxide*.

***
### ISRU
Configurable chemical plants can execute one among a set of available chemical processes, that can be configured in the VAB:

| CHEMICAL PROCESS | FORMULA | TECH REQUIRED
|------------------|---------|--------------
| Water electrolysis | `Water + ElectricCharge => Hydrogen + Oxygen`
| Sabatier process | `CarbonDioxide + Hydrogen + ElectricCharge => Water + LiquidFuel [Methane]`
| Haber process | `Nitrogen + Hydrogen => Ammonia`
| Anthraquinone process | `Hydrogen + Oxygen => Oxidizer [HydrogenPeroxide]` | Advanced Science Tech
| Hydrazine production | `Ammonia + Oxidizer [HydrogenPeroxide] = > Water + Monoprop [Hydrazine]` | Advanced Science Tech
| Solid oxide electrolysis | `CarbonDioxide + ElectricCharge => Oxygen` | Experimental Science
| Molten regolith electrolysis | `Ore [Regolyth] + ElectricCharge => Oxygen` | Experimental Science

Crustal and atmospheric harvesters can be configured to extract one among a set of resources:

| HARVESTER   | RESOURCE
|-------------|--------------
| Crustal     | Water
| Crustal     | Ore
| Atmospheric | CarbonDioxide
| Atmospheric | Oxygen
| Atmospheric | Nitrogen

Fuel cells consume _Hydrogen _and _Oxygen_, producing _ElectricCharge _and some by-product _Water_.
