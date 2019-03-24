The following collider/intersection types are currently supported or planned:

<table>
 <tr><td>           </td><td> Vertex</td><td> Triangle </td><td> Plane </td><td> Sphere </td><td> Box </td><td> Cylinder </td><td> Capsule </td><td> Cone </td><td> Mesh </td><td> Heightmap </td></tr>
 <tr><td> Vertex    </td><td>   ✓   </td><td>     ✓    </td><td>   ✓   </td><td>    ✓   </td><td>  ✓  </td><td>          </td><td>         </td><td>      </td><td>      </td><td>           </td></tr>
 <tr><td> Triangle  </td><td>   ✓   </td><td>          </td><td>       </td><td>    ✓   </td><td>     </td><td>          </td><td>         </td><td>      </td><td>      </td><td>           </td></tr>
 <tr><td> Plane     </td><td>   ✓   </td><td>          </td><td>   x   </td><td>    ✓   </td><td>  ✓  </td><td>    ✓     </td><td>         </td><td>      </td><td>       </td><td>           </td></tr>
 <tr><td> Sphere    </td><td>   ✓   </td><td>     ✓    </td><td>   ✓   </td><td>    ✓   </td><td>  ✓  </td><td>    ✓     </td><td>    ✓    </td><td>      </td><td>   !   </td><td>           </td></tr>
 <tr><td> Box       </td><td>   ✓   </td><td>          </td><td>   ✓   </td><td>    ✓   </td><td>  !  </td><td>          </td><td>         </td><td>      </td><td>       </td><td>           </td></tr>
 <tr><td> Cylinder  </td><td>       </td><td>          </td><td>   ✓   </td><td>    ✓   </td><td>     </td><td>          </td><td>         </td><td>      </td><td>       </td><td>           </td></tr>
 <tr><td> Capsule   </td><td>       </td><td>          </td><td>       </td><td>    ✓   </td><td>     </td><td>          </td><td>         </td><td>      </td><td>       </td><td>           </td></tr>
 <tr><td> Cone      </td><td>       </td><td>          </td><td>       </td><td>        </td><td>     </td><td>          </td><td>         </td><td>      </td><td>       </td><td>           </td></tr>
 <tr><td> Mesh      </td><td>       </td><td>          </td><td>       </td><td>    !   </td><td>     </td><td>          </td><td>         </td><td>      </td><td>       </td><td>           </td></tr>
 <tr><td> Heightmap </td><td>       </td><td>          </td><td>       </td><td>        </td><td>     </td><td>          </td><td>         </td><td>      </td><td>       </td><td>           </td></tr>
</table>

<table>
 <tr><th colspan=2>Key</th></tr>
 <tr><td>✓</td><td>Fully supported</td></tr>
 <tr><td>!</td><td>Work in progress</td></tr>
 <tr><td> </td><td>Not yet supported</td></tr>
 <tr><td>x</td><td>Won't be supported</td></tr>
</table>


Potential candidates for future colliders:
 * Torus
 * BSP / Octrees
 * n-gon
 * Convex hull

Helper functions TODO:
 * ~~vertex_vertex~~ ~~vertex_triangle~~ ~~vertex_plane~~ ~~vertex_sphere~~ ~~vertex_box~~ vertex_cylinder vertex_capsule vertex_cone vertex_heightmap
 * triangle_triangle triangle_plane ~~triangle_sphere~~ triangle_box triangle_cylinder triangle_capsule triangle_cone triangle_heightmap
 * ~~plane_sphere~~ ~~plane_box~~ ~~plane_cylinder~~ plane_capsule plane_cone plane_heightmap
 * ~~sphere_sphere~~ ~~sphere_box~~ ~~sphere_cylinder~~ ~~sphere_capsule~~ sphere_cone sphere_heightmap
 * box_box box_cylinder box_capsule box_cone box_heightmap
 * cylinder_cylinder cylinder_capsule cylinder_cone cylinder_heightmap
 * capsule_capsule capsule_cone capsule_heightmap
 * cone_cone cone_heightmap


References:
 * Plane, sphere, box: http://procyclone.com/
 * Cylinder: http://www10.informatik.uni-erlangen.de/Publications/Theses/2010/Suenkel_BA_10.pdf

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