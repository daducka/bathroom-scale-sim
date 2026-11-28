# Spring–Mass Lab

A dependency-free browser simulation of a selectable vertical chain of identical masses and springs above ground.

## Run

Open `index.html` in a modern browser. No build step or package install is required.

Choose 1–10 mass–spring stages, set the spring constant, weight per mass, and damping, then press **Release**. **Pause** freezes the current motion; **Reset** returns every spring to its uncompressed starting position. The initial gaps between neighboring masses and between the bottom mass and ground are equal.

The simulation integrates Newton's equations over fixed time steps. It displays compression and elastic force for every spring, plus gravitational potential, kinetic energy, stored spring energy, energy dissipated by damping, mechanical energy, and total energy. The mechanical subtotal is the sum of gravitational potential, kinetic, and spring energy. Total energy is that subtotal plus energy dissipated by damping; do not add the subtotal to its components again.
