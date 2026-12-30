# Passive Microwave
At this point, one question is popping up into my head: Why do we even need different types of spectrum to measure desired geophysical quantities? Well, every material on Earth has its own spectrum at which they like to emit energy the most. Some like to emit it at TIR, some others like to do it at VNIR. This depends strictly on the material's physical and chemical property.

In this section, we are going to look at thermal emission again but with microwave radiation. Some materials like to emit their energy in this spectrum? Yes!

![PM_Spectrum](./PM_Specturm.png)

We are now dealing with an electromagnetic wave that has 1 cm ~ 1 m in wavelength. Because of this longer wavelengths, measuring properties using microwave radiometer is quite a bummer because it has very low energy, low spatial resolution (km+, 10 km+). However one good advantage is the atmosphere is essentially transparent to microwave, meaning that we don't have to think about atmospheric attenuation by gas molecules anymore! Since microwave radiometer doesn't really get affected by clouds or weather conditions, it can measure literally anytime. The only things that can affect the signal would be: 

- Ice Clouds: Very little effect between 3 ~ 30 GHz
- Water Clouds: Significant effect above 15 GHz
- Heavy Rain: Some effect above 10 GHz

Microwave is also really good at penetrating through a medium deep enough since larger wavelengths gives deeper penetration depth. What's the benefit on this? It provides information about the dielectric properties and roughness of the surface layer. We will find out about it more!

### Frequency and Bands
For some reason, experts who study microwave remote sensing use frequency (GHz) instead of wavelength.

![PM_bands](./PM_bands.png)

### Plank's Law
Here it comes back again. What does it tell you? At this temperature and at this a range of wavelengths, you will get this much radiance.

$$L_{\lambda, P} = \frac{2hc^2}{\lambda^5 \left( exp^{\frac{hc}{\lambda k T}} - 1 \right)}$$

But with very long wave length $\left( \frac{hc}{\lambda k T} \ll 1 \right)$, we can use the Rayleigh-Jeans approximation:

$$L_{\lambda, P} \approx \frac{2kT}{\lambda^2}$$

This is valid when spectral radiance curve at blackbody temperature linearly decreases with increasing wavelength. Now we got a much easier function to calculate emittance!

![PM_Rayleigh](./PM_Rayleigh.png)

### Brightness Temperature
Very important concept. We have already seen two different types of temperature: Radiative temperature and Kinetic temperature. Now we introduce a new (kind of?) type of temperature, which is Brightness Temperature. The concept of it seems really similar to radiative temperature and I don't really understand what the difference between them.

As shown above, spectral radiance is a function of radiative temperature according to Rayleigh-Jeans approximation. We can divide it into two different cases:

- $\epsilon = 1$

$$L_{\lambda, P} = \frac{2kT_b}{\lambda^2}$$

- $\epsilon < 1$

$$L_{\lambda, P} = \epsilon \left( \lambda \right) \frac{2kT}{\lambda^2}$$

If two radiances are the same, we can write:

$$T_b = \epsilon \left( \lambda \right) T$$

### Relative Electric Permittivity (Dielectric Constant)
In VNIR, we use reflectance. In TIR, we use spectral emittance. In microwave, we use relative electric permittivity (dielectric constant). So what is it? Dielectric constant is an electrical property of the molecule that is related to its dipolar construction.

$$\epsilon_r (\omega) = \epsilon'(\omega) - j \epsilon''(\omega)$$

Dielectric constant consists of the real part $\epsilon'$ and the imaginary part $\epsilon''$. Why does it end up with like this? The real part is associated with a material's ability to polarize according to the background electric field, while the imaginary part is often called the dielectric loss factor and related to heat loss. This dielectric loss factor can be described like this:

$$\epsilon'' = \frac{\sigma}{2 \pi f \epsilon_0}$$

, where $\sigma$: conductivity $\left[ S\ m^{-1} \right]$ and f: frequency $\left[ Hz \right]$

High dielectric constant prevents a microwave signal to penetrate through the medium and reflect the incident microwave with high intensity. High dielectric constant also increases the refractive index, which means it changes the propagation direction of a microwave as it goes through a medium, by decreasing the speed of light.

$$c = \frac{c_0}{\sqrt{\mu_r \epsilon_r}} = \frac{c_0}{n}$$

, where $c_0$ is the speed of light in vacuum, and

$$n = \sqrt{\mu_r \epsilon_r}$$

![PM_Dielectric](./PM_Dielectric.png)

When we see dielectric constants of natural materials, such as rock, soil, vegetation, they have very low dielectric constant. Liquid water has very high dielectric constant in the microwave region and it pretty much dominates others. For these reasons, radar is so sensitive to dielectric constant. We can look at the amount of water at it changes within a medium, for example soil moisture or vegetation water content. So radar receives reflected microwave from an object and infers water content or the state of water.

We can also look at the state change of water as it changes from frozen to thawed conditions. We can see that dielectric constant is a function of frequency and ice has very low dielectric constant because molecules are frozen in a lattice and cannot oscillate freely. Once it transitions to liquid state, you get the very high dielectric constant.

#### Loss tangent

$$tan \delta = \frac{\epsilon''}{\epsilon'}$$

#### Penetration depth

$$\delta_p \approx \frac{c \sqrt{\epsilon'}}{2\pi f \epsilon''}$$

#### Fresnel Coefficients

$$R_{VV} = \frac{\epsilon \cos\theta_i - \sqrt{\epsilon - \sin^2\theta_i}}{\epsilon \cos\theta_i + \sqrt{\epsilon - \sin^2\theta_i}}$$

$$R_{HH} = \frac{\cos\theta_i - \sqrt{\epsilon - \sin^2\theta_i}}{\cos\theta_i + \sqrt{\epsilon - \sin^2\theta_i}}$$

, where R: reflection coefficient, $\epsilon$: complex dielectric constant, $\theta_i$: incident angle

#### Reflectivity

$$\rho_{VV} = R_{VV} R_{VV}^* = |R_{VV}|^2$$

$$\rho_{HH} = R_{HH} R_{HH}^* = |R_{HH}|^2$$

#### Emissivity
Based on Kirchoff's Law,

$$\epsilon_V (\theta_i) = 1 - \rho_{VV} (\theta_i)$$

$$\epsilon_H (\theta_i) = 1 - \rho_{HH} (\theta_i)$$

Notice that dielectric constant is a function of wavelength, so the emissivity is also a function of wavelength. Therefore, brightness temperature is also a function of wavelength (+ also incident angle). 

