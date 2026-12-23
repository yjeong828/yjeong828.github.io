# Visible and Near InfraRed
![VNIR_spectrum](./VNIR_spectrum.png)

It is the most immediate way to measure Earth's surface by optical sensors on satellites. Wavelengths span from 400 nm to 700 nm (visible light) and from 700 nm to 1300 nm (near infrared). Using VNIR highly depends on reflectance where solar irradiance bounces off an object and we measure how much electromagnetic energy is in that reflected radiance, determining desired properties on the surface.

This VNIR is largely used to observe vegetation on the surface. However, while an electromagnetic wave travels through the air and interacts with a substance, we need to take into account a few things to consider when analyzing reflected radiance. Additionally, there are some indicies that help us better identify target objects, which is simple mathematics but need some thinking for sure.

#### Plank's Radiation Law

$$M = \frac{c_1}{\lambda^5 (e^{\frac{c_2}{\lambda T}} - 1)} \tag{1}$$

, where M: Exiting radiation per unit area at wavelength [$W m^{-2} \si{\micro\meter}^{-1}$], c1 and c2: constants, T: temperature [K]

This equation tells you there will be this amount of electromagnetic radiation emitted by blackbody at certain wavelengths and temperature. This implies why animals on Earth have evolved to be most sensitive to visible light because there is a lot more energy concentrated in the VIS spectrum.

#### Rayleigh Scattering
If there is a giant opaque wall, every wavelength in visible light would bounce off of it (reflectance). Then what if an object is much smaller (ex. air molecules) than the light's wavelength? Would the same thing still happen? No. It is SCATTERED. Depending on wavelengths, it determines how much it will be scattered. As we can see the blue sky during the daytime, short wavelengths get more scattered than long waves. This can be identified by Rayleigh scattering efficiency as follows:

$$Q \propto \left( \frac{r}{\lambda} \right)^4 \tag{2}$$

When it is scattered, it is scattered in all directions (Isotropic Scattering). That's why we see blue sky no matter where we are. Then why do we see orange/red color when the sun is setting? well, the blue light doesn't make it to our eye while it travels through thicker atmosphere (scattered too much) and the sunlight at this point starts to look like a red color (it is just white during daytime). 

#### NDVI (Normalized Difference Vegetation Index)
![VNIR_NDVI](./VNIR_NDVI.png)

$$NDVI = \frac{NIR-Red}{NIR+Red}$$

This is a clever way to better distinguish vegetation areas from undesired objects. Since plants show strong reflectance in NIR spectrum (less sensitive) and strong absorption in red (more sensitive), adopting these two spectrum allows us to see a clear distinction of plants by indicating with numbers ranging from 0 to 1.

The way it works is to put less sensitive spectrum in the front and more sensitive one in the back. When plants are healthy and green, the numerator of NDVI goes up and the denominator goes down, making it the index bigger, and vice versa.

#### NBR (Normalized Burn Ratio)

$$NBR = \frac{SWIR_2 - NIR}{SWIR_2 + NIR}$$

#### NDSI (Normalized Difference Snow Index)

$$NDSI = \frac{G - SWIR_1}{G + SWIR_1}$$

