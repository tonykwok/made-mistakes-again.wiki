## Camera API1

* `android.hardware.Camera.CameraInfo.orientaton`

The orientation of the camera image. The value is the angle that the camera image needs to be rotated **clockwise** so it shows correctly on the display in its natural orientation. It should be 0, 90, 180, or 270.

For example, suppose a device has a naturally tall screen. The back-facing camera sensor is mounted in landscape. You are looking at the screen. If the top side of the camera sensor is aligned with the right edge of the screen in natural orientation, the value should be 90. If the top side of a front-facing camera sensor is aligned with the right of the screen, the value should be 270.

* `android.hardware.Camera.setDisplayOrientation(int degrees)`

Set the clockwise rotation of preview display in degrees. This affects the preview frames and the picture displayed after snapshot. This method is useful for portrait mode applications. Note that preview display of front-facing cameras is flipped horizontally before the rotation, that is, the image is reflected along the central vertical axis of the camera sensor. So the users can see themselves as looking into a mirror.

This does not affect the order of byte array passed in `PreviewCallback#onPreviewFrame`, JPEG pictures, or recorded videos. This method is not allowed to be called during preview.

If you want to make the camera image show in the same orientation as the display, you can use the following code.

<pre>
public static void setCameraDisplayOrientation(Activity activity,
        int cameraId, android.hardware.Camera camera) {
    android.hardware.Camera.CameraInfo info =
            new android.hardware.Camera.CameraInfo();
    android.hardware.Camera.getCameraInfo(cameraId, info);
    int rotation = activity.getWindowManager().getDefaultDisplay()
            .getRotation();
    int degrees = 0;
    switch (rotation) {
        case Surface.ROTATION_0: degrees = 0; break;
        case Surface.ROTATION_90: degrees = 90; break;
        case Surface.ROTATION_180: degrees = 180; break;
        case Surface.ROTATION_270: degrees = 270; break;
    }

    int result;
    if (info.facing == Camera.CameraInfo.CAMERA_FACING_FRONT) {
        result = (info.orientation + degrees) % 360;
        result = (360 - result) % 360;  // compensate the mirror
    } else {  // back-facing
        result = (info.orientation - degrees + 360) % 360;
    }
    camera.setDisplayOrientation(result);
}
</pre>

Starting from API level 14, this method can be called when preview is active.

Note: </b>Before API level 24, the default value for orientation is 0. Starting in API level 24, the default orientation will be such that applications in forced-landscape mode will have correct preview orientation, which may be either a default of 0 or 180. Applications that operate in portrait mode or allow for changing orientation must still call this method after each orientation change to ensure correct preview display in all cases.

## Camera API2

* `public static final Key<Integer> SENSOR_ORIENTATION = new Key<Integer>("android.sensor.orientation", int.class);`

**Clockwise** angle through which the output image needs to be rotated to be upright on the device screen in its native orientation.
 
Also defines the direction of rolling shutter readout, which is from top to bottom in the sensor's coordinate system.

Units: Degrees of clockwise rotation; always a multiple of 90

Range of valid values: 0, 90, 180, 270

* `frameworks/av/CameraUtils::getRotationTransform`

<pre>
status_t CameraUtils::getRotationTransform(const CameraMetadata& staticInfo,
        int mirrorMode, /*out*/int32_t* transform) {
    ALOGV("%s", __FUNCTION__);

    if (transform == NULL) {
        ALOGW("%s: null transform", __FUNCTION__);
        return BAD_VALUE;
    }

    *transform = 0;

    camera_metadata_ro_entry_t entry = staticInfo.find(ANDROID_SENSOR_ORIENTATION);
    if (entry.count == 0) {
        ALOGE("%s: Can't find android.sensor.orientation in static metadata!", __FUNCTION__);
        return INVALID_OPERATION;
    }

    camera_metadata_ro_entry_t entryFacing = staticInfo.find(ANDROID_LENS_FACING);
    if (entryFacing.count == 0) {
        ALOGE("%s: Can't find android.lens.facing in static metadata!", __FUNCTION__);
        return INVALID_OPERATION;
    }

    int32_t& flags = *transform;

    int32_t mirror = 0;
    if (mirrorMode == OutputConfiguration::MIRROR_MODE_AUTO &&
            entryFacing.data.u8[0] == ANDROID_LENS_FACING_FRONT) {
        mirror = NATIVE_WINDOW_TRANSFORM_FLIP_H;
    } else if (mirrorMode == OutputConfiguration::MIRROR_MODE_H) {
        mirror = NATIVE_WINDOW_TRANSFORM_FLIP_H;
    } else if (mirrorMode == OutputConfiguration::MIRROR_MODE_V) {
        mirror = NATIVE_WINDOW_TRANSFORM_FLIP_V;
    }

    int orientation = entry.data.i32[0];
    if (mirror == 0) {
        switch (orientation) {
            case 0:
                flags = 0;
                break;
            case 90:
                flags = NATIVE_WINDOW_TRANSFORM_ROT_90;
                break;
            case 180:
                flags = NATIVE_WINDOW_TRANSFORM_ROT_180;
                break;
            case 270:
                flags = NATIVE_WINDOW_TRANSFORM_ROT_270;
                break;
            default:
                ALOGE("%s: Invalid HAL android.sensor.orientation value: %d",
                      __FUNCTION__, orientation);
                return INVALID_OPERATION;
        }
    } else {
        // - Front camera needs to be horizontally flipped for mirror-like behavior.
        // - Application-specified mirroring needs to be applied.
        // Note: Flips are applied before rotates; using XOR here as some of these flags are
        // composed in terms of other flip/rotation flags, and are not bitwise-ORable.
        switch (orientation) {
            case 0:
                flags = mirror;
                break;
            case 90:
                flags = mirror ^
                        NATIVE_WINDOW_TRANSFORM_ROT_270;
                break;
            case 180:
                flags = mirror ^
                        NATIVE_WINDOW_TRANSFORM_ROT_180;
                break;
            case 270:
                flags = mirror ^
                        NATIVE_WINDOW_TRANSFORM_ROT_90;
                break;
            default:
                ALOGE("%s: Invalid HAL android.sensor.orientation value: %d",
                      __FUNCTION__, orientation);
                return INVALID_OPERATION;
        }

    }

    /**
     * This magic flag makes surfaceflinger un-rotate the buffers
     * to counter the extra global device UI rotation whenever the user
     * physically rotates the device.
     *
     * By doing this, the camera buffer always ends up aligned
     * with the physical camera for a "see through" effect.
     *
     * In essence, the buffer only gets rotated during preview use-cases.
     * The user is still responsible to re-create streams of the proper
     * aspect ratio, or the preview will end up looking non-uniformly
     * stretched.
     */
    flags |= NATIVE_WINDOW_TRANSFORM_INVERSE_DISPLAY;

    ALOGV("%s: final transform = 0x%x", __FUNCTION__, flags);

    return OK;
}
</pre>

