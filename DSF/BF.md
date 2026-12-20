Fluid problems we see in real life are rarely in a steady state ($\frac{Du}{Dt} = 0$). They are mostly in accelerated/deaccelerated motion that is driven by some kind of force imbalance and try to reach the equilibrium state. Then why should we learn this? Well, it is nice to start off by assuming a steady state condition to understand what things initially were and characterize some of those external forces and physical processes that drive unsteady motion later on.

## What is Hydrostatic Balance?
Why would someone even need to figure out this kind of balance in the first place? Well, a cup of water at rest on a table doesn't show any motion, and this is actually not trivial because there must be a force balance that prevents water to move. So what are they?

It turns out gravitational force of a water parcel and vertical pressure gradient are balanced each other. In other words, the bigger pressure at the bottom of a water parcel (Buoyancy F.) is exactly the same as the sum of pressure at the top and the weight of the water parcel itself. This long description can be condensed down into a simple mathematical expression like this:

$$\frac{dP}{dz} = - \rho g \tag{1}$$

It is fundamental and simple but beautiful nature of our fluid. We can derive an analytical solution of pressure for any location in the ocean by integrating the whole water column as follows:

$$\int_{P(z)}^{P(0)}dP = - \int_z^{\eta}\rho g dz \tag{2}$$

$$P(0) - P(z) = - \rho g(\eta - z) \tag{3}$$

$$P(z) = P(0) + \rho g (\eta - z) \tag{4}$$

It is actually like this:

$$P(x,y,z) = P(0) + \rho g (\eta (x,y) - z) \tag{5}$$

This is a random question: What if our planet doesn't hold hydrostatic balance? What if it holds hydrodynamic imbalance? then what would happen? I would expect that water is in constant motion, maybe convection.

## What is Geostrophic Balance?
Again, why did the first person who came up with this balance have to do this? Well, Fluids don't move as we intuitively thought it would do. When we take two pressure zones in the atmosphere, one is higher than the other, air doesn't directly flow from high to low pressure but they rather follow along isobars. Why does this happen?  

It turns out horizontal pressure gradient is balanced by Coriolis force. To be more specific, Coriolis F. makes a flow divert into the right ($f > 0$). The interesting point is that it doesn't make the flow divert more than 90 degree but follow the tangential direction of isobar. This is not so trivial. How come those two forces end up exerting exactly the same amount of force but opposite direction?

Not all fluid motion is dominated by this balance. Thankfully, a lot of fluid problems in atmospheric and ocean sciences are in this category due to the large spatial scale, which means $R_o = \frac{U}{fL} << 1$. If our problems of interest are something like coastal capillary waves that inertia dominates Coriolis F., we won't see them. 

$$u_g = - \frac{1}{f \rho} \frac{\partial P}{\partial y}$$

$$v_g = \frac{1}{f \rho} \frac{\partial P}{\partial x}$$

In vector form, it goes like:

$$U_g = \frac{1}{f \rho} \widehat z \times \nabla P$$

We can also rewrite this equation as a function of free surface displacement ($\eta$) since pressure in water column at the surface is largely determined by sea surface height:

$$U_g = \frac{1}{f \rho} \widehat z \times \nabla \eta$$

If we assume constant density for the entire ocean, $U_g$ would be the same at depth. However, it is not the case for the real ocean. So we need to take into account the spatial density variation. If we take derivative the geostrophic velocity equation with respect to z and incorporate the hydrostatic balance equation, something interesting happens:

$$\frac{dU_g}{dz} = - \frac{g}{f \rho_0} \frac{d \bar \rho}{dz}$$

This is called thermal wind equation. It is not actually referring to "wind", but more like a density-driven vertical geostrophic flow velocity gradient. What actually happens is that horizontal pressure gradient is balanced by horizontal density gradient, which makes the slope of pressure difference gets milder because higher density water causes faster, steeper pressure change with depth. You wouldn't notice this at the surface of the ocean, but as you go deeper, horizontal pressure gradient gets weaker and weaker, and it eventually gets to the point where there is much less horizontal pressure difference, which means much less geostrophic flow. For mathematics to hold this, lower SSH has higher water density, which is about consistent with reality because ocean at the polar regions (cold dense water) has lower SSH, whereas ocean in the equatorial regions (warm light water) has higher SSH. 
