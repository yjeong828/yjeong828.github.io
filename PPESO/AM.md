# Active Microwave
We are now looking at microwave radiation but with an active radiometer, which means we are now transmitting a signal ourselves to the target object! People call it as RADAR (Radio Detection and Ranging).

![PM_Spectrum](./PM_Specturm.png)

![AM_bands](./AM_bands.png)

## Polarization
It is the relative direction to that electric field vector points relative to the wave propagation. Therefore, horizontally polarized energy has the electric field vector pointed basically horizontally to the surface. We can control polarization of the transmitted wave and the wave we are receiving. Horizontal and vertical polarized waves will interact with the medium and the scatterers in the scene in different ways depending on the orientation of the scatterers in the vegetation canopy or something.

## Speckle
Because of the coherent nature of radar, we would see scintillation in the image. This is what we call Speckle and it happens because constructive and destructive interference with the neighboring points of the scene we are looking at.

## Radar Cross Section (RCS)
The intensity of the reflected signal on a target is determined by what we call Radar Cross Section. Given an incoming energy flux $S_i$, the intensity of the reflected signal at a distance r is given by:

$$S_r = \frac{S_i \cdot \sigma}{4 \pi r^2}$$

For imaging radars (SAR), RCS would typically depend on the size of the resolution cell. So we use the Normalized Radar Cross Section $\sigma_0$. It is backscatter coefficient.

$$NRCS = \sigma_0 = \frac{RCS}{Area} \left[ m^2/m^2 \right]$$
