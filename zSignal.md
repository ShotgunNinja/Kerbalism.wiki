### Introduction
> At some point the signal to noise ratio drop to zero.

To transmit data, vessels need a valid communication link with the [Deep Space Network](https://en.wikipedia.org/wiki/NASA_Deep_Space_Network) on the surface of your home planet. For unmanned vessels, this communication link is also required for remote control. Celestial bodies occlude the signal, and other vessels can act as relays. Data transmission speed is attenuated by distance.

### Antennas
Antennas comes in two types: _Low-Gain_ and _High-Gain_. The former can be used for short-range communications with DSN and other vessels, while the latter is always implicitly pointed at DSN.

### Inter-vessel communications
As the High-Gain antennas can't be pointed to other vessels, the only mean for inter-vessel communications is by using Low-Gain ones. These can be flagged as 'relay' to accept incoming data from other vessels.

### Transmission cost
Transmitting data consume _ElectricCharge_. This include data received from other vessels and then forwarded to DSN. The cost is fixed and doesn't change with distance.

### Best path
When multiple communication links are available for a vessel, the path with the best transmission rate will be choosen. For instance if a vessel has a direct link and an indirect one through a relay available, the indirect one may be choosen if it has a better data transmission rate than the direct one.

### Multiple antennas
Each antenna is used: therefore, multiple antennas can improve the overall data transmission rate. But the transmission will also end up costing more ElectricCharge.

### Extending antennas
Antenna need to be extended to work. This can be used by the player to configure what antennas are used for transmission, at any time. As a special case, extending and retracting antennas is possible even when the vessel is not controllable.