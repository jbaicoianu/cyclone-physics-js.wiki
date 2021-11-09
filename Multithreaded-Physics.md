(this article is a work in progress)

Since its creation, this physics engine has been single-threaded, and normally runs along side the renderer of our game engine  in the main thread.  This has served us well enough, but it's not ideal.  Modern browsers provide us with a lot of tools that we could use to decouple physics from our rendering thread, and we now have a branch which does just that.

This page talks about how that works - partly to document the functionality, and partly to formalize it in my mind so I can finish cleaning up the code.

# Basic Structure:
Currently, our engine is structured as a single physics "system", which can pick from multiple "processor" types.  The system keeps track of a hierarchy of "rigidbody" objects, each of which can have one of several "collider" object types, and any number of "force" objects.

Since its inception, the engine has had a "cpu" processor, and a stub for a "gpu" processor which never actually got filled in, because GPU-based computation with WebGL 1.0 was always a bit of a hack.  This situation is changing with WebGPU getting closer to being ready to use.  We've also recently implemented a "physx" backend which uses a version of the native PhysX library compiled to WASM.  This currently runs on the CPU in the same thread as the main physics system, and is not GPU accelerated.  Other WASM-based engines (ammo.js, etc) could be plugged in in a similar way.

 - system
   - processor
     - cpu
   - children

# Multithreaded
To work in a multithreaded environment, we run a second instance of the physics system in a worker, and the primary challenge is in keeping the scene in the main thread in sync with the scene in the worker.  This means sending any changes from the main thread (user input, network updates, changes from scripts, newly spawned / destroyed objects, etc) to the worker thread, and then syncing any changes that the physics engine calculated (projectile motion, collision response, etc) back to the main thread to be rendered.

To accomplish this, we've created a new processor type, "worker", which spawns the worker and sets up some event listeners to handle this syncing step.

 - system
   - processor
     - worker
       - system
         - processor
           - physx 
