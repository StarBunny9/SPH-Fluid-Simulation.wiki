# Fluid Simulation: Research, Implementation, Benchmark, Tests and Analysis 

## Research

When looking at tools that try to replicate fluids digitally, there are two clear main ways that these tools take to create such a feature. Depending on what the developers want to achieve with the fluid simulations, they might choose one or the other (or both). The two ways of simulating a fluid that I'm talking about are particle- and grid-based simulations. 

A particle-based approach, also named Lagrangian, works by updating the positions and velocities of individual particles (Batchelor, 1967, p. 71) every frame based on a pressure gradient. This pressure gradient is calculated using all the other particles in the scene. This is being done to have the same particle density everywhere, and it tries to approach an incompressible fluid. This means that applying a pressure from the outside onto the fluid should have a minimal effect on the density of the fluid. Visualizing the fluid can be done in various ways using the particles' positions, velocities, densities, or other information. A few of the ways in which you can visualize it are using ray tracing or cube marching.

A grid-based approach, also named Eulerian, works similarly in the fact that it is also based on the incompressibility of fluids, but instead of updating particles, it updates fluid velocities in a grid pattern (Batchelor, 1967, p. 71). It essentially differs from a particle simulation in that it tracks divergence (combined velocities that enter and leave a grid cell) through a grid cell rather than tracking positions with velocity and pressure gradients (through vs. with). It does this by using the previous velocities and interpolated velocities. It then corrects all the velocities such that the divergence of fluid in each grid cell is 0, which in turn means that the fluid is incompressible. Visualizing a grid-based fluid is mostly done by injecting a smoke density property into the grid that follows the velocities of the grid. This smoke density property can then be used to color the grid. It is also possible to render streamlines by following a set amount of points along the velocities of the grid.

The reason to choose a particle approach rather than a grid-based approach is that grid-based approaches are generally more useful for scientific purposes due to their well-suitedness for large-scale simulations dominated by global fluid interactions like smoke or atmospheric flows. Whereas particle-based approaches are nicer for interactive/entertainment purposes because it's a lot easier to implement fluid interfaces such as an air-water boundary, splashing situations, and surface deformations, therefore making it more useful for interactive purposes such as game or rendering engines (Zhang & Yuming, 2025). The difference in its use cases is also visible in the way the fluids are visualized. Where smoke and streamlines allow for a deeper understanding of the fluids' motions, the Lagrangian way with ray tracing or cube marching allows for more visually pleasing results, more suitable for entertainment. At the end of the day, both types can be used for all purposes, and the two methods can even be combined in several ways, but the difficulty of implementing them might vary and have certain tradeoffs against other techniques. More recent state-of-the-art techniques are often combinations of both methods to achieve lower compute times.

An obvious problem with both techniques is that the resolution or quality you want to run the simulation at heavily affects rendering times. As you increase the particle amount or grid size, it takes more and more time to compute the next state of the simulation. For a particle simulation every particle has to be compared with every other particle to determine the next simulation state. So the computation time scales quadratically with every particle that you add, which is $O(n^2)$ for both 2D and 3D simulations, where n is the amount of particles. For a grid-based simulation this is similar, since if you want to add grid cells to the simulation, you need to add a whole row, column, or slice (slice for 3D). meaning that if your resolutions in each direction are in the same order of magnitude, the simulation time will scale quadratically, $O(n^2)$, in 2D or cubically, $O(n^3)$, in 3D, where n is the amount of grid cells per simulation axis.

