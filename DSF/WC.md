# Wind Driven Circulation
We have been exploring how different terms in momentum equations are balanced each other, turning into geostrophic currents. But there is one thing that we haven't touched upon yet. Scientists back in the day noticed that atmospheric and oceanic flow don't actually follow along the isobar but move a bit towards the inside of low pressure. We thought PGF and Coriolis F. were perfectly balanced one another but it's not true? Is there another force term that breaks geostrophic balance? What's actually happening in real life?

## Ageostrophic Flow
Let's bring the momentum equation back here.

$$\frac{D \vec{u}}{Dt} = - \frac{1}{\rho} \nabla P + \nu \nabla^2 \vec{u} -f \widehat z \times \vec{u} + F$$

If we assume a steady state and a fluid problem that has very low $R_o$ number and ignore a negligible term, we end up with:

$$ 0 = - \frac{1}{\rho} \nabla P -f \widehat z \times \vec{u} + F$$

So what is F? It is actually frictional force. The way we can think of it is an obstacle that makes Coriolis F. less influential. When a flow occur by PGF, Coriolis F. tries to divert the flow to the right $\left( f > 0 \right)$.
