## Current State
As written, the physics collision system is designed to work as a full-world simulation - you add all your rigidbodies into the system, assign colliders and other physical properties to them, and then let the processor iterates over time while your application manipulates the state of the objects within the system.  Internally, many functions exist to facilitate this - helper functions for testing whether various primitives intersect with other types of primitives, and solvers for various physical equations like projectile motion, friction, drag, springs, buoyancy, gravity, aerodynamic lift, etc.

After several years of use, it's become clear that this way of doing things has some limitations.  Developers often have a need to calculate the answer to one-off queries of the type that the engine is implementing internally, but can't since they aren't exposed in a way which makes this easy to do.  Even internally, it neglects the fact that many collision types are just compounded versions of other types - for example, the mesh-sphere collider involves a number of triangle-sphere collision tests, and sphere-sphere might make use of capsule (swept-sphere) collision tests if the velocity is high enough for tunneling to be a factor, etc.

A better approach would be for the library to be restructured as a collection of generic physics and intersection solver functions and classes.  The usual game physics engine approach normally only implements basic Newtonian projectile physics, a collection of collision types/intersection tests, and some constraints - which is enough to make a world feel solid and active, but if you need more advanced types of forces, it's up to you to code them yourself.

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