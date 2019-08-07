1. Physics framework
We need some framework to manage the physics stuff, something like a RigidBody component which will affect the object transform to move it around.

2. Collision groups
We will likely have multiple colliders on a single object (eg. colliders on a chair to determine where it got hit). The current system supports multiple collider for sure, but we need some concepts of "collision groups". This is necessary to determine that "a part of the chair" collided with something. Also, we probably don't want to check collision among the colliders of the same group (eg. chair leg against other char leg).