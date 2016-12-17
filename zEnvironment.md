### Temperature
> Temperatures in space range from ridiculously low to extremely high.

The temperature model consider [solar radiation](https://en.wikipedia.org/wiki/Solar_irradiance) *(the energy flux coming from the sun, if not occluded)*, [albedo radiation](https://en.wikipedia.org/wiki/Albedo) *(the energy flux reflected from a celestial body toward the vessel)*, [body radiation](https://en.wikipedia.org/wiki/Radiative_cooling) *(the radiative cooling flux from a near celestial body)* and the [cosmic background radiation](https://en.wikipedia.org/wiki/Cosmic_microwave_background). The temperature is then obtained according to the [Stefan-Boltzmann law](https://en.wikipedia.org/wiki/Stefan%E2%80%93Boltzmann_law) by assuming the vessel is a perfect [black body](https://en.wikipedia.org/wiki/Black_body). Inside an atmosphere, the stock atmospheric temperature model is used instead.


### Radiation
> Just when you through that space may not be that hard after all, turns out it is filled with deadly radiation.

Celestial bodies interact in complex ways with radiation. Some have magnetopauses that shield radiation. Others have regions populated by extremely charged particles.

This is modelled with 'radiation fields': regions of space around a celestial body that have an associated radiation level. The overall radiation level for a vessel is then determined by evaluating all the fields overlapping at the vessel position.

These fields are rendered in map view or the tracking station. They can be toggled by pressing _Keypad 0/1/2/3_, or by using the _Body Info_ window.

![](https://github.com/ShotgunNinja/Kerbalism/raw/master/misc/magnetic_fields0.png)

### Space Weather
> The Sun is not stable as it seem from afar.

Instabilities in the Sun corona can eject immense amount of charged particles in random directions, sometimes hitting planetary systems. These events are known as [Coronal Mass Ejections](https://en.wikipedia.org/wiki/Coronal_mass_ejection). A warning will be issued as soon as the CME is ejected toward a body of interest. When the CME hit a planetary system, all vessels outside a magnetopause will receive extra radiation, and all vessels inside a magnetopause will instead suffer a communications blackout. The effects last for some time, then the situation return to normality.