# Thermal InfraRed
![TIR_Spectrum](./TIR_Spectrum.png)

Every object that is above 0K emits their own energy (radiation) by agitated molecules colliding each other. Sensors at the Top of the Atmosphere measure how much energy an object emits and determine desired properties. Since we are dealing with longer wavelength than VNIR, the energy level is also lower. Spatial resolution is also coarser than VNIR. We also need to consider atmospheric attenuation by gas molecules. Radiance at some spectral range doesn't even make it to the sensor due to the strong absorption by H2O, and we can identify on the figure above. So those spectrum 3-5 $\mu m$ (MWIR) and 8-14 $\mu m$ (LWIR) are where energy can pass through and we are going to look at.

#### Planck's Radiation Law
![TIR_Spectral](./TIR_Spectral_Radient.png)

It comes back again.

At this wavelength, at this blackbody temperature, you will get this electromagnetic radiation. This is what this equation tells you.

$$S(\lambda) = \frac{2 \pi h c^2}{\lambda^5} \frac{1}{e^{\frac{ch}{\lambda k T}} - 1}$$

, where $S(\lambda)$: emitted radiation at a certain wavelength $\left[ W m^{-2} \mu m^{-1}\right]$, h: Planck's constant, k: Boltzmann constant, c: speed of light

#### Stefan-Boltzmann's Law
It tells you total spectral radient emission across all wavelength. Integration the equation from Planck's Law over wavelength gives us:

$$S = \sigma T^4$$

, where $\sigma$: Stefan-Boltzmann constant $\left( =5.67 \times 10^{-8} W m^{-2} K^{-4} \right)$
