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

It turns out horizontal pressure gradient is balanced by Coriolis force. To be more specific, Coriolis F. makes a flow divert into the right ($f > 0$). The interesting point is that it doesn't make the flow divert more than 90 degree but follow the tangential direction of isobar. This is not so trivial. How come those two forces end up exerting exactly the same amount of force but opposite direction? We can derive this balance from Navier-Stokes equation.

$$\frac{D\vec{u}}{Dt} = -\frac{1}{\rho} \nabla P + \nu \nabla^2 \vec{u} -f \hat{z} \times \vec{u} + F \tag{6}$$

If we assume a steady state condition and neglect viscous F., we end up with:

$$0 = -\frac{1}{\rho} \nabla P - f \hat{z} \times \vec{u} \tag{7}$$

Having 0 in our momentum equation is so beautiful. Writing down for each velocity component gives us geostrophic velocity:

$$u_g = - \frac{1}{\rho f} \frac{\partial P}{\partial y} \quad \text{and} \quad v_g = \frac{1}{\rho f} \frac{\partial P}{\partial x} \tag{8}$$

In vector form, it goes like:

$$\vec{u}_g = \frac{1}{f \rho} \widehat z \times \nabla P \tag{9}$$

We can also rewrite this equation as a function of free surface displacement ($\eta$) since pressure in water column at the surface is largely determined by sea surface height. In order to do that, we need to take derivative of P from our analytical solution (5) w.r.t. spatial coordinates assuming $\rho = \text{const.}$:

$$\frac{\partial P}{\partial x} = \rho g \frac{\partial \eta}{\partial x} \quad \text{and} \quad \frac{\partial P}{\partial y} = \rho g \frac{\partial \eta}{\partial y} \tag{10}$$

We can plug them into our geostrophic balance equation:

$$u_g = - \frac{g}{f} \frac{\partial \eta}{\partial y} \quad \text{and} \quad v_g = \frac{g}{f} \frac{\partial \eta}{\partial x} \tag{11}$$

Again, vector form would be like:

$$\vec{u}_g = \frac{1}{f \rho} \widehat z \times \nabla \eta \tag{12}$$

Not all fluid motion is dominated by this balance. Thankfully, a lot of fluid problems in atmospheric and ocean sciences are in this category due to the large spatial scale compared to their inertial force, which means $R_o = \frac{U}{fL} << 1$. If our problems of interest are something like coastal waves where inertial F. dominates Coriolis F. and spatial scale is small enough, we don't really notice it clearly (it is still there though). 

If we assume constant density for the entire ocean, $\vec{u}_g$ would be the same at depth. However, it is proven by observations that geostrophic velocity actually decreases with depth. Why is that?

## What is Thermal Wind Balance?
The reason is horizontal density gradient. Just like pressure gradient, fluids flow from high density to low density, and this is the one that reduces geostrophic velocity at depth. How do we express this phenomenon as mathematical expressions? We've kind of already done it. 

We need to treat density as a function of spatial coordinates. So taking derivative of P actually goes like this:

$$\frac{\partial P}{\partial x} = g(\eta - z) \frac{\partial \rho}{\partial x} + \rho g \frac{\partial \eta}{\partial x} \tag{13}$$

Again, Plugging it into geostrophic balance equation gives us:

$$u = -\frac{g}{f} \frac{\partial \eta}{\partial y} - \frac{g(\eta - z)}{\rho_0 f} \frac{\partial \bar{\rho}}{\partial y} \quad \text{and} \quad v = \frac{g}{f} \frac{\partial \eta}{\partial x} + \frac{g(\eta - z)}{\rho_0 f} \frac{\partial \bar{\rho}}{\partial x} \tag{14}$$

In vector form:

$$\vec{u}_g = \frac{g}{f} \widehat z \times \nabla \eta + \frac{g(\eta - z)}{\rho_0 f} \widehat z \times \nabla \bar{\rho} \tag{15}$$

This is called thermal wind equation. It is not actually referring to "wind", but more like a density-driven vertical geostrophic flow velocity gradient. What actually happens is that horizontal pressure gradient is balanced by horizontal density gradient, which makes the slope of pressure difference gets milder because higher density water causes faster, steeper pressure change with depth. You wouldn't notice this at the surface of the ocean, but as you go deeper, horizontal pressure gradient gets weaker and weaker, and it eventually gets to the point where there is much less horizontal pressure difference, which means much less geostrophic flow. For mathematics to hold this, lower SSH has higher water density, which is about consistent with reality because ocean at the polar regions (cold dense water) has lower SSH, whereas ocean in the equatorial regions (warm light water) has higher SSH. 
