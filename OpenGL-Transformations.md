## Coordinate System

OpenGL uses a so called right-handed coordinate system. A system is called right-handed if you look from the positive end towards the origin of the axis the counter-clockwise rotation is considered to be a positive rotation.

When you have started up your view and haven’t applied any transformations the axis are aligned like this: The x-axis goes from left to right, the y-axis comes from the bottom and goes up and the z-axis is moving from the back of the screen towards the front of the screen.

![Coordinate System](https://user-images.githubusercontent.com/1168857/215652798-4fbbd80c-fd51-4cba-bb76-5d04ebf3f729.png)

## Translate

`public abstract void glTranslatef(float x, float y, float z)`

A translations added to the matrix makes the mesh appear as it has been moved. Translations are made along the axis and with no rotation added the axis are in there default state. Translation affects all the vertices in a polygon the same amount over the same axis. Translations are simply additions and subtractions to a current value. The image to the below shows a translation in 2 dimensions.

![Coordinate System](https://user-images.githubusercontent.com/1168857/215653073-ced2e284-8237-41c6-ac9e-6a09c85044db.png)

The start point is `{x:-2, y:1}` we like to go to `{x:1, y:3}` so we add `{x:3, y:2}`.

A simple addition: `{x:-2, y:1} + {x:3, y:2} = {x:-2 + 3, y:1 + 2} = {x:1, y:3}`.

In 3 dimensions we do the same, if we are located at position: `{x:1, y:1, z:0}` and we like to move 3 units into the screen we add `{x:0, y:0, z:-3}` and end up at: `{x:1, y:1, z:-3}`.

In the last tutorial, we moved the square 4 units into the screen just to be able to see the square. What we did was that we added `{x:0, y:0, z:-4}` to the current position. This is the code we used for the translation:

    // Translates 4 units into the screen.
    gl.glTranslatef(0, 0, -4);

_If you do several translations after each other the order of the movement is along the X, Y and Z axis, in that order. On translate the order isn’t so important but when we do a rotation it’s really important._

It can be quite tricky to remember how the axis are aligned. Fortunate there is a good trick to remember the direction of the axis. Hold your left hand like the photo below. The point on each finger represents the positive direction on one axis. Your thumb is y-axis, index finger is x-axis and your middle finger would represent the z-axis. When I first started with 3D programming I actually wrote the letters, x, y and z on my fingers :)

![Help with the axis](https://user-images.githubusercontent.com/1168857/215653492-09648574-4aee-4eb4-a8c2-ec3e98e5488e.png)

## Rotate

`public abstract void glRotatef(float angle, float x, float y, float z)`

Rotating is what it sounds like. You add a rotation to the matrix making it appears like the mesh are rotated. With no translation before the rotation is around the origo. The x, y and z values defines the vector to rotate around. The angle value is the number of degrees to rotate. 

![image](https://user-images.githubusercontent.com/1168857/215653730-ff1280ef-5425-4ac3-b749-cb8c46458519.png)