Since this implementation will be a particle-based simulation, it has been decided to do more research about possible optimizations only in that field. There are several ways of lowering the time complexity to make simulations more scalable. Approaches that have the most effect on compute times are parallel processing and spatial optimization data structure algorithms. For parallel processing it is possible to run the simulation on the GPU instead of the CPU, using compute shaders, theoretically lowering the time complexity with a factor $n$. Depending on what spatial optimization data structure algorithms are used, the time complexity can be lowered by only doing calculations with neighboring particles. This can decrease the time complexity for said calculations (from $O(n)$ to $O(\log(n))$ when using a quadtree algorithm (Xia, Xilin & Liang, 2016) or $O(1)$ when using spatial hashing (Müller, 2007).

### References

- Lague, S. (2023, Oktober 8). Coding Adventure: Simulating Fluids [Video]. YouTube. Retrieved March 24, 2026, from https://www.youtube.com/watch?v=rSKMYc1CQHE
- Lague, S (2025, Oktober 11). Coding Adventure: Simulating Smoke [Video]. YouTube. Retrieved March 24, 2026, from https://www.youtube.com/watch?v=Q78wvrQ9xsU
- Müller, M. (2022, December 3). 17 - How to write an Eulerian fluid simulator with 200 lines of code [Video]. YouTube. Retrieved March 24, 2026, from https://www.youtube.com/watch?v=iKAVRgIrUOU
- Müller, M & Charypar, D & Gross, M. (2003). Particle-Based Fluid Simulation for Interactive Applications. Fluid Dynamics. 2003. 154-159.
- Ihmsen, Markus & Orthmann, Jens & Solenthaler, Barbara & Kolb, Andreas & Teschner, Matthias. (2014). SPH Fluids in Computer Graphics - Eurographics State-of-the-art report.
- An introduction to fluid dynamics. G. K. Batchelor, F.R.S., London (Cambridge University Press), 1967. Pp. xvii, 615; Plates 24; Numerous Figures. 75s. in U.K., $13.50 in U.S.A. (1968). Quarterly Journal of the Royal Meteorological Society, 94(401), 435. https://doi.org/10.1002/qj.49709440128
- Price, J. F. & Woods Hole Oceanographic Institution. (2023). Lagrangian and Eulerian representations of fluid flow [Book]. https://ocw.mit.edu/courses/res-12-001-topics-in-fluid-dynamics-fall-2024/mitres_12_001_f24_essay1_pt1.pdf
- Zhang, Yuming. (2025). Fluid Simulation Analysis of Eulerian, Lagrangian, and Hybrid Approaches for Graphics and CFD Applications. Transactions on Computer Science and Intelligent Systems Research. 9. 258-263. 10.62051/6bg3ab97.
- Stam, J. & Alias, Wavefront. (2003). Real-Time fluid dynamics for games. In Alias | Wavefront. Alias | wavefront. http://graphics.cs.cmu.edu/nsp/course/15-464/Fall09/papers/StamFluidforGames.pdf
- Müller, M. (2007). Real Time Fluids in Games Real Time Fluids in Games [Presentation]. Retrieved May 3, 2026, from https://www.cs.ubc.ca/~rbridson/fluidsimulation/GameFluids2007.pdf
- Xia, Xilin & Liang, Qiuhua. (2016). A GPU-accelerated smoothed particle hydrodynamics (SPH) model for the shallow water equations. Environmental Modelling and Software. 75. 28-43. 10.1016/j.envsoft.2015.10.002. 

## Implementation

For reasons mentioned in the research part of this article, I wanted to create a particle-based fluid simulation (Lagrangian) rather than a grid-based simulation. For the implementation of a particle-based simulation, I've mostly been trying to understand the process Sebastian Lague went through in [his video](https://www.youtube.com/watch?v=rSKMYc1CQHE). Except I wanted to try to make the fluid simulation within C++ and OpenGL rather than Unity C#. This meant I didn't have to work around unnecessary features of engines like Unity, and I believe this gave me a good basis to implement a similar feature in almost any language, tool, or platform. Making it in C++ with OpenGL allowed me to only have the necessary features and might have given me a little more control over the whole process, but it also meant I had to take care of the rendering process. Though I believe making this within unity or similar engines wouldn't have made much of a difference for the resulting implementation. A good thing to note is that this implementation will be in 2D only since I wanted to keep the scope a bit smaller, but I'd love to try and convert it to 3D later on, perhaps in my free time.

For a particle-based fluid simulation, I identified a few key steps to take to get to a point where I could analyze and test. 
- Render particles at different positions in a window
- Estimate the density of particles in an area around each particle.
- Calculate the pressure gradient at the position of each particle.
- Update the position of each particle according to the pressure gradient to account for an incompressible fluid.
- Optimizing the simulation
- Visualizing the fluid

### 1. Render particles

For rendering the particles on screen, I first went with the simplest solution I could come up with. In this case I figured I could just create a Particle struct in the fragment shader consisting of the particles' position and velocity. Then creating a uniform particles array would allow me to send data to the shader. GLSL only allows creating arrays with a size up to 1000, which was fine for initial testing purposes and allowed me to draw all the particles on a single-screen-size quad, and the full fragment shader is only a few lines:

```glsl
void main()
{
    // this way the particle makes use of screen pixel coordinates instead of texcoords. makes sure particles aren't affected by screensize.
    vec2 screenCoords = vec2(TexCoords.x  screen.width, TexCoords.y  screen.height);
    FragColor = vec4(backgroundColor, 1);
    for(int i = 0; i < particleAmount; i++) // dont go over every particle in particles[] since that would create imaginary particles at 0.0, 0.0
    {
        if (length(particles[i].position - screenCoords) < particleRadius){ // if frag is in radius of a particle
            vec3 lerpedColor = mix(particleColor1, particleColor2, length(particles[i].velocity) / 200.0f); // lerp color based on the particles velocity
            FragColor = vec4(lerpedColor, 1);
            break;
        }
    }
}
```

Now all that is left to do is send particle positions to the shader, and it is being rendered correctly. :)

