## Notes on possible improvements
As written, the physics collision system is designed to work as a full-world simulation - you add all your rigidbodies into the system, assign colliders to them, and then let the processor iterates over time.  Internally, many functions exist to facilitate this - helper functions for testing whether various primitives intersect with other types of primitives, and solvers for various physical equations like projectile motion, friction, drag, springs, buoyancy, gravity, aerodynamic lift, etc.

After several years of use, it's become clear that this way of doing things has some limitations.  Developers often have a need to calculate the answer to one-off queries of the type that the engine is implementing internally, but can't since they aren't exposed in a way which makes this easy to do.  Even internally, it neglects the fact that many collision types are just compounded versions of other types - for example, the mesh-sphere collider involves a number of triangle-sphere collision tests, and sphere-sphere might make use of capsule (swept-sphere) collision tests if the velocity is high enough for tunneling to be a factor, etc.

A better approach would be for the library to be restructured as a collection of generic physics and intersection solver functions and classes.  The usual game physics engine approach normally only implements basic Newtonian projectile physics, a collection of collision types/intersection tests, and some constraints - which is enough to make a world feel solid and active, but if you need more advanced types of forces, it's up to you to code them yourself.

## Branches of Physics
The study of physics is already split up into various branches, so it makes sense to organize things along thee same lines.  As mentioned above, traditional game physics engines are really only interested in classical mechanics, but we increasingly see games which turn other physical simulations into interesting and fun game elements.

 - Classical mechanics
   - Projectile physics
   - Friction / drag
   - Collision response
 - Thermodynamics
   - Transfer of energy between objects
   - Ideal gas law (pressure/volume/temperature)
   - State changes (ice => water => steam) 
 - Electromagnetism
 - Relativity
 - Quantum mechanics
 - Optics
 - Engineering physics