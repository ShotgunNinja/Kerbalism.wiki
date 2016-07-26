Temperatures in space range from ridiculously low to extremely high. To assure the survival of Kerbals, the internal environment of manned pods is *climatized*. This cost *ElectricCharge*, in proportion to the difference between the external and the *survival temperature (295K, 21.85°C)*.

When a pod can't be climatized for lack of *ElectricCharge*, Kerbals will start to freeze or burn. They can be expected to survive for a few minutes in this situation, depending on the external temperature *(about 30min in low orbit around the home body)*.

The [[Planner]] can be used to estimate the cost of climatization, and show extensive informations about the temperatures to be expected around a specific body.

The stock *thermometer experiment readout* show the temperature according to Kerbalism model, giving some feedback on this mechanic.

###Temperature model
Kerbalism temperature model consider [solar radiation](https://en.wikipedia.org/wiki/Solar_irradiance) *(the energy flux coming from the sun, if not occluded)*, [albedo radiation](https://en.wikipedia.org/wiki/Albedo) *(the energy flux reflected from a celestial body toward the vessel)*, [body radiation](https://en.wikipedia.org/wiki/Radiative_cooling) *(the radiative cooling flux from a near celestial body)* and the [cosmic background radiation](https://en.wikipedia.org/wiki/Cosmic_microwave_background). The temperature is then obtained according to the [Stefan-Boltzmann law](https://en.wikipedia.org/wiki/Stefan%E2%80%93Boltzmann_law) by assuming the vessel is a perfect [black body](https://en.wikipedia.org/wiki/Black_body). Inside an atmosphere, the stock atmospheric temperature model is used instead.