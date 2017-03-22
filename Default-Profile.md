### Biological needs
Kerbals need a constant supply of basic resources. CO2 level in the internal atmosphere need to remain below 2%.

| RULE | CONSUME | PRODUCE | MASS PER-DAY (Kg) | UNIT PER-DAY
|------|---------|---------|-------------------|--------------
|Eating|Food|Waste|1.77|6.29
|Drinking|Water|WasteWater|2.42|2.42
|Breathing|Oxygen|WasteAtmosphere|0.84|595

***
### Psychological needs
Kerbals will suffer mental breakdown after some time, that can be increased by providing:
- **More habitat volume per-capita**
- **A pressurized habitat**
- **Basic [comforts](https://github.com/ShotgunNinja/Kerbalism/wiki/Habitat#comforts)**

***
### Environmental hazards
Kerbals die if exposed to temperatures outside the *survival range*. The internal temperature in a vessel is maintained constantly inside this range. The **climatization** cost *ElectricCharge* in proportion to the volume of the habitat to climatize, and the difference between the external temperature and the survival range.

Kerbals also die if exposed to extreme levels of **radiation**. Radiation belts will have extremely high levels, and *solar storms* will dramatically increase the radiation for all vessels in a region temporarely.

*Shielding* can be specified per-part, in the VAB, to reduce the environment radiation reaching the internal habitat.

***
### ECLSS
Each pod can be configured with 2 ECLSS setups among the following:

| ECLSS SETUP | DESCRIPTION | TECH REQUIRED
|-------------|-------------|--------------
| Scrubber    | Sequester CO2 from the internal atmosphere | start
| Pressure Control | Consume Nitrogen to keep the internal pressure at an acceptable level | Engineering 101
| Water Recycler | Extract potable water out of waste water | Space Exploration
| Waste Processor | Extract ammonia out of organic waste | Advanced Exploration
| Waste Compressor | Compact waste to the density of lead, for use in radiation shielding | Precision Engineering
| Monoprop Fuel Cell | Burn monoprop, producing water and nitrogen as by-products | Advanced Electrics

***
### Greenhouse
The greenhouse growth is configured to:
* consume *Water* and *Ammonia*
* produce *WasteWater* and *Oxygen* as a by-product
* consume *ElectricCharge* for the artificial lighting lamps, when their use is required
* require an internal pressure of at least 10kPA
* require radiation level not in excess of 0.03 rad/h

***
### Containers
The containers are configurable in the VAB. The inline supply containers can store *Food*, *Water*, *Waste* or *WasteWater*. The radial pressurized containers instead can store *Oxygen*, *Nitrogen*, *Hydrogen*, *Ammonia* or *CarbonDioxide*.

***
### Chemical plants
Configurable chemical plants can execute one among a set of available chemical processes, that can be configured in the VAB:

| CHEMICAL PROCESS | FORMULA | TECH REQUIRED
|------------------|---------|--------------
| Water electrolysis | Water + ElectricCharge => Hydrogen + Oxygen
| Sabatier process | CarbonDioxide + Hydrogen + ElectricCharge => Water + LiquidFuel [Methane]
| Haber process | Nitrogen + Hydrogen => Ammonia
| Anthraquinone process | Hydrogen + Oxygen => Oxidizer [HydrogenPeroxide] | Advanced Science Tech
| Hydrazine production | Ammonia + Oxidizer [HydrogenPeroxide] = > Water + Monoprop [Hydrazine] | Advanced Science Tech
| Solid oxide electrolysis | CarbonDioxide + ElectricCharge => Oxygen | Experimental Science
| Molten regolith electrolysis | Ore [Regolyth] + ElectricCharge => Oxygen | Experimental Science

***
### Harvesters
Crustal and atmospheric harvesters can be configured to extract one among a set of resources:

| HARVESTER   | RESOURCE
|-------------|--------------
| Crustal     | Water
| Crustal     | Ore
| Atmospheric | CarbonDioxide
| Atmospheric | Oxygen
| Atmospheric | Nitrogen

***
### Fuel cells
Fuel cells consume _Hydrogen_ and _Oxygen_, producing _ElectricCharge_ and some _Water_.
