# Wind Driven Circulation
We have been exploring how different terms in momentum equations are balanced each other, turning into geostrophic currents. But there is one thing that we haven't touched upon yet. Scientists back in the day noticed that atmospheric and oceanic flow don't actually follow along the isobar but move a bit towards the inside of low pressure at the boundary layer. We thought PGF and Coriolis F. were perfectly balanced one another but it's not true? Is there another force term that breaks geostrophic balance? What's actually happening in real life?

## Ageostrophic Flow
Let's bring the momentum equation back here.

$$\frac{D \vec{u}}{Dt} = - \frac{1}{\rho} \nabla P + \nu \nabla^2 \vec{u} -f \widehat z \times \vec{u} + F \tag{1}$$

If we assume a steady state and a fluid problem that has very low $R_o$ number and ignore a negligible term, we end up with:

$$ 0 = - \frac{1}{\rho} \nabla P -f \widehat z \times \vec{u} + F \tag{2}$$

So what is F? It is actually frictional force. The way we can think of it is an obstacle that makes Coriolis F. less influential. When a flow occur by PGF, Coriolis F. tries to divert the flow to the right $\left( f > 0 \right)$. But because of friction, the flow doesn't really divert perpendicular but more or less 45 degree to the right from the original direction. That's interesting but still don't really get it. It sounds like somebody just made that up. 

In a boundary layer in the ocean, the term $F$ is considered the wind stress. Let's just try to express them in a mathematical form.

![WindStress](./WindStress.jpg)

If we take an infinitesimal block in a water column that is under the influence of wind stress (i.e. boundary layer), we can express those net wind stress that applies to the single water block.

$$\tau_x \left(  z + \Delta z \right) \Delta x \Delta y - \tau_x \left( z \right) \Delta x \Delta y$$

Since $\tau_x \left(  z + \Delta z \right) = \tau_x \left( z \right) + \frac{\partial \tau_x}{\partial z} \Delta z$ by Forward Euler Difference Scheme,

$$\left( \tau_x \left( z \right) + \frac{\partial \tau_x}{\partial z} \Delta z \right) \Delta x \Delta y - \tau_x \left( z \right) \Delta x \Delta y$$

This gives us:

$$\frac{\partial \tau_x}{\partial z} \Delta x \Delta y \Delta z = \frac{m}{\rho_0} \frac{\partial \tau_x}{\partial z}$$

Since we are dealing with $F$ that acts on a unit mass,

$$F = \frac{1}{\rho_0} \frac{\partial \tau_x}{\partial z}$$

In the textbook, it says:

$$F = \frac{\vec{\tau} \left( z + \delta z \right) - \vec{\tau} \left( z \right)}{\rho_0 \delta z} \approx \frac{1}{\rho_0} \frac{\partial \vec{\tau}}{\partial z} \tag{3}$$

What does this term tell us? Vertical wind stress gradient affects the total momentum.

If we decompose our velocity vector into two groups in a boundary layer, which is geostrophic and ageostrophic flows, it goes like:

$$\vec{u} = \vec{u}_g + \vec{u}_{ag} \tag{4}$$

If we plug this into the momentum equation,

$$\frac{1}{\rho_0} \Delta P + f \widehat z \times \vec{u}_g + f \widehat z \times \vec{u}_{ag} = \frac{1}{\rho_0} \frac{\partial \tau_x}{\partial z}$$

Since $\frac{1}{\rho_0} \Delta P = - f \widehat z \times \vec{u}_g$,

$$f \widehat z \times \vec{u}_{ag} = \frac{1}{\rho_0} \frac{\partial \tau}{\partial z}\tag{5}$$

$$\widehat z \times \vec{u}_{ag} = \frac{1}{\rho_0 f} \frac{\partial \tau}{\partial z}$$

$$\vec{u}_{ag} = \frac{1}{\rho_0 f} \frac{\partial \tau \times \widehat z}{\partial z}$$

We try to focus more on the net mass transport of a flow in Ekman layer. So integrating both sides throughout the whole Ekman layer gives us:

$$\vec{M}_{EK} = \frac{\tau \times \widehat z}{\rho_0 f}$$

This is so unintuitive. Wind blows a certain direction, but water underneath goes to the right? I know it is a fluid problem that has a very large scale so it is under a strong influence of Earth's rotation. But not easy to really comprehend physically what's going on.