### 2. Estimate the density field

To get the particles to behave more like a fluid, there are two calculations we still have to do. The first and most important one is to calculate the density of the fluid at each particle's location, which will allow us to calculate the pressure for each particle, such that we can move them to maximize incompressibility. To calculate the density of the fluid at a particle's location, we can look at how many particles are in close proximity to the position and at what distance they are located. To convert that information into a density, we will need something called a "smoothing kernel". A smoothing kernel gives a certain weight to a particle, based on its radius and distance to a position, giving a higher weight to particles that are closer. There are different smoothing kernel functions we can choose from which all have different qualities. For calculating the density, we choose to use the following kernel:

```math
W_{\text{spiky}}(r, h) =
\begin{cases}
\frac{12}{\pi h^4} (h - r)^2 & 0 \le r \le h \\
0 & \text{otherwise}
\end{cases}
```

Where $h$ is the smoothing radius of the kernel and $r$ is the distance from the kernel's position.

Multiplying with $\frac{12}{\pi h^4}$ needs to happen to normalize the kernel, meaning that the density will scale properly with the radius $h$ of the kernel, and this value has to be recalculated when the simulation is upgraded to 3D or when we decide to use a different kernel.

Now, to calculate the density of a particle, we need to add the influence of the kernel at every particle position together. Most particles will return an influence of 0 since they are too far away, but some that are inside the radius $h$ will return a value. You can immediately see that this is also one of the bigger bottlenecks for the computation time, since it has to check a lot of particles that aren't even close to its position.

Using this kernel, the density is essentially smoothed out over all the particles, which is why it's called a smoothing kernel.

Now it is easy to store all the density values at every particle's location in an array or list for easy access when calculating the pressure gradient.

```cpp
float ParticleManager::CalculateDensity(const glm::vec2& location) const {
    float density = 0.0f;
    for (auto predictedPos : predictedPositions) {
        float influence = SmoothingKernel(smoothingRadius, glm::distance(predictedPos, location));
        density += influence * mass;
    }
    return density;
}
```
### 3. Calculate pressure
Since the pressure at a particle's position needs to guide the particle to a place where it is closer to a set target density, we will have to know how the density changes the particles' location. Similarly to how the density calculations have to take the density influence of every other particle into account, the pressure calculation has to take into account the density gradient (how the density changes) at every other particle's position. For this we can simply use the derivative of the smoothing kernel to calculate the density gradient at the particle's location when only looking at that other particle. Combining the smoothing kernel derivatives from all other particle positions gives a nice approximation of the pressure at a particle's location.
```cpp
glm::vec2 ParticleManager::CalculatePressureGradient(const int& particleIndex) const {
    glm::vec2 pressureGradient = glm::vec2(0.0f, 0.0f);
    for (int i = 0; i < particleAmount; i++) {
        //skip over itself
        if (particleIndex == i) {continue;}
        float distance = glm::distance(predictedPositions[i], predictedPositions[particleIndex]);
        glm::vec2 direction{};
        if (distance == 0.0f) {direction = glm::normalize(predictedPositions[i] - positions[particleIndex]);}
        else {direction = (predictedPositions[i] - predictedPositions[particleIndex]) / distance;}
        float slope = SmoothingKernelDerivative(smoothingRadius, distance);
        float density = densities[i];
        float sharedPressure = CalculateSharedPressure(density, densities[particleIndex]);

        pressureGradient += sharedPressure  direction  slope * mass / density;
    }
    return pressureGradient;
}
```

