# Thermal InfraRed
![TIR_Spectrum](./TIR_Spectrum.png)

Every object that is above 0K emits their own energy (radiation) by agitated molecules colliding each other. Sensors at the Top of the Atmosphere don't have a thermometer to measure temperature of an object. They use radiometer and measure thermal infrared radiation emitted from the object and convert this information into temperature.  

Since we are dealing with longer wavelength than VNIR, the energy level is also lower. Spatial resolution is also coarser than VNIR. We also need to consider atmospheric attenuation by gas molecules. Radiance at some spectral range doesn't even make it to the sensor due to the strong absorption by H2O, and we can identify on the figure above. So those spectrum 3-5 $\mu m$ (MWIR) and 8-14 $\mu m$ (LWIR) are where energy can pass through and we are going to look at.

### Planck's Radiation Law
![TIR_Spectral](./TIR_Spectral_Radient.png)

It comes back again.

At this wavelength, at this blackbody temperature, you will get this electromagnetic radiation. This is what this equation tells you.

$$S(\lambda) = \frac{2 \pi h c^2}{\lambda^5} \frac{1}{e^{\frac{ch}{\lambda k T}} - 1} \tag{1}$$

, where $S(\lambda)$: emitted radiation at a certain wavelength $\left[ W m^{-2} \mu m^{-1}\right]$, h: Planck's constant, k: Boltzmann constant, c: speed of light

### Stefan-Boltzmann's Law
It tells you total spectral radient emission across all wavelength. Integration the equation from Planck's Law over wavelength gives us:

$$S = \sigma T^4 \tag{2}$$

, where $\sigma$: Stefan-Boltzmann constant $\left( =5.67 \times 10^{-8} W m^{-2} K^{-4} \right)$

### Wien's Displacement Law
The wavelength of maximum emittance can be obtained by differentiating $S(\lambda)$ and solving for the maximum, which gives us:

$$\lambda_m = \frac{a}{T} \tag{3}$$

, where a: 2898 $\mu m K$. Knowing this wavelength of the maximum emittance informs us where we should look at. 

The emittance at this wavelength $\lambda_m$ is given by:

$$S(\lambda_m) = b T^5 \tag{4}$$

, where b: $1.29 \times 10^{-5} W m^{-3} K^{-5}$. When the temperature of an object increases, the wavelength of maximum emittance decreases. 

### Emissivity
Nearly any object on Earth has emission. What's emission? It says an object emits heat by absorbed radiation. Then what's emissivity? Well, if it absorbs all radiation and make them become a part of their body, this is when the blackbody concept comes along. However, no object on Earth is blackbody, which means they absorb a certain wavelength of radiation and reflect the others. This also indicates one object could act like a blackbody at a certain spectrum. So comparing radient emittance of an object to a blackbody gives us the emissivity. How much can it emit radiance compared to a blackbody? Can it do as much as a blackbody? then it means emissivity is 1.

$$\epsilon(\lambda) = \frac{S'(\lambda)}{S(\lambda)} \tag{5}$$

, where $S'(\lambda)$: target object's emittance and $S(\lambda)$: blackbody emittance

### Radiative Temperature vs. Kinetic Temperature
Then why do we need to consider this emissivity? The property that we want to know is kinetic temperature of an object. But what we are actually measuring with a sensor is radiant temperature. Kinetic temperature is what we can measure with the thermometer. But we are trying to estimate kinetic temperature with radiative temperature and emissivity of the object.

$$\sigma T_{rad}^4 = \epsilon \sigma T_{kin}^4 \tag{6}$$

### Kirchhoff's Law
It is actually taking about conservation of energy. Incident radient energy consists of reflectance and emittance.

$$\rho + \tau = 1 \tag{7}$$

, where $\rho$: reflectance, $\tau$: emittance

So if an object has high reflectivity, it has to have low emissivity.

### Thermal Inertia
It quantifies a material's resistance to change its temperature.

$$P = \sqrt{k \rho c}$$

, where P: thermal inertia $\left[ J\ m^{-2}\ K^{-1}\ s^{- 1/2} \right]$, k: thermal conductivity $\left[ W\ m^{-1}\ K^{-1} \right]$, $\rho$: density of the material $\left[ kg\ m^{-3} \right]$, c: specific heat capacity per unit mass $\left[ J\ kg^{-1}\ K^{-1} \right]$

### What causes uncertainties?
Atmosphere isn't transparent to heat. Whatever we measure with a radiometer always has some kind of disturbance. The main factor is gas molecules. They have some preferred wavelengths to absorb emitted energy from the surface and the temperature of an object we can measure with sensors is typically lower than it actually is because of that.

Viewing angle can also be a major contribution to uncertainty since emitted energy has to travel through thicker atmosphere, which makes them more likely to be absorbed by those gas molecules.

Spatial resolution is also a big cause of uncertainty. ~ 90m may not be enough to resolve some physical phenomena.




