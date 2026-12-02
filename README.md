# Brownian motion: observation and Monte Carlo simulation

Bachelor's thesis in Engineering Physics at Politecnico di Milano (2024-25), written with Jacopo Caturegli, Alessandro Palazzo and another student. Supervisors: Prof. Paolo Biscari and Prof. Ezio Puppin.

We studied Brownian motion in two ways: first we filmed it under a microscope, extracted the trajectories of the particles and analysed the data, then we simulated it with Monte Carlo methods in Mathematica, and at the end we compared the two.

## Data collection

![Setup: microscope, camera, power supply and resistor](figures/setup.jpg)

We used gamboge and polystyrene spheres of 1 µm, in water at 25 °C and 35 °C and in isopropyl alcohol. To work at 35 °C we heated the slide with a resistor connected to a power supply and checked the temperature with an infrared thermometer.

The camera was mounted on the microscope and connected to a computer with the HAYEAR software, which we calibrated with a graduated slide to convert distances on the screen into micrometres. Then we loaded the videos into Tracker and followed each particle frame by frame, getting its coordinates every 0.05 s. In the end we had 10 particles for 65 s in water at 25 °C, 15 particles for 99 s in water at 35 °C and 7 particles for 61 s in isopropyl alcohol.

![Polystyrene spheres of 1 µm under the microscope](figures/polystyrene-microscope.png)

## Data analysis

We did the analysis in Excel. From the coordinates we computed the squared displacement of each particle at every time step, and averaging over the particles we got the mean squared displacement ⟨r²(t)⟩. A linear fit of ⟨r²(t)⟩ against time gives the diffusion coefficient D from the slope, which we compared with Einstein's formula using the viscosity of the liquid at that temperature. From D we also estimated the Avogadro number.

The liquid was not perfectly still: heating and evaporation created drift motions that move all the particles together. To remove them, at every time step we subtracted the average position of all the particles, and we computed ⟨r²(t)⟩ again on the corrected data.

![Mean squared displacement in water at 25 °C, raw and corrected for drift (labels in Italian)](figures/msd-water-25C.png)

As Einstein predicted, ⟨r²(t)⟩ grows linearly with time: the linear fits have R² between 0.97 and 0.99, both on the raw and on the corrected data. D and the Avogadro number come out with the right order of magnitude; the precision is limited by the small number of particles we could follow and by the drift we could only partly remove.

## Monte Carlo simulation

In Mathematica we started from simple models: particles in a box that collide with each other and with the walls, then inelastic collisions, moving walls and a constant force. After that we generated random numbers with a given distribution (Gaussian numbers from the central limit theorem) and used them to simulate Brownian motion: at every step the velocity loses a part proportional to the friction and gets a random kick, as in the Langevin equation.

In a test with dimensionless units the simulated diffusion coefficient came out 0.96 against the expected 1, an error of 3.8%. With 500 simulated particles in 2D the mean squared displacement is a much straighter line than in the experiment.

| Experiment (tracking) | Simulation |
|---|---|
| ![Tracked trajectory of a particle](figures/tracking-experiment.png) | ![Simulated trajectory](figures/trajectory-simulation.png) |

![Mean squared displacement of the simulation](figures/msd-simulation.png)

## Experiment and simulation compared

The simulation gives a much cleaner result than the experiment, for two main reasons. The first is the number of particles: 500 against about ten, which alone gives a statistical error of about 3% against 22%. The second is the disturbances that only exist in the lab, like the drift of the liquid. With Monte Carlo you can remove the non-ideal effects of the experiment and use as many samples as you want.

## Files

- `figures/`: photos and charts (some labels are in Italian)
