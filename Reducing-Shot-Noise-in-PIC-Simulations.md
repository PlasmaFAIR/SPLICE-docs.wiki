# Reducing Shot Noise in PIC Simulations

> [!NOTE]
> The original content for this was recorded by Joel Adams and Chris Arran, some of the information talked about may not be correct so feel free to update this document. https://drive.google.com/file/d/1EKuDZRuNPfSriQmX3vdBUcYjV6sNuR_9/view?usp=sharing

## What is Shot Noise?

Shot noise $\gamma$ is the number of random events that occur over a spatial frame (an Epoch cell). When $\gamma \gg 1$ then there are lots of events occurring in a given spatial frame, such as electron-positron pair production when we have a very intense laser $a_0 \gg 500$.

To illustrate shot noise, consider electron macroparticles emitting multiple photons. Photons emitted by different electrons are independent, and their total number can be modelled using a Poisson distribution. However, photons emitted by the same electron are not independent, as the electron loses energy with each emission. This dependence breaks the assumption of a Poisson distribution for the total photon number, since the emissions are no longer entirely random or independent. This shift significantly simplifies the complexity of error calculations. For example, if we start with 10 particles per cell (ppc), and only one in a million of them becomes a positron, the distribution remains Poisson-like. However, if we expect an average of 100 positrons to be created by the end of the simulation—such that $\gamma \gg 1$—the distribution transitions to being reasonably Gaussian.

## Decreasing Shot Noise

Discretisation of each cell is a required step when running PIC codes as we cannot represent every single species accurately. Generally speaking the higher the particle per cell (ppc) count we have, the lower our shot noise is. This scales with the square root of the number of particles we increase it by. E.g. $1\text{ppc} \rightarrow 10 \text{ppc}$ decreases the relative error by a factor of $\sqrt{10} \sim 3$.

In summary can decrease the noise by either increasing the particle count as seen above or by running several lower ppc simulations. These should both produce a very similar error and both approaches should take the same amount of time is parallel computing is used.

> [!IMPORTANT]
> This method of increasing ppc only guarantees a reduction in shot noise, it does not guarantee a reduction in any other noise/errors.

## Working Example: Calculating Error in Total Energy

In Epoch each particle has an energy $E$ and weighting $w$ associated with it. The number of particles that have undergone an event at a given energy:

$$
n = \sum_i w_i \pm \sqrt{\sum_i w_i^2}
$$

To calculate total energy produced in the simulation we take each particle and multiply their weight by their energy:

$$
E_{tot} = \sum_i E_j \sum_i w_i
$$

To calculate the error in our total energy we take each particle and multiply their weight squared by their energy squared:

$$
\sigma_{tot} = \sqrt{\sum_i E_i^2 w_i^2}
$$