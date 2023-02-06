## Source

`SurfaceTexture.getTransformMatrix(float[])`

Retrieve the 4x4 texture coordinate transform matrix associated with the texture image set by the most recent call to `SurfaceTexture.updateTexImage`.

This transform matrix maps 2D homogeneous texture coordinates of the form `(s, t, 0, 1)` with `s` and `t` in the inclusive range `[0, 1]` to the texture coordinate that should be used to sample that location from the texture.  Sampling the texture outside of the range of this transform is undefined.

The matrix is stored in **column-major** order so that it may be passed directly to OpenGL ES via the `glLoadMatrixf` or `glUniformMatrix4fv` functions.

<pre>
m[offset +  0] m[offset +  4] m[offset +  8] m[offset + 12]
m[offset +  1] m[offset +  5] m[offset +  9] m[offset + 13]
m[offset +  2] m[offset +  6] m[offset + 10] m[offset + 14]
m[offset +  3] m[offset +  7] m[offset + 11] m[offset + 15]
</pre>

If the underlying buffer has a crop associated with it, the transformation will also include a slight scale to cut off a 1-texel border around the edge of the crop. This ensures that when the texture is bilinear sampled that no texels outside of the buffer's valid region are accessed by the GPU, avoiding any sampling artifacts when scaling.

## Caveat

Remember that you are transforming the **texture coordinates**, not the **texture image**. Transforming the texture image forward is the same as transforming the texture coordinates backwards.

![image](https://user-images.githubusercontent.com/1168857/216802592-7cbe9e78-1176-4eb6-92f6-cd8c33e7eaa3.png)

![image](https://user-images.githubusercontent.com/1168857/216802700-963f38d9-37bb-44c2-8edb-7e84b0f01bbf.png)

## Examples

Facing | Camera Sensor orientation<sup><b>[1](#notes)</b></sup> | Device natural orientation | SurfaceTexture transforming matrix<sup><b>[2](#notes)</b></sup> | Matrix transformations
-- | -- | -- | -- | --
 BACK |  `90` | `portrait` | <pre> 0.0, -1.0,  0.0,  1.0,<br/>-1.0,  0.0,  0.0,  1.0,<br/> 0.0,  0.0,  1.0,  0.0,<br/> 0.0,  0.0,  0.0,  1.0</pre> | <pre>Matrix.setIdentityM(matrix, 0);<br/>Matrix.translateM(matrix, 0, 1f, 1f, 0);<br/>Matrix.scaleM(matrix, 0, 1, -1, 1);<br/>Matrix.rotateM(matrix, 0, 90, 0, 0, 1);<sup><b>[3](#notes)</b></sup></pre>

![image](https://user-images.githubusercontent.com/1168857/216860327-05dfc92f-7e78-4338-9743-8f3a4f5ee707.png)

Facing | Camera Sensor orientation<sup><b>[1](#notes)</b></sup> | Device natural orientation | SurfaceTexture transforming matrix<sup><b>[2](#notes)</b></sup> | Matrix transformations
-- | -- | -- | -- | --
FRONT | `270` | `portrait` | <pre> 0.0,  1.0,  0.0,  0.0,<br/>-1.0,  0.0,  0.0,  1.0,<br/> 0.0,  0.0,  1.0,  0.0,<br/> 0.0,  0.0,  0.0,  1.0</pre> | <pre>Matrix.setIdentityM(matrix, 0);<br/>Matrix.translateM(matrix, 0, 0, 1, 0);<br/>Matrix.rotateM(matrix, 0, 270, 0, 0, 1);<sup><b>[3](#notes)</b></sup></pre>

![image](https://user-images.githubusercontent.com/1168857/216862243-53b2e951-126b-4cf8-9497-feed0148ccc4.png)

Facing | Camera Sensor orientation<sup><b>[1](#notes)</b></sup> | Device natural orientation | SurfaceTexture transforming matrix<sup><b>[2](#notes)</b></sup> | Matrix transformations
-- | -- | -- | -- | --
 BACK |   `0` | `landscape` | TODO | TODO

Facing | Camera Sensor orientation<sup><b>[1](#notes)</b></sup> | Device natural orientation | SurfaceTexture transforming matrix<sup><b>[2](#notes)</b></sup> | Matrix transformations
-- | -- | -- | -- | --
FRONT | `180` | `landscape` | TODO | TODO


## <a id="notes"/>Notes

<sup><b>1</b></sup> According to [Android 10 Compatibility Definition 7.5.5 Camera Orientation⁠](https://source.android.com/compatibility/android-cdd#7_5_5_camera_orientation), front and rear-facing cameras "**MUST be oriented so that the long dimension of the camera aligns with the screen’s long dimension.**".

<sup><b>2</b></sup> The matrix is stored in **column-major** order so that it may be passed directly to OpenGL ES via the `glLoadMatrixf` or `glUniformMatrix4fv` functions.

<sup><b>3</b></sup> If you **look from the positive end towards the origin of the axis** the **positive rotation is counter-clockwise**.

![image](https://user-images.githubusercontent.com/1168857/215743634-0e5135fb-9da3-4c0b-a5bf-dec98039b2d4.png)