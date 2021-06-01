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

> Constant Force: Medium

> Starting Velocity: 0

> Drag: 0



**2: Accelerating car with no weight**

> (Same as [1], except horizontal)

**3: Jumping against gravity**

> Constant Force: Medium

> Starting Velocity: Medium (opposite to the constant force)

> Drag: 0

**4: Kick a ball, then it rolls on the ground**

> Constant Force: 0

> Starting Velocity: High

> Drag: High

**5: Kick a ball, then it rolls (or slides) on ice**

> Constant Force: 0
> Starting Velocity: High
> Drag: Low

**6: Squirrel falls with high drag and reach terminal velocity quickly**

> Constant Force: Medium (same as object 1)

> Starting Velocity: 0

>Drag: High

**7: Activate jetpack on an already falling object (reverse jump)**

> Constant Force: Medium

> Starting Velocity: Medium (opposite to the constant force)

> Drag: 0


# Using the Kinematic component and script

![script screenshot](https://user-images.githubusercontent.com/1119607/120265625-f6889900-c2d2-11eb-971f-2cd55b34a43d.png)

This script allows you to control the Current Constant Force and Current Velocity. Here are some additional notes:

### Seperate values for vertical and horizontal drag.

For example a paper plane will have a high vertical drag (falls slowly), but almost no horizontal drag (it can still reach a good distance).

### Not going through colliders

By default it just uses transform.position to move the object. Therefore the object will still detect collisions, but will go through any coliders.

If you don't want to pass through colliders, you can attach a character controller and set UseCharacterController to true.

That way, the object can stand on grounds and not go through walls.

### To move the object

To actually make the KinematicBody move every frame, you have two ways:

If the variable autoMove is false, the movement becomes manual.

You will have to call kinematicBody.DoMove() at every frame.

If the variable autoMove is true, the movement becomes automatic.

kinematicBody.DoMove() will automatically be called every frames in the LateUpdate().