### 4. Update particle positions

After calculating the pressure, all that is left to do is sum up all the forces that are acting on each particle and update its velocity and position accordingly: (inputForceComp is used to interact with the fluid using the mouse.)

```cpp
for (int i = 0; i < particleAmount; i++) {
    glm::vec2 pressure = CalculatePressureGradient(i);
    glm::vec2 pressureComp = pressure * pressureMultiplier / densities[i];
    glm::vec2 inputForceComp = glm::vec2(0.0f);
    if (applyInputForce != 0) inputForceComp = ApplyInputForce(mousePos / texelDensity, i, inputForceRadius, inputForceStrength);
    glm::vec2 boundaryForceComp = CalculateBoundaryForces(i) * pressureMultiplier / densities[i];
    velocities[i] +=  (pressureComp + gravityComp + inputForceComp + boundaryForceComp);
    positions[i] += velocities[i] * deltaTime;
}
```

These are all the computational steps we have to do to have a minimal fluid simulation running, and it already displays some fluid-like behavior without adding viscosity, surface tension, or other frictional forces. It runs fairly smooth up to 300 particles, after which the simulation gets noticably slower.

https://github.com/user-attachments/assets/3f1bc620-23b8-4684-960f-cdceb66baea6

Figure 1: Recording of a 300 particles fluid simulation, running on the CPU.

### 5. Optimizing

#### Compute Shader

Compute shaders essentially allow computations to run in parallel, meaning that instead of having to compute every single particle after each other, we can calculate all the particles at the same time (not exactly at the same time but close enough). This will speed up the simulation by the order of magnitude of the amount of particles. Sadly, the compute shader doesn't free us of the expensive density calculation where the particle gets checked against every other particle. This effectively means we reduce computation time by $n$, meaning that the O notation will be of scale $O(n)$ instead of $O(n^2)$. To implement the compute shader, we have to port all our C++ code to GLSL and set up some buffers for the shader to read and write particle information to. Porting the code turned out to be fairly easy due to GLSL being similar in structure to C++.
The CalculatePressureGradient function looks almost identical:
```glsl
vec2  CalculatePressureGradient(in uint particleIndex, in uint particleAmount){
    vec2 pressureGradient = vec2(0.0f,0.0f);
    for (int i = 0; i < particleAmount; i++) {
        if (particleIndex == i) {continue;}
        float dist = distance(predictedPositions[i], predictedPositions[particleIndex]);
        vec2 direction = vec2(0.0f,0.0f);
        float f_particleIndex = float(particleIndex);
        if (dist == 0.0f) {direction = vec2(rand(positions[particleIndex] * f_particleIndex), rand(positions[particleIndex] * -f_particleIndex));}
        else {direction = (predictedPositions[i] - predictedPositions[particleIndex]) / dist;}
        float slope = SmoothingKernelDerivative(smoothingRadius, dist);
        float density = densities[i];
        float sharedPressure = CalculateSharedPressure(density, densities[particleIndex]);

        pressureGradient += sharedPressure * direction * slope * mass / density;
    }
    return pressureGradient;
}
```
Setting up the buffers and compute shader dispatch took some more time to figure out but eventually worked without any major issues. Something important to note is that I decided to use a multipass compute shader setup so I could easily make sure that the density buffers had all the updated densities before calculating the pressure. I am not sure if there is a more efficient or easy way to do that, but this is what worked well and easily.
```cpp
void ComputeParticleManager::UpdateParticles(Shader& computeShader) {
    computeShader.use();
    SetBoundaries();
    ChangeParticleAmount();
    //predictedPos pass
    computeShader.setInt("pass", 0);
    glDispatchCompute(particleAmount, 1, 1);
    glMemoryBarrier(GL_SHADER_STORAGE_BARRIER_BIT);
    //calculate density pass
    computeShader.setInt("pass", 1);
    glDispatchCompute(particleAmount, 1, 1);
    glMemoryBarrier(GL_SHADER_STORAGE_BARRIER_BIT);
    //pressure Gradient pass
    computeShader.setInt("pass", 2);
    glDispatchCompute(particleAmount, 1, 1);
    glMemoryBarrier(GL_SHADER_STORAGE_BARRIER_BIT);

    //fetch buffer data back to cpu
    glBindBuffer(GL_SHADER_STORAGE_BUFFER, positionBuffer);
    glm::vec2* ptr = (glm::vec2*)glMapBuffer(GL_SHADER_STORAGE_BUFFER, GL_READ_ONLY);
    if (ptr) {
        memcpy(positions.data(), ptr,particleAmount * sizeof(glm::vec2));
        glUnmapBuffer(GL_SHADER_STORAGE_BUFFER);
    }
    glBindBuffer(GL_SHADER_STORAGE_BUFFER, velocityBuffer);
    ptr = (glm::vec2*)glMapBuffer(GL_SHADER_STORAGE_BUFFER, GL_READ_ONLY);
    if (ptr) {
        memcpy(velocities.data(), ptr,particleAmount * sizeof(glm::vec2));
        glUnmapBuffer(GL_SHADER_STORAGE_BUFFER);
    }
}
```
Additionally I had to change the way particles are rendered since I wanted to render more than 1000 particles. Instead of drawing all the particles in a single draw call on one screen-space quad, I can simply draw every particle separately by moving around a quad at a prefered size. For this I determine the position of the quad in the vertex shader:
```glsl
void main()
{
    float particlePosX = 2.0f * aPos.x * particleRadius / screenSize.x + particlePosition.x;
    float particlePosY = 2.0f * aPos.y * particleRadius / screenSize.y + particlePosition.y;
    gl_Position = vec4(particlePosX, particlePosY, 0.0, 1.0);
    TexCoords = aTexCoords;
}
```
And then I just render a circle on the quad in the fragment shader:
```glsl
void main()
{
    FragColor = vec4(1,1,1,0);
    vec2 middleCoords = vec2(TexCoords.x - 0.5f, TexCoords.y - 0.5f);
    if (length(middleCoords) < 0.45f){
        vec3 lerpedColor = mix(particleColor1, particleColor2, length(Velocity) / 5.0f); // lerp color based on the particles velocity
        FragColor = vec4(lerpedColor, 1);
    }
    if (FragColor.a == 0) {discard;}
}
```

