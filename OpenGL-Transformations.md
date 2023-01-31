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

If you remember these three things you will manage rotation quite easy.

**1. The rotation value are in degrees.**

Most frameworks and math functions on computers use radians but OpenGL use degrees.

**2. When doing several rotations the order are important.**

If you like to restore a rotation you negate the angle or all the axis like this: `glRotatef(angle, x, y, z)` is restored with `glRotatef(angle, -x, -y, -z)` or `glRotatef(-angle, x, y, z)`.

But if you do several rotations after each other like this:

    gl.glRotatef(90f, 1.0f, 0.0f, 0.0f);
    gl.glRotatef(90f, 0.0f, 1.0f, 0.0f);
    gl.glRotatef(90f, 0.0f, 0.0f, 1.0f);

![image](https://user-images.githubusercontent.com/1168857/215682275-9003c61d-ed5e-49ae-9643-80eb65c86e81.png)

And want to restore the mesh to it’s original position you can’t just negate the angle like this:

    gl.glRotatef(90f, -1.0f, 0.0f, 0.0f);
    gl.glRotatef(90f, 0.0f, -1.0f, 0.0f);
    gl.glRotatef(90f, 0.0f, 0.0f, -1.0f);

![image](https://user-images.githubusercontent.com/1168857/215682535-921084fd-2f53-4aca-801e-f118e1846afe.png)

You have to revert the order of the rotations as well like this:

    gl.glRotatef(90f, 0.0f, 0.0f, -1.0f);
    gl.glRotatef(90f, 0.0f, -1.0f, 0.0f);
    gl.glRotatef(90f, -1.0f, 0.0f, 0.0f);

_The order of several rotations is important._

**3. If you look from the positive end towards the origin of the axis the positive rotation is counter-clockwise.**

If you take a pencil in your hand, let the point be in the same direction as your thumb, as in the picture below, then aligns the pencil with the x-axis. Let the pencil’s point be aligned with the positive direction of the axis. Your other fingers will now point in the positive direction of the rotation over that axis.

![image](https://user-images.githubusercontent.com/1168857/215682834-c66e56c9-286c-45b9-a474-15a7dba9854b.png)

## Translate & Rotate

Since both rotation and translations are made within each mesh own coordinate system it is important to remember that the order you do the translation and rotation are very important.

If you do a translation on the mesh first and then rotate it, the translation is made on the current state of the mesh coordinate system and then rotated at the new location.

![image](https://user-images.githubusercontent.com/1168857/215683205-930388fb-3866-48eb-b92c-6da28fabc077.png)

If you first rotate and the move the mesh it will be moved accordingly to its own rotated coordinate system.

![image](https://user-images.githubusercontent.com/1168857/215683304-b6640d2f-6564-4860-920c-fde0017d0ce1.png)

## Scale

`public abstract void glScalef(float x, float y, float z)`

Scaling is just as it sounds and it is possible to scale over each axis separately. Scaling is the same as multiplying all vertexes with the same scalar. In the image below we scale with: `gl.glScalef(2f, 2f, 2f)`. That means that we multiply all vertixes with 2.

![image](https://user-images.githubusercontent.com/1168857/215683502-28adb21d-7319-4c1f-abef-65514e1abad8.png)

## Translate & Scale

The order of scaling and translating does matter. If you translate before scaling the transformation is intact. Like this example, first a translation of 2 units and then scale it by 0.5.

    gl.glTranslatef(2, 0, 0);
    gl.glScalef(0.5f, 0.5f, 0.5f);

![image](https://user-images.githubusercontent.com/1168857/215683781-bd7e4f90-f100-400d-a58a-c85ce3e59565.png)

But if you scale before the translation you get a different result. Since you scale the mesh coordinate system then do the translation you will not move the mesh the same amount as you would before the scaling. So if you first scale with 0.5 and then do a translation of 2 units the result will appear as a translation of 1 unit.

    gl.glScalef(0.5f, 0.5f, 0.5f);
    gl.glTranslatef(2, 0, 0);

![image](https://user-images.githubusercontent.com/1168857/215683820-e88134a5-4da9-4632-b3b1-410b0c88a994.png)

## Load Identity, push and pop matrix

When you translate, rotate or scaling you are not applying the transformation from the same preconditions, you are applying them to the previous transition. You need to be able to reset the position.

*** glLoadIdentity**

`public abstract void glLoadIdentity()`

`glLoadIdentity` replaces the current matrix with the identity matrix. It is the same as calling glLoadMatrix with the identity matrix:

    1 0 0 0
    0 1 0 0
    0 0 1 0
    0 0 0 1

There are situations where you don’t want to reset the model matrix, you rather want to go back to how it was just before your latest transformation.

*** glPushMatrix**

`public abstract void glPushMatrix()`

`glPushMatrix` makes a copy of the current matrix and put it on the stack. This means that when you do any kind of translations after `glPushMatrix` you are doing them on a copy.

*** glPopMatrix**

`public abstract void glPopMatrix()`

To get back to the previous matrix you use the `glPushMatrix` command.

A good practice can be to have one `glLoadIdentity` in the begining of each frame and after that use `glPushMatrix` and `glPopMatrix`.

## Putting it all togetter

So to make something with this new knowlege let us do 3 squares call them A, B and C. Scale them so that B is 50% smaller then A and C is 50% smaller then B. Then let A rotate counter-clockwise in the center of the screen. B should rotate clockwise around A and finaly C rotating clockwise around B and counter-clockwise in a high speed around it’s own center.

    public void onDrawFrame(GL10 gl) {
	// Clears the screen and depth buffer.
	gl.glClear(GL10.GL_COLOR_BUFFER_BIT | GL10.GL_DEPTH_BUFFER_BIT);
	// Replace the current matrix with the identity matrix
	gl.glLoadIdentity();
	// Translates 10 units into the screen.
	gl.glTranslatef(0, 0, -10);

	// SQUARE A
	// Save the current matrix.
	gl.glPushMatrix();
	// Rotate square A counter-clockwise.
	gl.glRotatef(angle, 0, 0, 1);
	// Draw square A.
	square.draw(gl);
	// Restore the last matrix.
	gl.glPopMatrix();

	// SQUARE B
	// Save the current matrix
	gl.glPushMatrix();
	// Rotate square B before moving it, making it rotate around A.
	gl.glRotatef(-angle, 0, 0, 1);
	// Move square B.
	gl.glTranslatef(2, 0, 0);
	// Scale it to 50% of square A
	gl.glScalef(.5f, .5f, .5f);
	// Draw square B.
	square.draw(gl);

	// SQUARE C
	// Save the current matrix
	gl.glPushMatrix();
	// Make the rotation around B
	gl.glRotatef(-angle, 0, 0, 1);
	gl.glTranslatef(2, 0, 0);
	// Scale it to 50% of square B
	gl.glScalef(.5f, .5f, .5f);
	// Rotate around it's own center.
	gl.glRotatef(angle*10, 0, 0, 1);
	// Draw square C.
	square.draw(gl);

	// Restore to the matrix as it was before C.
	gl.glPopMatrix();
	// Restore to the matrix as it was before B.
	gl.glPopMatrix();

	// Increse the angle.
	angle++;
    }

And don’t forget to add angel as a variable as well. Thanks Tim!

    public class OpenGLRenderer implements Renderer {
	private Square square;
	private float angle; // Don't forget to add this.





