1. Physics framework
We need some framework to manage the physics stuff, something like a RigidBody component which will affect the object transform to move it around. There's already a manager object ("PhysicsWorld") which manages collision, we can probably use it to manage the physics bodies in the scene.

2. Collision groups
We will likely have multiple colliders on a single object (eg. colliders on a chair to determine where it got hit). The current system supports multiple collider for sure, but we need some concepts of "collision groups". This is necessary to determine that "a part of the chair" collided with something. Also, we probably don't want to check collision among the colliders of the same group (eg. chair leg against other char leg). This is a fairly large task, so 2 ppl can maybe work on it.

3. Automatic collider size 
Currently the only way to add colliders to object is "by hand". That means that the collider needs to be sized manually  and checked in the scene that it fits the object appropriately. Many (if not all) of the objects will be imported 3D models, and likely of common shapes (boxes, spheres), we would need to add a method(a) that calculates the needed size for the collider so it fits the object. 