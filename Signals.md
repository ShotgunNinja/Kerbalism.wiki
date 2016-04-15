Science data transmission and remote probe control *require a link* home. Celestial bodies block the signal, while other vessels can act as relay. Antennas *have range* and wildly different data transmission costs, that scale with distance. Signal processing can be improved by researching technologies, leading to increased ranges. *Magnetic storms* can disrupt communications.

###Relay
Every antenna can relay signals coming from other vessels. This must be esplicitly enabled per-antenna, as the act of relaying cost *ElectricCharge*, even in background. To enable or disable relaying for an antenna click on it with the *RMB* and select *'Enable/Disable relay'*. All antennas have different *relay costs*, choose wisely.

###Transmission cost
Each packet is *1Mb* and it takes *1s* to transmit it. The *ElectricCharge* cost, however, is different for each antenna and *is influenced by distance*. This means that the farther you go the more it cost to send data back home.

The cost is clamped to a minimum range, so that in terms of antennas *bigger is not always better*. Again, choose the right antenna for the job.

###Signal processing
As you progress and discover new technologies, the [Error Correcting Code](https://en.wikipedia.org/wiki/Error_detection_and_correction#Error-correcting_code) used in your communication will improve. This will increase the effective range of your antennas, even after launch.

| Technology             | ECC              | Range bonus
|------------------------|------------------|--------------
| start                  | 15%              | none
| advanced electrics     | 33%              | 2.2x
| large electrics        | 66%              | 4.4x
| experimental electrics | 100%             | 6.6x

###Magnetic storms
When a [Coronal Mass Ejection](https://en.wikipedia.org/wiki/Coronal_mass_ejection) from the Sun hit a body magnetosphere, all communications are disrupted for some time. See the [[Space Weather]] section for more details.