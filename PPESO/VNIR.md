# Visible and Near InfraRed
![VNIR_spectrum](./VNIR_spectrum.png)

It is the most immediate way to measure Earth's surface by optical sensors on satellites. Wavelengths span from 400 nm to 700 nm (visible light) and from 700 nm to 1300 nm (near infrared). Using VNIR highly depends on reflectance where solar irradiance bounces off an object and we measure how much electromagnetic energy is in that reflected radiance, determining desired properties on the surface.

This VNIR is largely used to observe vegetation on the surface. However, while an electromagnetic wave travels through the air and interacts with a substance, we need to take into account a few things to consider when analyzing reflected radiance. Additionally, there are some indicies that help us better identify target objects, which is simple mathematics but need some thinking for sure.

#### Plank's Law
$$M = \frac{c1}{\lambda^5 (e^{\frac{c2}{\lambda T}} - 1)}$$

, where M: Exiting radiation per unit area at wavelength, c1 and c2: constants, T: temperature [K]

This equation tells you there will be this amount of electromagnetic radiation emitted by blackbody at certain wavelengths and temperature. This implies why animals on Earth have evolved to be most sensitive to visible light because there is a lot more energy concentrated in the VIS spectrum.

#### Rayleigh Scattering
When lights travel through the atmosphere, they interact with air molecules and sometimes get scattered.  

#### NDVI (Normalized Difference Vegetation Index)
![VNIR_spectrum](./VNIR_NDVI.png)

$$NDVI = \frac{NIR-Red}{NIR+Red}$$

#### NBR (Normalized Burn Ratio)

$$NBR = \frac{SWIR2 - NIR}{SWIR2 + NIR}$$

#### NDSI (Normalized Difference Snow Index)

$$NDSI = \frac{G - SWIR1}{G + SWIR1}$$