The compute shader allows the same simulation to run smoothly (looking at both fps and simulation stability) up to about 2500 particles and displays the exact same fluid behavior as the CPU implementation. Though, the already existing fluid dynamics are now even more clear:

https://github.com/user-attachments/assets/eb759d10-96dd-4bd4-9fe2-a546f34145df

Figure 2: Recording of a 2500 particles fluid simulation, running on the GPU.

### 6. Visualizing the Fluid

Due to time constraints, I chose to not yet implement a nice fluid visualization. Something I would like to try in the future is to use marching squares/cubes with interpolation to render an approximate mesh of the fluid. For a 3D implementation of the fluid, I think trying out raymarching like Sebastian Lague did would also be nice, but before that, I would like to experiment with some smaller raymarching projects first.

## Implementation discussion and conclusion

### Notes

Something that wasn't mentioned in the implementation is that for all the density and pressure calculations, predicted positions are used instead of the actual positions. This prediction is calculated by adding the current velocity to the position. The goal of this is to improve the particles' responsiveness to the pressure from other particles and prevent the particles from entering an unpredictable environment (too close to other particles) when simulation parameters should be stable.

### Missing parts

It is important to note that the simulation is far from perfect, and there are some parts missing in the way we simulate our fluid. As far as the current implementation goes, there are at least two aspects that would ideally still be added later: friction between particles / energy loss and viscosity. Both of these would likely make the simulation more stable under a wider range of settings, since both features essentially make sure that particles can't suddenly accelerate, because they would get held back more by other particles. More physical forces like surface tension and stickiness could also still be implemented, and ideally the particles should be able to interact with actual objects for the simulation to be useful past looking really cool.

### Optimizations

