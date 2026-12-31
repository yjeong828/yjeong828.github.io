# Wind Driven Circulation
We have been exploring how different terms in momentum equations are balanced each other, turning into geostrophic currents. But there is one thing that we haven't touched upon yet. Scientists back in the day noticed that atmospheric and oceanic flow don't actually follow along the isobar but move a bit towards the inside of low pressure at the boundary layer. We thought PGF and Coriolis F. were perfectly balanced one another but it's not true? Is there another force term that breaks geostrophic balance? What's actually happening in real life?

## Ageostrophic Flow
Let's bring the momentum equation back here.

$$\frac{D \vec{u}}{Dt} = - \frac{1}{\rho} \nabla P + \nu \nabla^2 \vec{u} -f \widehat z \times \vec{u} + F \tag{1}$$

If we assume a steady state and a fluid problem that has very low $R_o$ number and ignore a negligible term, we end up with:

$$ 0 = - \frac{1}{\rho} \nabla P -f \widehat z \times \vec{u} + F \tag{2}$$

So what is F? It is actually frictional force. In a boundary layer in the ocean, the term $F$ is considered the wind stress. Let's just try to express them in a mathematical form.

![WindStress](./WindStress.jpg)

If we take an infinitesimal block in a water column that is under the influence of wind stress (i.e. boundary layer), we can express those net wind stress that applies to the single water block.

$$\tau_x \left(  z + \Delta z \right) \Delta x \Delta y - \tau_x \left( z \right) \Delta x \Delta y \tag{3}$$

Since $\tau_x \left(  z + \Delta z \right) = \tau_x \left( z \right) + \frac{\partial \tau_x}{\partial z} \Delta z$ by Forward Euler Difference Scheme, we can approximate Eq. (3) as:

$$\left( \tau_x \left( z \right) + \frac{\partial \tau_x}{\partial z} \Delta z \right) \Delta x \Delta y - \tau_x \left( z \right) \Delta x \Delta y \tag{4}$$

This gives us:

$$\frac{\partial \tau_x}{\partial z} \Delta x \Delta y \Delta z = \frac{m}{\rho_0} \frac{\partial \tau_x}{\partial z} \tag{5}$$

Since we are dealing with $F$ that acts on a unit mass,

$$F \approx \frac{1}{\rho_0} \frac{\partial \tau_x}{\partial z} \tag{6}$$

What does this term tell us? Vertical wind stress gradient affects the total momentum. 

If we decompose our velocity vector into two groups (note that this only applies in the boundary layer), which is geostrophic and ageostrophic flows, it goes like:

$$\vec{u} = \vec{u}_g + \vec{u}_{ag} \tag{7}$$

If we plug this into Eq. (2),

$$\frac{1}{\rho_0} \Delta P + f \widehat z \times \vec{u}_g + f \widehat z \times \vec{u}_{ag} = \frac{1}{\rho_0} \frac{\partial \vec{\tau}}{\partial z} \tag{8}$$

Since $\frac{1}{\rho_0} \Delta P = - f \widehat z \times \vec{u}_g$, we can rewrite Eq. (8):

$$f \widehat z \times \vec{u}_{ag} = \frac{1}{\rho_0} \frac{\partial \vec{\tau}}{\partial z} \tag{9}$$

Rearrange this to isolate $\vec{u}_{ag}:$

$$\vec{u}_{ag} = \frac{1}{\rho_0 f} \frac{\partial \vec{\tau} \times \widehat z}{\partial z} \tag{10}$$

We try to focus more on the net mass transport of a flow in Ekman layer. So integrating both sides throughout the whole Ekman layer gives us:

$$\vec{M}_{EK} = \frac{\vec{\tau} \times \widehat z}{\rho_0 f} \tag{11}$$

This is so unintuitive. Wind blows a certain direction, but water underneath goes to the right? I know it is a fluid problem that has a very large scale so it is under a strong influence of Earth's rotation. But not easy to really comprehend physically what's going on.

![ATM_OCN_BL](./ATM_OCN_BL.png)

The way we can think of this $F$ is an obstacle that makes Coriolis F. less influential in the atmosphere. When a flow occur by PGF, Coriolis F. tries to divert the flow to the right $\left( f > 0 \right)$. But because of friction, the flow doesn't really divert perpendicular but more or less 45 degree to the right from the original direction. That's interesting but still don't really get it. It sounds like somebody just made that up.

## Vertical Ekman Velocity
We have seen that wind stress drives ageostrophic flow (Ekman transport) "to the right" at the boundary layer of the ocean. But something has to fill up the water displacement due to conservation of mass. It could be water right next to the place, but what if wind stress acts on both side with different directions? Where do we make up the divergence or convergence of flow? Well, the answer is vertical flow movement. Okay, but how fast? What are some of the things that determine the vertical velocity? Let's express these in a mathematical form.

PAUSE: Why do we even try to identify this vertical velocity? Is it that important? I always thought the ocean is so stratified that it is really hard to mix them up. Is Ekman pumping that strong enough to break this strong stratification? If so, why is it important throughout the whole ocean? Does it change sea surface temperature? Sea surface salinity? Oxygen content? Large-scale thermohaline circulation? Hmm..

According to the mass conservation law,

$$\frac{\partial \rho}{\partial t} + \nabla \cdot \rho \vec{u} = 0$$

