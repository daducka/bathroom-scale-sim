# Spring–Mass Lab

A dependency-free browser simulation of two weights connected by two identical springs above ground.

## Run

Open `index.html` in a modern browser. No build step or package install is required.

Adjust the spring constant, either weight, and damping. Press **Release** to start from uncompressed springs, **Pause** to freeze the current motion, or **Reset** to return to the starting position.

The simulation uses fixed time steps and semi-implicit Euler integration. Each step applies gravity and the spring forces to the masses, then updates their accelerations, velocities, and positions. Compression and force readings are taken from the simulated state.