In the optimizing part of the implementation, I mentioned that the compute shader doesn't free us of the expensive density calculation where the particle gets checked against every other particle. Luckily there is a workaround, only checking for particles that are in the same region as the particle for which the density needs to be calculated. This can be done using a quadtree algorithm, which reduces the time complexity of the density calculation to $O(log(n))$, or by using spatial hashing, which would essentially reduce the compute time of the next particle positions to a nearly constant value: $O(1)$, and the main bottleneck might simply become a question of how many particles can the GPU compute and render in a reasonable time. I was sadly not able to implement such an optimization on time, and this will stay on my to-do list for later.

Something else that is important to note is that even though the benchmark tool allows for tests with any amount of particles, the simulations start becoming overly chaotic before the framerate starts going below a certain fps (around 0.025s deltatime depending on simulation parameters), and at this point the simulation already becomes useless. The reason for this chaos is that at a certain framerate, the velocity calculation overshoots the predicted particle position, in which case it ends up too close or far away from other particles and keeps accelerating. A solution for this would be to simply have a more stable simulation that can keep up with higher particle counts, which is something that would be a nice next step anyways.

https://github.com/user-attachments/assets/c8a08fb8-5b1b-44ae-ab85-97ee6ef8de12

Figure 3: Recording of the fluid simulation in a chaotic state due to a combination of simulation parameters and low framerate, running on the GPU.

## Benchmarking Tool

The Benchmarking and testing tool is relatively simple. All we need to know to test the performance of this fluid simulation is how long it takes to compute and render a new frame and how much it changes depending on the simulation parameters. For this it would be efficient to know the total deltaTime of each frame and how much of that time is spent on computing the next simulation state and rendering the particles, since these are dependent on the particle count.

The output of the benchmarking tool is a CSV file in the format as follows:

```csv
frame_number, deltaTime, computeTime, renderTime
```

We can set the simulation parameters before we start recording the data. The parameters that have the possibility to be changed are:
* Use CPU or GPU (compute shader)
* Simulation steps per frame
* Particle Amount
* Gravity
* Particle Mass
* Collision Damping
* Input Force Strength
* Pressure Multiplier
* Target Density
* Smoothing Radius (in units)
* Texel Density (pixels / unit)
* Visual Particle Radius (in pixels)

## Tests and Analysis
The goal of the test is to determine how much the compute shader helped with optimizing the simulation and if it behaves as expected. For this, the delta time is compared between the CPU- and GPU-based simulation. Both are also compared with the expected time complexity. Additionally, we also want to know if any other simulation parameters have any influence on the deltatime of the simulation, mainly the Smoothing radius of the particles.

It is important to note that these test were performed using a personal computer with the following specs:
* CPU: AMD Ryzen 7 3800X
* GPU: AMD Radeon RX 5700 XT
* RAM: 16 GB 3200 MHz DDR4

During the measurement the personal computer had a minimal amount of background tasks running.

### Test and Analysis 1
First we start with the deltaTime measurements of both the CPU and GPU. For the CPU simulation, measurements of up to 1000 particles have been done since using any more particles will result in very long recording times, and these measurements should be more than sufficient to determine if the behavior is as expected. For the GPU simulation, the same measurements have been done, but some measurements up to 10000 particles have been added since the GPU-based simulation is obviously capable of more before reaching a similarly slow state. For each measurement, the deltaTime of exactly 500 frames was recorded. The results of the simulation are as follows:

<p align="center">

  <img width="99%" alt="CPU_DeltaTime_measurement" src="https://github.com/MrPancaked/SPH-Fluid-Simulation/blob/main/Graphs%20and%20Images/CPU_DeltaTime_measurement.png" />
Figure 4: deltatime measurements for various amounts of particles, running on the CPU.

  <img width="99%" alt="GPU_DeltaTime_Measurement1" src="https://github.com/MrPancaked/SPH-Fluid-Simulation/blob/main/Graphs%20and%20Images/GPU_DeltaTime_Measurement1.png" />
Figure 5: deltatime measurements for various amounts of particles, running on the GPU.

  <img width="99%" alt="GPU_DeltaTime_Measurement2" src="https://github.com/MrPancaked/SPH-Fluid-Simulation/blob/main/Graphs%20and%20Images/GPU_DeltaTime_Measurement2.png"/>
Figure 6: deltatime measurements for various amounts of particles, running on the GPU.
</p>