* `SurfaceTexture.getTransformMatrix(float[])`

Retrieve the 4x4 texture coordinate transform matrix associated with the texture image set by the most recent call to `SurfaceTexture.updateTexImage`.

This transform matrix maps 2D homogeneous texture coordinates of the form `(s, t, 0, 1)` with `s` and `t` in the inclusive range `[0, 1]` to the texture coordinate that should be used to sample that location from the texture.  Sampling the texture outside of the range of this transform is undefined.

The matrix is stored in **column-major** order so that it may be passed directly to OpenGL ES via the `glLoadMatrixf` or `glUniformMatrix4fv` functions.

If the underlying buffer has a crop associated with it, the transformation will also include a slight scale to cut off a 1-texel border around the edge of the crop. This ensures that when the texture is bilinear sampled that no texels outside of the buffer's valid region are accessed by the GPU, avoiding any sampling artifacts when scaling.

## Examples

`  identity: [ 1.0,  0.0, 0.0, 0.0,  0.0,  1.0, 0.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 0.0, 1.0]`

` rotateZ90: [ 0.0,  1.0, 0.0, 0.0, -1.0,  0.0, 0.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 0.0, 1.0]`

`rotateZ180: [-1.0,  0.0, 0.0, 0.0,  0.0, -1.0, 0.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 0.0, 1.0]`

`rotateZ270: [ 0.0, -1.0, 0.0, 0.0,  1.0,  0.0, 0.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 0.0, 1.0]`

`rotateZ360: [ 1.0,  0.0, 0.0, 0.0,  0.0,  1.0, 0.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 0.0, 1.0]`


Facing | Camera Sensor orientation<sup><b>*</b></sup> | Device natural orientation | SurfaceTexture TransformMatrix (column-major) | Comments
-- | -- | -- | -- | --
 BACK |  `90` | `portrait` | <pre>[0.0, -1.0,  0.0,  0.0,<br/>-1.0,  0.0,  0.0,  0.0,<br/> 0.0,  0.0,  1.0,  0.0,<br/> 1.0,  1.0,  0.0,  1.0]</pre> | <pre>Matrix.translateM(matrix, 0, 0.5f, 0.5f, 0);<br/>Matrix.setIdentityM(matrix, 0);<br/>Matrix.translateM(matrix, 0, 1f, 1f, 0);<br/>Matrix.scaleM(matrix, 0, 1, -1, 1);<br/>Matrix.rotateM(matrix, 0, 90, 0, 0, 1);</pre>
FRONT | `270` | `portrait` | <pre>[0.0, -1.0,  0.0,  0.0,<br/> 1.0,  0.0,  0.0,  0.0,<br/> 0.0,  0.0,  1.0,  0.0,<br/> 0.0,  1.0,  0.0,  1.0]</pre> | <pre>Matrix.translateM(matrix, 0, 0.5f, 0.5f, 0);<br/>Matrix.rotateM(matrix, 0, 270, 0, 0, 1);<br/>Matrix.translateM(matrix, 0, -0.5f, -0.5f, 0);</pre>
 BACK |   `0` | `landscape` | TODO | TODO
FRONT | `180` | `landscape` | TODO | TODO

<b>*</b>According to [Android 10 Compatibility Definition 7.5.5 Camera Orientation⁠](https://source.android.com/compatibility/android-cdd#7_5_5_camera_orientation), front and rear-facing cameras "**MUST be oriented so that the long dimension of the camera aligns with the screen’s long dimension.**".

<b>*</b>If you **look from the positive end towards the origin of the axis** the **positive rotation is counter-clockwise**.

![image](https://user-images.githubusercontent.com/1168857/215743634-0e5135fb-9da3-4c0b-a5bf-dec98039b2d4.png)


