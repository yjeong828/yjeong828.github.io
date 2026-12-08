Fluid problems we see in real life are rarely in a steady state ($\frac{Du}{Dt} = 0$). They are mostly in accelerated motion that is driven by some kind of force imbalance and try to reach the equilibrium state. However, it is nice to start understanding them by assuming a steady state condition and characterize some of those external forces that drive unsteady motion later on.

## What is Hydrostatic Balance?
It describes the balance between gravitational force of a water parcel and vertical pressure gradient, and this is why we don't see any motion from a cup of water sitting on a table. The bigger pressure at the bottom of a water parcel (Buoyancy F.) is exactly the same as the sum of pressure at the top and the weight of the water parcel itself.

$$\frac{dP}{dz} = - \rho g$$

What if our planet doesn't hold hydrostatic balance? What if it holds hydrodynamic imbalance? then what would happen?
I would expect that water is in constant motion, maybe convection.

## What is Geostrophic Balance?
It explains that horizontal pressure gradient is balanced by Coriolis force. When we have high and low pressure, the first thing what fluids in high pressure would think is to go towards the low pressure. The fluids actually starts to move to where the low pressure is at, but it is also under the influence of Earth's rotation. This indicates an important thing when talking about geostrophic balance, which is the fact that our flow has very low Rossby number ($R_O = \frac{U}{fL} << 1$).

$$u_g = - \frac{1}{f \rho} \frac{\partial P}{\partial y}$$

$$v_g = \frac{1}{f \rho} \frac{\partial P}{\partial x}$$

In vector form, it goes like:

$$U_g = \frac{1}{f \rho} \widehat z \times \nabla \eta$$
