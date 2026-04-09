# Topic: Fluid Simulation
## Research
When looking at tools that try to replicate fluids digitally, there are two clear main ways that these tools take to create such a feature. Depending on what the developers want to achieve with the fluid simulations, they might choose one or the other (or both). The two ways of simulating a fluid that I'm talking about are particle and grid based simulations. 

A particle based approach, also named Lagrangian, works by updating the position and velocities of individual particles every frame based on a pressure gradient. This pressure gradient is calculated using all the other particles in the scene. This is being done to have the same particle density everywhere and it tries to approach an incompressible fluid. This means that applying a pressure from the outside onto the fluid should have a minimal effect on the density of the fluid. Visualising the fluid can be done in various ways using the particles positions, velocities, densities or other information. A few of the ways in which you can visualise it is using ray tracing, cube marching.

A grid based approach, also named Eulerian, works similar in the fact that it is also based on incompressibility of fluids, But instead of updating particles, it updates fluid velocities in a grid pattern. It does this by using the previous velocities and interpolated velocities. It then corrects all the velocities such that the divergence of fluid in each grid cell is 0, which in turn means that the fluid is incompressible. Visualising a grid based fluid is mostly done by injecting a smoke density property into the grid that follows the velocities of the grid. This smoke density property can then be used to color the grid. It is also possible to render streamlines by following a set amount of points along the velocities of the grid.

The reason to choose for a particle approach rather than a grid based approach is that grid based approaches are generally more useful for scientific purposes due to their higher accuracy, whereas particle based approaches are nicer for interactive / entertainment purposes, because it's a lot easier to implement fluid interfaces such as an air-water boundary and splashing situations, therefore making it more useful for game or rendering engines. The difference in it's use cases is also visible in the way the fluids are visualised. Where smoke and streamlines allow for a deeper understanding of the fluids' motions, the Lagrangian way with ray tracing or cube marching allows for more visually pleasing results more suitable for entertainment.

An obvious problem with both techniques is that the resolution or quality you want to run the simulation at heavily affects rendering times. As you increase the particle amount or grid size, it takes more and more time to compute the next state of the simulation. For a particle simulation every particle has to be compared with every other particle (unless you implement region based optimizations) so the computation time scales quadratically with every particle that you add, which is $O(n^2)$ for both 2D and 3D simulations. For a grid based simulation this is similar, since if you want to add grid cells to the simulation you need need to add a whole row, column or slice (slice for 3D). meaning that if your resolutions in each direction is in the same order of magnitude, the simulation time will scale quadratically ($O(n^2)$) in 2D or cubically ($O(n^3)$) in 3D.
### References
- Lague, S. (2023, Oktober 8). Coding Adventure: Simulating Fluids [Video]. Youtube. Retrieved March 24, 2026, from https://www.youtube.com/watch?v=rSKMYc1CQHE
- Lague, S (2025, Oktober 11). Coding Adventure: Simulating Smoke [Video]. Youtube. Retrieved March 24, 2026, from https://www.youtube.com/watch?v=Q78wvrQ9xsU
- Müller, M. (2022, December 3). 17 - How to write an Eulerian fluid simulator with 200 lines of code [Video]. Youtube. Retrieved March 24, 2026, from https://www.youtube.com/watch?v=iKAVRgIrUOU
- Müller, Matthias & Charypar, David & Gross, Markus. (2003). Particle-Based Fluid Simulation for Interactive Applications. Fluid Dynamics. 2003. 154-159.
- Ihmsen, Markus & Orthmann, Jens & Solenthaler, Barbara & Kolb, Andreas & Teschner, Matthias. (2014). SPH Fluids in Computer Graphics - Eurographics State-of-the-art report. 
## Implementation


## Benchmarking Tool
## Tests and Analysis