Since water is nearly incompressible,

$$\nabla \cdot \vec{u} = 0$$

Decomposing the velocity vector like Eq. (7) and plugging it in the continuity equation gives us:

$$\nabla \cdot \vec{u}_{g} + \nabla \cdot \vec{u}_{ag} = 0$$

Let's assume that geostrophic flow is non-divergent. Then this gives us:

$$\nabla \cdot \vec{u}_{ag} = 0$$

This makes so much sense and intuitive. Let's break the divergence into horizontal and vertical components.

$$\nabla_h \cdot \vec{u}_{ag} + \frac{\partial w}{\partial z} = 0$$

Remember that this $w$ is ageostrophic vertical velocity. Integrating both terms over the whole Ekman layer gives us:

$$\int_{z}^{0} \frac{\partial w}{\partial z} dz = - \nabla_h \cdot \int_{z}^{0} \vec{u}_{ag} dz$$

$$\left[ w \right]_{z}^{0} = - \nabla_h \cdot \frac{\vec{\tau} \times \widehat z}{\rho_0 f}$$

Since $w(0) = 0$,

$$w_{EK} = \frac{1}{\rho_0 f} \widehat z \cdot \nabla \times \vec{\tau}$$

Here $w_{EK} = w(z)$. 

$$w_{EK} = \frac{1}{\rho_0 f} \left( \frac{\partial \tau_y}{\partial x} - \frac{\partial \tau_x}{\partial y} \right)$$

So we are here. What does this equation tell us? Well, the curl of wind stress (i.e. how rotational it is) determines vertical Ekman pumping/suction velocity. The way I like to think of it is as follows:

![Curl](./Curl.jpg)

We have seen the positive curl cases a lot in real life (ex. tropical cyclones or extra-tropical cyclones). We can expect there would be Ekman suction and colder sea surface temperature in the center of them. 

## Sverdrup Balance
We have looked at how wind stress affect horizontal volume transport and vertical velocity. Now it is time to examine how wind stress influence on the entire water column and derive analytical solution of their behavior.

We are still going to assume a steady flow that has very low $R_o$ number. Then we rewrite the momentum equation as follows:

$$\frac{1}{\rho_0} \frac{\partial p}{\partial x} - fv = \frac{1}{\rho_0} \frac{\partial \tau_x}{\partial z}$$

$$\frac{1}{\rho_0} \frac{\partial p}{\partial y} + fu = \frac{1}{\rho_0} \frac{\partial \tau_y}{\partial z}$$

One mathematical trick that people use to eliminate a term is cross-differentiation. This gives us:

$$\frac{1}{\rho_0} \frac{\partial}{\partial y} \frac{\partial p}{\partial x} - \frac{\partial fv}{\partial y} = \frac{1}{\rho_0} \frac{\partial}{\partial y} \frac{\partial \tau_x}{\partial z}$$

$$\frac{1}{\rho_0} \frac{\partial}{\partial x} \frac{\partial p}{\partial y} + \frac{\partial fu}{\partial x} = \frac{1}{\rho_0} \frac{\partial}{\partial x} \frac{\partial \tau_y}{\partial z}$$

Subtraction those equations gives us:

$$f \frac{\partial v}{\partial y} + v \frac{\partial f}{\partial y} + f \frac{\partial u}{\partial x} + u \frac{\partial f}{\partial x} = \frac{1}{\rho_0} \frac{\partial}{\partial z} \left( \frac{\partial \tau_y}{\partial x} - \frac{\partial \tau_x}{\partial y} \right)$$

Since Coriolis F. is independent of longitude coordinate, we can rearrange this as follows:

$$f \left( \frac{\partial u}{\partial x} + \frac{\partial v}{\partial y} \right) + v \frac{\partial f}{\partial y} = \frac{1}{\rho_0} \frac{\partial}{\partial z} \left( \frac{\partial \tau_y}{\partial x} - \frac{\partial \tau_x}{\partial y} \right)$$

Based on the equation of continuity,

$$ -f \frac{\partial w}{\partial z} + v \frac{\partial f}{\partial y} = \frac{1}{\rho_0} \frac{\partial}{\partial z} \left( \frac{\partial \tau_y}{\partial x} - \frac{\partial \tau_x}{\partial y} \right)$$

Integration over the whole water column gives us:

$$-f \left[ w \right]_D^h + V \frac{\partial f}{\partial y} = \frac{1}{\rho_0} \left( \frac{\partial \tau_y}{\partial x} - \frac{\partial \tau_x}{\partial y} \right)$$

Since vertical velocity at the top and bottom boundary is zero,

$$\beta V = \frac{1}{\rho_0} \left( \frac{\partial \tau_y}{\partial x} - \frac{\partial \tau_x}{\partial y} \right) \quad and \quad w_{EK} = \frac{1}{\rho_0 f} \left( \frac{\partial \tau_y}{\partial x} - \frac{\partial \tau_x}{\partial y} \right)$$

, where V: depth-integrated meridional volume transport, $\beta = \frac{\partial f}{\partial y}$: latitudinal gradient of Coriolis force. For some reason, this looks very similar to the solution of vertical Ekman velocity. Both expressions depends on the curl of wind stress. It turns out Ekman pumping/suction velocity have an effect on large-scale horizontal circulation.