So far the behavior seems to be mostly as expected. The deltaTime measurements of the GPU simulation are significantly better compared to the CPU. Some minor inconsistencies are visible in all the graphs where deltatime spikes up for a few frames, but these are likely caused by some background processes interfering with simulation computations, causing it to take slightly longer. Additionally, the measurements for 100 to 1000 particles on the GPU (figure 5) seem to be a lot more spiky and inconsistant than the other measurements. But it is important to note that the order of magnitide of the vertical axis is smaller than in the other graphs, making it look like the measurements are more spiky. The graphs are also overlapping with each other, that is because the difference in deltatime between measurements is the same order of magnitide as the inconsistencies in the measurements.

By averaging the deltaTime over the amount of frames that the recording took, we can start to see how deltaTime scales with the particle amount for both the CPU and GPU. For the CPU we expect the deltaTime to scale quadratically with the particle amount, $O(n^2)$, and for the GPU we expect this to be a linear relationship, $O(n)$. Details on why this is the case can be read in the optimization part of the implementation.

For showing a trendline / fit with the data, we have to choose if we want to anchor it to a certain value at the y-axis. In our case we do not want to do this since we expect to have a baseline deltatime even when there aren't any particles being simulated or rendered; this way we can check if the trendline predicts the same behavior at 0 particles. The error in the data points is the error in the averaged deltatime of each measurement. There is no uncertainty in the input variables (the particle amount), so only the error approximation in delta time due to system irregularities such as background processes matters. This would be estimated to be around 0.01 seconds maximum, looking at the deltaTime measurements from before. Dividing this by the amount of frames per measurement would result in an error with an order of magnitude around $10^{-4}$. Which is too small to show any relevant error on the graphs, so this error will be considered irrelevant for this analysis.

<p align="center">

<img width="48%" alt="CPU_Average_DeltaTime" src="https://github.com/MrPancaked/SPH-Fluid-Simulation/blob/main/Graphs%20and%20Images/CPU_Average_DeltaTime.png" />

<img width="48%" alt="GPU_Average_DeltaTime" src="https://github.com/MrPancaked/SPH-Fluid-Simulation/blob/main/Graphs%20and%20Images/GPU_Average_DeltaTime.png" />

</p>
Figure 7: plotted data displaying average deltatime measurements for various amounts of particles, running on the CPU.

Figure 8: plotted data displaying average deltatime measurements for various amounts of particles, running on the GPU.

Looking at the trendlines, we can see that our datasets clearly adhere to the time complexities that were expected. The CPU-based simulation clearly has a quadratic complexity, and the GPU-based simulation clearly adheres to a linear complexity. This essentially confirms our hypothesis, and the goal of this analysis has already been achieved. Though there are still some things to look at and note.

Firstly, the values of the CPU trendline (figure 7) are calculated to be $y = 1,159 \times 10^{-7} n^2 + 9,4608 \times 10^{-6} n - 6,8123 \times 10^{-4}$, according to the quadratic formula $y = a x^2 + b x - c$. It was expected for $c$ to have a small positive value because there will always be a baseline deltatime even without particles being computed and rendered. The trendline instead suggests it should be negative. This difference could mostly just be explained as a regression artifact (the calculation that determines the trendline formula) and only should be looked into more when analyzing performance when there are almost no particles. The value of $9,4608 \times 10^{-6}$ could most likely be explained by all the calculations that are done once per particle, since it only scales with the particle amount linearly. These are the calculations, such as velocity and position updates, that need to happen every frame, but this value is insignificant compared to $a = 1,159 \times 10^{-7}$ at higher particle counts. The meaning of this exact value is most likely just a combination of all the computation time necessary for the particle density and pressure calculations.

The values of the GPU trendline (figure 8) are calculated to be $y = 5,6683 \times 10^{-6} n - 1,5029 \times 10^{-3}$, according to the linear formula $y = a x - b$. Similar to how $c$ was negative for the CPU trendline, $b$ is also negative for the GPU trendline formula, and the same logic applies here. Since the time complexity has been reduced by a factor of the particle amount $n$, the biggest factor is only $a = 5,6683 \times 10^{-6}$ which is also just a combination of all the computation time necessary for the particle density and pressure calculations, except these calculations now run in parallel.

