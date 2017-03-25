### Connections
To transmit data, vessels need a valid communication link with the [Deep Space Network](https://en.wikipedia.org/wiki/NASA_Deep_Space_Network) on the surface of your home planet. For unmanned vessels, this communication link is also required for remote control. Celestial bodies occlude the signal, and other vessels can act as relays. Data transmission speed is attenuated by distance.

***
### Antennas
Antennas comes in two types: _Low-Gain_ and _High-Gain_. The former are omnidirectional and can be used for short-range communications with DSN and other vessels, while the latter are directional and always implicitly pointed at DSN.

***
### Inter-vessel communication
As the High-Gain antennas can't be pointed to other vessels, the only mean for inter-vessel communications is by using Low-Gain ones. These can be flagged as 'relay' to accept incoming data from other vessels.

***
### Transmission cost
Transmitting data consume _ElectricCharge_. This include data received from other vessels and then forwarded to DSN. The cost is fixed and doesn't change with distance.

***
### Best path
When multiple communication links are available for a vessel, the path with the best transmission rate will be choosen. For instance if a vessel has a direct link and an indirect one through a relay available, the indirect one may be choosen if it has a better data transmission rate than the direct one.

***
### Extending antennas
Antenna need to be extended to work. This can be used by the player to configure what antennas are used for transmission, at any time. As a special case, extending and retracting antennas is possible even when the vessel is not controllable.

***
### Control loss
There are 3 different models for control loss in vessels without a connection, that can be choosed in _Settings_. The **none** model, that is selected by default, cause complete loss of control on unlinked vessels. The **limited** model instead permit partial control of the vessel (with the exact same limitations as the limited control feature of the stock CommNet system). The **full** model cause no loss of control, so that signal loss only affect data transmission.