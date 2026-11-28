# Spring–Mass Lab

A dependency-free browser simulation of a selectable vertical chain of identical masses and springs above ground.

## Run

Open `index.html` in a modern browser. No build step or package install is required.

Choose 1–10 mass–spring stages, set the spring constant, weight per mass, and damping, then press **Release**. **Pause** freezes the current motion; **Reset** returns every spring to its uncompressed starting position.

The simulation integrates Newton's equations over fixed time steps. It displays the gravitational potential energy relative to the initial position, kinetic energy, stored spring energy, and total mechanical energy. Damping dissipates mechanical energy.
