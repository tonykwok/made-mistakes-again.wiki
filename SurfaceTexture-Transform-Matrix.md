## Camera Sensor Orientaion

According to [Android 10 Compatibility Definition 7.5.5 Camera Orientation⁠](https://source.android.com/compatibility/android-cdd#7_5_5_camera_orientation), front and rear-facing cameras "**MUST be oriented so that the long dimension of the camera aligns with the screen’s long dimension.**".

## SurfaceTexture Transform Matrix

* `SurfaceTexture.getTransformMatrix(float[])`

Retrieve the 4x4 texture coordinate transform matrix associated with the texture image set by the most recent call to `SurfaceTexture.updateTexImage`.

This transform matrix maps 2D homogeneous texture coordinates of the form `(s, t, 0, 1)` with `s` and `t` in the inclusive range `[0, 1]` to the texture coordinate that should be used to sample that location from the texture.  Sampling the texture outside of the range of this transform is undefined.

The matrix is stored in **column-major** order so that it may be passed directly to OpenGL ES via the `glLoadMatrixf` or `glUniformMatrix4fv` functions.

If the underlying buffer has a crop associated with it, the transformation will also include a slight scale to cut off a 1-texel border around the edge of the crop. This ensures that when the texture is bilinear sampled that no texels outside of the buffer's valid region are accessed by the GPU, avoiding any sampling artifacts when scaling.

### Examples

Facing | Camera Sensor orientation | Device natural orientation | SurfaceTexture transform matrix | Comments
-- | -- | -- | -- | --
 BACK |  `90` | `portrait` | 0.0, -1.0, 0.0, 0.0,<br> -1.0,  0.0, 0.0, 0.0,<br>0.0,  0.0, 1.0, 0.0,<br>1.0, 1.0, 0.0, 1.0 | `Matrix.rotateM(identity, 0, -90, 0, 0, 1)`
FRONT | `270` | `portrait` | ``

### Notes

1. Rotates matrix `m` in place by angle `a` (in degrees) around the axis (`x`, `y`, `z`).

* `android.opengl.Matrix.rotateM(float[] m, int mOffset, float a, float x, float y, float z)`

2. Translates matrix `m` by `x`, `y`, and `z` in place.

* `android.opengl.Matrix.translateM(float[] m, int mOffset, float x, float y, float z)`

3. Scales matrix `m` in place by `sx`, `sy`, and `sz`.

* `android.opengl.Matrix.scaleM(float[] m, int mOffset, float x, float y, float z)`