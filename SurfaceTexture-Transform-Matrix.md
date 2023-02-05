## Source

`SurfaceTexture.getTransformMatrix(float[])`

Retrieve the 4x4 texture coordinate transform matrix associated with the texture image set by the most recent call to `SurfaceTexture.updateTexImage`.

This transform matrix maps 2D homogeneous texture coordinates of the form `(s, t, 0, 1)` with `s` and `t` in the inclusive range `[0, 1]` to the texture coordinate that should be used to sample that location from the texture.  Sampling the texture outside of the range of this transform is undefined.

The matrix is stored in **column-major** order so that it may be passed directly to OpenGL ES via the `glLoadMatrixf` or `glUniformMatrix4fv` functions.

If the underlying buffer has a crop associated with it, the transformation will also include a slight scale to cut off a 1-texel border around the edge of the crop. This ensures that when the texture is bilinear sampled that no texels outside of the buffer's valid region are accessed by the GPU, avoiding any sampling artifacts when scaling.

## Caveat

Remember that you are transforming the _texture coordinates_, not the _texture image_. Transforming the texture image forward is the same as transforming the texture coordinates backwards.

![image](https://user-images.githubusercontent.com/1168857/216802592-7cbe9e78-1176-4eb6-92f6-cd8c33e7eaa3.png)

![image](https://user-images.githubusercontent.com/1168857/216802664-277c0730-a531-4cf6-a00e-0b2235a9f407.png)

## Example 1

Facing | Camera Sensor orientation<sup><b>*</b></sup> | Device natural orientation | SurfaceTexture TransformMatrix (column-major) | Comments
-- | -- | -- | -- | --
 BACK |  `90` | `portrait` | <pre> 0.0, -1.0,  0.0,  1.0,<br/>-1.0,  0.0,  0.0,  1.0,<br/> 0.0,  0.0,  1.0,  0.0,<br/> 0.0,  0.0,  0.0,  1.0</pre> | <pre>Matrix.setIdentityM(matrix, 0);<br/>Matrix.translateM(matrix, 0, 1f, 1f, 0);<br/>Matrix.scaleM(matrix, 0, 1, -1, 1);<br/>Matrix.rotateM(matrix, 0, 90, 0, 0, 1);</pre>

![tfx90](https://user-images.githubusercontent.com/1168857/216801602-926e5fbb-44b3-4a36-835c-c13b2ef73da4.png)

## Example 2

Facing | Camera Sensor orientation<sup><b>*</b></sup> | Device natural orientation | SurfaceTexture TransformMatrix (column-major) | Comments
-- | -- | -- | -- | --
FRONT | `270` | `portrait` | <pre> 0.0,  1.0,  0.0,  0.0,<br/>-1.0,  0.0,  0.0,  1.0,<br/> 0.0,  0.0,  1.0,  0.0,<br/> 0.0,  0.0,  0.0,  1.0</pre> | <pre>Matrix.setIdentityM(matrix, 0);<br/>Matrix.translateM(matrix, 0, 0, 1, 0);<br/>Matrix.rotateM(matrix, 0, 270, 0, 0, 1);<br/>Matrix.translateM(matrix, 0, -0.5f, -0.5f, 0);</pre>

## Example 3

Facing | Camera Sensor orientation<sup><b>*</b></sup> | Device natural orientation | SurfaceTexture TransformMatrix (column-major) | Comments
-- | -- | -- | -- | --
 BACK |   `0` | `landscape` | TODO | TODO

## Example 4

Facing | Camera Sensor orientation<sup><b>*</b></sup> | Device natural orientation | SurfaceTexture TransformMatrix (column-major) | Comments
-- | -- | -- | -- | --
FRONT | `180` | `landscape` | TODO | TODO

<b>*</b>According to [Android 10 Compatibility Definition 7.5.5 Camera Orientation⁠](https://source.android.com/compatibility/android-cdd#7_5_5_camera_orientation), front and rear-facing cameras "**MUST be oriented so that the long dimension of the camera aligns with the screen’s long dimension.**".

<b>*</b>If you **look from the positive end towards the origin of the axis** the **positive rotation is counter-clockwise**.

![image](https://user-images.githubusercontent.com/1168857/215743634-0e5135fb-9da3-4c0b-a5bf-dec98039b2d4.png)