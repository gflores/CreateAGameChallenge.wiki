## Reading this section is optional.

You don't have add new physics mechanics, adjust the movement control or create new moves.
You could build the game around other game mechanics (for ex: shooting, finding keys to open doors, other sorts of puzzles etc...), or just have a good level design.

However if you want to add new kinds of physics and movements, using the KinematicBody component makes it very simple.

For example you could implement: walking on ground and sliding on ice.
Jumping in the air, jumping in space, or jumping while in the ocean.
Reversing gravity, forward dash, double jump, flying, floating, hovering.

Keep reading if you want to learn how to use the KinematicBody script.

## KinematicBody

KinematicBody mimics the unity Rigidbody, except it does it all with scripting with very few variables.

You can control and create movement by changing 3 variables: ConstantForce, Drag, and Velocity.

![Constant Force, Drag, Velocity, Position](https://user-images.githubusercontent.com/1119607/120137218-6715b400-c206-11eb-8f2b-272dfe72e674.png)