Something to note, which is barely visible in the GPU data set (figure 8), is the slight change in slope between the first 10 data points (between 100 and 1000 particles) and the other data points (up to 10000 particles). This could potentially be explained by the fact that the GPU computes all the particles in parallel only in theory. At a certain point the GPU still can't run any more compute processes in parallel and needs to take its time to compute some particles at a later moment, and the amount at which it has to do this grows slightly with the amount of particles. The effect of this would probably be even more visible with more data points and would actually make the time complexity slightly quadratic, but this is not important for this analysis, since for the particle amounts we can measure right now, it can still be approximated linearly.

Another error that could potentially have meaningful information is the error in the trendline and how much it deviates from the data set on average. However, the goal was to see if our simulations' time complexity behaves according to our expectations, and such an error analysis will be left for another time as well.

With the last graph, we can clearly conclude again that the GPU-based simulation indeed performs a lot better than the CPU-based simulation.

<p align="center">

<img width="98%" alt="CPUvsGPU_Average_DeltaTime" src="https://github.com/MrPancaked/SPH-Fluid-Simulation/blob/main/Graphs%20and%20Images/CPUvsGPU_Average_DeltaTime.png" />

</p>
Figure 9: average deltatime measurements for various amounts of particles, both on the CPU and GPU for comparison.

### Test and Analysis 2
Then our second test will be if the smoothing radius of the smoothing kernel of the particles will have an effect on the deltatime of the simulation. It is expected that without any spatial optimization data structure that are dependant in the smoothing radius, to limit the amount of calculations per particle, the smoothing radius should not have an influence on the deltatime and time complexity. Since we do not have any spatial optimization data structure yet, we indeed expect this to not have any influence on the deltatime of the simulation.

We will be measuring the deltatime with various smoothing radii between 0.1 and 1 units, for a GPU particle simulation at 10000 particles. Similarly to the other measurements, the results will also be averaged over the amount of measured frames so there more clear relation visible between deltatime and the smoothing radius. 
<p align="center">
<img width="98%" alt="SmoothingRadiusTest" src="https://github.com/MrPancaked/SPH-Fluid-Simulation/blob/main/Graphs%20and%20Images/SmoothingRadiusTest.png" />
Figure 10: deltatime measurements for various smoothing radii, running on the GPU.

<img width="98%" alt="SmoothingRadiusAverage" src="https://github.com/MrPancaked/SPH-Fluid-Simulation/blob/main/Graphs%20and%20Images/SmoothingRadiusAverages.png" />
Figure 11: plotted data displaying average deltatime measurements for various smoothing radii, running on the GPU.
</p>



The inconsistancies in the deltatime measurements in figure 10 are again due to background processes on computer. Except this time, after averaging these inconsistencies over the amount of frames that were measured, the error in the average deltatime is still visible on the graph in figure 11 due to the data points' proximity in deltatime.

From this data it is pretty clear that deltatime and the time complexity aren't dependant on the smoothing radius of the smoothing kernel, which is what was expected. Though this should be tested again once there is a proper spatial optimization data structure algorithm to test. 

## Conclusion and next steps
After analyzing the collected data from both the CPU-based fluid simulation and GPU-based fluid simulation, it is easy to say that using a GPU-based simulation works a lot faster in any case, and there is no reason to still use a CPU-based simulation. Additionally, the smoothing radius of the smoothing kernel used for the density calculations does not seem to have an effect on the computation time for a simulation without a spatial optimization data structure.

With that being said, there are also still some clear improvements that can be made. One important one would be to optimize the simulation further using a region-based algorithm such that particles don't have to check with every other particle, significantly lowering the time complexity of the fluid simulation depending on what type of optimization is implemented, one of which could be a quadtree algorithm that would lower the lookup time complexity to $O(log(n))$. Another method called spatial hashing could lower the lookup time complexity to $O(1)$, which would likely be the best option for this simulation.

Another major improvement would be the visualization of the fluid. For a simple visualization, marching squares (or cubes for 3D) with interpolation to render an approximate mesh of the fluid would be a nice approach. Once a 3D implementation is ready, trying out raymarching like Sebastian Lague did would also be nice, but this requires quite some extra knowledge.