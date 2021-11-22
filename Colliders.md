The following collider/intersection types are currently supported or planned:

<table>
 <tr><td>           </td><td> Vertex</td><td> Triangle </td><td> Plane </td><td> Sphere </td><td> Box </td><td> Cylinder </td><td> Capsule </td><td> Cone </td><td> Mesh </td><td> Heightmap </td></tr>
 <tr><td> Vertex    </td><td>   ✓   </td><td>     ✓    </td><td>   ✓   </td><td>    ✓   </td><td>  ✓  </td><td>          </td><td>    ✓    </td><td>      </td><td>      </td><td>           </td></tr>
 <tr><td> Triangle  </td><td>   ✓   </td><td>          </td><td>       </td><td>    ✓   </td><td>     </td><td>          </td><td>    !    </td><td>      </td><td>      </td><td>           </td></tr>
 <tr><td> Plane     </td><td>   ✓   </td><td>          </td><td>   x   </td><td>    ✓   </td><td>  ✓  </td><td>    ✓     </td><td>         </td><td>      </td><td>       </td><td>           </td></tr>
 <tr><td> Sphere    </td><td>   ✓   </td><td>     ✓    </td><td>   ✓   </td><td>    ✓   </td><td>  ✓  </td><td>    ✓     </td><td>    ✓    </td><td>      </td><td>   ✓   </td><td>           </td></tr>
 <tr><td> Box       </td><td>   ✓   </td><td>          </td><td>   ✓   </td><td>    ✓   </td><td>  !  </td><td>          </td><td>    !    </td><td>      </td><td>       </td><td>           </td></tr>
 <tr><td> Cylinder  </td><td>       </td><td>          </td><td>   ✓   </td><td>    ✓   </td><td>     </td><td>          </td><td>    ✓    </td><td>      </td><td>       </td><td>           </td></tr>
 <tr><td> Capsule   </td><td>   ✓   </td><td>     !    </td><td>       </td><td>    ✓   </td><td>  !  </td><td>    ✓     </td><td>    ✓    </td><td>      </td><td>   !   </td><td>           </td></tr>
 <tr><td> Cone      </td><td>       </td><td>          </td><td>       </td><td>        </td><td>     </td><td>          </td><td>         </td><td>      </td><td>       </td><td>           </td></tr>
 <tr><td> Mesh      </td><td>       </td><td>          </td><td>       </td><td>    ✓   </td><td>     </td><td>          </td><td>    !    </td><td>      </td><td>       </td><td>           </td></tr>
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
 * ~~vertex_vertex~~ ~~vertex_triangle~~ ~~vertex_plane~~ ~~vertex_sphere~~ ~~vertex_box~~ vertex_cylinder ~~vertex_capsule~~ vertex_cone vertex_heightmap
 * triangle_triangle triangle_plane ~~triangle_sphere~~ triangle_box triangle_cylinder ~~triangle_capsule~~ triangle_cone triangle_heightmap
 * ~~plane_sphere~~ ~~plane_box~~ ~~plane_cylinder~~ plane_capsule plane_cone plane_heightmap
 * ~~sphere_sphere~~ ~~sphere_box~~ ~~sphere_cylinder~~ ~~sphere_capsule~~ sphere_cone sphere_heightmap
 * box_box box_cylinder box_capsule box_cone box_heightmap
 * cylinder_cylinder cylinder_capsule cylinder_cone cylinder_heightmap
 * ~~capsule_capsule~~ capsule_cone capsule_heightmap
 * cone_cone cone_heightmap


References:
 * Plane, sphere, box: http://procyclone.com/
 * Cylinder: http://www10.informatik.uni-erlangen.de/Publications/Theses/2010/Suenkel_BA_10.pdf