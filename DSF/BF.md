Fluid problems we see in real life are rarely in a steady state ($\frac{Du}{Dt} = 0$). They are mostly in accelerated/deaccelerated motion that is driven by some kind of force imbalance and try to reach the equilibrium state. Then why should we learn this? Well, it is nice to start off by assuming a steady state condition to understand what things initially were and characterize some of those external forces and physical processes that drive unsteady motion later on.

## What is Hydrostatic Balance?
It describes the balance between gravitational force of a water parcel and vertical pressure gradient, and this is why we don't see any motion from a cup of water sitting on a table. The bigger pressure at the bottom of a water parcel (Buoyancy F.) is exactly the same as the sum of pressure at the top and the weight of the water parcel itself.

$$\frac{dP}{dz} = - \rho g$$

We can integrate through the whole water column on both sides to get analytical solutions for pressure.

$$\int_{P(z)}^{P(0)}dP = - \int_z^{\eta}\rho g dz$$

$$P(0) - P(z) = - \rho g(\eta - z)$$

$$P(z) = P(0) + \rho g (\eta - z)$$

It is actually like this:

$$P(x,y,z) = P(0) + \rho g (\eta (x,y) - z)$$

What if our planet doesn't hold hydrostatic balance? What if it holds hydrodynamic imbalance? then what would happen?
I would expect that water is in constant motion, maybe convection.

## What is Geostrophic Balance?
It explains that horizontal pressure gradient is balanced by Coriolis force. When we have high and low pressure, the first thing what fluids in high pressure would think is to go towards the low pressure. The fluids actually starts to move to where the low pressure is at, but it is also under the influence of Earth's rotation. This indicates an important thing when talking about geostrophic balance, which is the fact that our flow has very low Rossby number ($R_O = \frac{U}{fL} << 1$).

$$u_g = - \frac{1}{f \rho} \frac{\partial P}{\partial y}$$

$$v_g = \frac{1}{f \rho} \frac{\partial P}{\partial x}$$

In vector form, it goes like:

$$U_g = \frac{1}{f \rho} \widehat z \times \nabla P$$
