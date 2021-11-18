## Current State
As written, the physics collision system is designed to work as a full-world simulation - you add all your rigidbodies into the system, assign colliders, constraits, forces, and other physical properties to them, and then let the processor iterate over time while your application manipulates the state of the objects within the system.  Events are fired when collisions occur, and the default collision response is handled via simple conservation of momentum equations.

Rigid bodies can have force generators attached to them, which lets us add any combination of friction, drag, springs, buoyancy, gravity, aerodynamic lift, magnetic attraction, or any number of other physical forces which might change from frame to frame.  These generators make it simple to build complex physical systems - for example, an airplane can be simulated with several aerodynamic lift forces, gravity, and a couple of static force generators to represent thrust.  Cars can be made by linking wheel cylinders to the chassis via spring forces with distance constraints.  In this manner, you can build a number of composable machines out of simpler parts.

## Possible Improvements
After several years of use, it's become clear that this way of doing things has some limitations.  Developers often have a need to calculate the answer to one-off queries of the type that the engine is implementing internally, but can't since they aren't exposed in a way which makes this easy to do.  Even internally, it neglects the fact that many collision types are just compounded versions of other types - for example, the mesh-sphere collider involves a number of triangle-sphere collision tests, and sphere-sphere might make use of capsule (swept-sphere) collision tests if the velocity is high enough for tunneling to be a factor, etc.

A better approach would be for the library to be restructured as a collection of generic physics and intersection solver functions and classes.  The usual game physics engine approach normally only implements basic Newtonian projectile physics, a collection of collision types/intersection tests, and some constraints - which is enough to make a world feel solid and active, but if you need more advanced types of forces, it's up to you to code them yourself.

## Next-gen Physics Engines
Traditional wisdom for game development has always been that real physics is too hard and too computationally expensive and that you get better results from faking it, but the faster computers get and the more people come to expect from their immersive experiences, the more it makes sense to model our game world's physical rules on the real world as much as possible - we can still get arcade-like gameplay by tweaking parameters like gravity, or by using simplified models to represent objects (eg, representing a car as a rolling ball for super simple arcade driving game play, or physically simulate every detail from torque curves, differential slips, wheel-to-road surface contact friction, rolling vs dynamic, etc. for a full simulator-style game)

## Branches of Physics
The study of physics is already split up into various branches, so it makes sense to organize things along these same lines.  As mentioned above, traditional game physics engines are really only interested in classical mechanics, but we increasingly see games which turn other physical simulations into interesting and fun game elements.

 - Classical mechanics
   - Projectile physics
   - Conservation of momentum
   - Universal gravitation
 - Thermodynamics
   - Transfer of energy between objects
   - State changes (ice => water => steam) 
   - Ideal gas law (pressure/volume/temperature)
 - Electromagnetism
   - Magnetic attraction/repulsion
   - Friction / drag
   - Collision response
   - Electricity
 - Fluid dynamics
   - liquid and gas flows
   - Particle simulations
 - Relativity
   - Unified equations for representing space/time
   - Behaves the same as classical mechanics at low velocities, but relativity takes into account the effects of increased mass and time dilation as the travelling object approaches the speed of light
 - Quantum mechanics
   - Subatomic behavior
   - Probably the least applicable to game development and simulation
 - Optics
   - Lenses
   - Lasers
   - Atmospheric optics (Mie/Rayleigh scattering)
 - Engineering physics
   - Materials science (tensile strength, compressive load, torsion, etc)

## Existing Implementations
Clearly a lot of work has been done already on computational simulation, and there must exist software that academics and different non-gaming industries use in the teaching, study, and practical applications of these various branches of science.  Let's explore some existing physics libraries / engines and see what already exists

- Ammo.js / Bullet / ODE: These are all gaming-specific physics engines, which do a terrific job of implementing simple Newtonian projectile physics, collision detection, and a platform for building some pretty advanced realtime simulations.  However, most of these engines leave it up to applications to define more advanced behavior - they give you a simple way to add a force vector, in Newtons, to a rigid or soft body - but it's up to you to implement many of those forces yourself.  If you want to create a unique gameplay element around some physical phenomenon like gravity, lenses, electrical circuits, magnetism, heat transfer, or pressure - it's up to you to figure out for yourself.
- PhysX: PhysX is probably the most complete of the gaming-specific physics engines, with simulations for things like smoke, fabric, and fluid dynamics.  It can make for some very impressive effects, and opens up a lot of possibilities for unique gameplay elements. https://www.youtube.com/watch?v=7afbinypdPo
- SymPy Physics module: a Python library for symbolic mathematics.  Contains a number of modules implementing various scientific equation solvers, organized by branch https://docs.sympy.org/latest/modules/physics/index.html
- Matlab: Matlab is "a multi-paradigm numerical computing environment and proprietary programming language" -  a commercial package for solving any number of scientific and mathematical problems, used heavily by academia and scientists.  It's probably the most complete collection, and constitutes an entire programming language which can be used to solve incredibly complex equations.  The downsides are its proprietary nature and expense, and the fact that it's an entirely new language to learn, and requires you to have a pretty solid understanding of the underlying scientific principles already - it's not easy to integrate in ways which we use physics systems in games today.
- TI-8x BASIC programs - these are a trip. People made programs for automatically solving a wide variety of physics/math programs for their TI-8x calculators, and those programs are still available today.  While they're of limited use for us here, they serve as an example of the types of solvers we need, and the idea of being able to make use of these older libraries by way of emulators is intriguing. https://www.ticalc.org/pub/83plus/basic/science/physics/

## Structure Brainstorming
None of these are any good.  Just throwing out ideas.  Ignore this for now.
```
physics.dynamics.getVfromV0AT(v0, a, t);
                .getPositionFromPositionVelocityAccelerationTime(x0, v0, a, t);

physics.dynamics.velocity.from(v0, a, t);
physics.dynamics.position.from(x0, v0, a, t);
physics.dynamics.acceleration.from(force, mass);
physics.dynamics.acceleration.from(v, v0, t);

```