# Bathroom Scale Lab

A dependency-free, browser-based physics simulation for exploring stacked springs and bathroom-scale readings on compliant surfaces.

## Run it

Open `index.html` in a modern browser. No build step, package install, or sign-in is required.

## Models

### Stacked springs

Two weights are connected by identical springs above rigid ground. The app integrates Newton's equations in fixed time steps with semi-implicit Euler integration. Damping can be adjusted to make the system settle or continue oscillating.

At equilibrium, compare the simulated values with Hooke's law:

- Upper spring force approaches the upper weight.
- Lower spring force approaches the sum of both weights.

### Bathroom scale

The scale model contains a weighing platform, an internal scale spring, a scale base, and a compliant spring beneath the base to represent the floor or carpet. With no bypass contact, the internal scale spring supports the full load at equilibrium even when the floor support is soft; the scale base simply settles lower.

The optional **Carpet also supports the weighing platform** control adds a separate parallel force path. That path can carry part of the weight around the scale spring and lower its reading. It demonstrates one possible bypass mechanism, not a claim that carpet alone always makes bathroom scales read low.

Both models calculate spring forces, acceleration, velocity, and position over time. Equilibrium equations are for comparison, not used to place the masses.
