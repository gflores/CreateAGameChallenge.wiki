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

![Constant Force, Drag, Velocity, Position](https://user-images.githubusercontent.com/1119607/120137657-63366180-c207-11eb-9f0b-02ce034b3327.png)

![](https://user-images.githubusercontent.com/1119607/120139129-65e68600-c20a-11eb-8c3c-288783aba370.png)

# Movement Examples
![](https://user-images.githubusercontent.com/1119607/120263067-90e5de00-c2cd-11eb-9f4c-66915a12ea29.gif)

**1: Falling object from rest, with no drag.**

> Current constant force: Medium

> Starting Velocity: 0

> Drag: 0



**2: Accelerating car with no weight**

> (Same as [1], except horizontal)

**3: Jumping against gravity**

> Current constant force: Medium

> Starting Velocity: Medium (opposite to the constant force)

> Drag: 0

**4: Kick a ball, then it rolls on the ground**

> Current constant force: 0

> Starting Velocity: High

> Drag: High

**5: Kick a ball, then it rolls (or slides) on ice**

> Current constant force: 0
> Starting Velocity: High
> Drag: Low

**6: Squirrel falls with high drag and reach terminal velocity quickly**

>Current constant force: Medium (same as object 1)

>Starting Velocity: 0

>Drag: High

**7: Activate jetpack on an already falling object (reverse jump)**

> Current constant force: Medium

> Starting Velocity: Medium (opposite to the constant force)

> Drag: 0