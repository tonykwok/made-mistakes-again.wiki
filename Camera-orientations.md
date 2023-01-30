# Camera orientations

If your Android app uses cameras, there are some special considerations when handling orientations. This article presumes you understand the basic concepts of Android camera2 API. You can read our [blog post⁠](https://medium.com/google-developers/detecting-camera-features-with-camera2-61675bb7d1bf) or [summary⁠](https://developer.android.com/reference/android/hardware/camera2/package-summary) for an overview of camera2. We also recommend that you try writing a simple camera app first before approaching the article.

## Background

Handling orientations in Android camera apps is tricky and needs to take the following factors into consideration:

* Natural orientation: The display orientation when the device is in the “normal” position for the device design - usually portrait orientation for mobile phones and landscape orientation for laptops.

* Sensor orientation: The orientation of the sensor physically mounted on the device.

* Display rotation: How much the device is physically rotated from the natural orientation.
    
* Viewfinder size: The size of the viewfinder used for displaying the camera preview.
    Image size output by the camera.

These factors combined introduce a large number of possible UI and preview configurations for camera apps. This document is meant to demonstrate how developers can navigate these and correctly handle camera orientations in Android apps.

To make things a bit simpler, assume all examples involve a rear-facing camera unless otherwise mentioned. In addition, all photos below are simulated to make illustrations visually clearer.

## All about orientations

### Natural Orientation

Natural orientation is defined as the display orientation when the device is in the position it is normally expected to be in. For phones, their natural orientation is often portrait. In other words, phones have shorter widths and longer heights. For laptops, their natural orientation is landscape, meaning they have longer widths and shorter heights. Tablets are a bit more complicated than this - they can be either portrait or landscape.

![Natural orientation illustration with a phone, a laptop and an object from the observer side](https://user-images.githubusercontent.com/1168857/215447827-4d4a256e-ef1f-4fb6-82e8-8ad80f0421cf.png)

### Sensor Orientation

Formally speaking, sensor orientation is measured by the degrees an output image from the sensor needs to be rotated clockwise to match the natural orientation of the device. Put differently, sensor orientation is the number of degrees a sensor is rotated counterclockwise before being mounted on the device. When looking at the screen, the rotation seems to be in the clockwise direction, this is because the rear-camera sensor is installed on the “back” side of the device.

According to [Android 10 Compatibility Definition 7.5.5 Camera Orientation⁠](https://source.android.com/compatibility/android-cdd#7_5_5_camera_orientation), front and rear-facing cameras “MUST be oriented so that the long dimension of the camera aligns with the screen’s long dimension.”.

Output buffers from cameras are landscape-sized. Since the natural orientation of phones is usually portrait, the sensor orientation is typically 90 or 270 degrees from the natural orientation in order to have the long side of the output buffer match the long side of the screen. Sensor orientation is different for devices whose natural orientation is landscape, like Chromebooks. On these devices, image sensors are again placed so the long side of the output buffer matches the long side of the screen. Because these are both landscape-sized, the orientations match and the sensor orientation is 0 or 180 degrees.

![Sensor orientation illustration with a phone, a laptop and an object from the object side](https://user-images.githubusercontent.com/1168857/215448335-8f255274-2a85-4576-8a28-7242475a5db2.png)

All the illustrations below show how things look from the point of view of an observer, looking at the device screen:

![Sensor orientation illustration with a phone, a laptop and an object from the observer side](https://user-images.githubusercontent.com/1168857/215448555-32cf2424-412d-4723-8db4-fc78f18265c6.png)

Consider the following scene:

![A scene with a cute Android figurine (bugdroid)](https://user-images.githubusercontent.com/1168857/215448758-126c068b-d354-4a1a-aad1-5e1f4437993d.png)

From the camera sensor’s perspective, you would see the following:

| Phone | Laptop |
|---|---|
| ![Image illustration from looking through the back camera sensor on a phone](https://user-images.githubusercontent.com/1168857/215449650-04c86761-b8c7-44fe-b8d5-6da00c3815e9.png) | ![Image illustration from looking through the back camera sensor on a laptop](https://user-images.githubusercontent.com/1168857/215449735-12de8938-386c-4e07-a4f1-00f61296d14e.png) |

Because sensor orientation is usually 90 or 270 degrees on phones, without accounting for sensor orientation, the images you would get would look like this:

| Phone | Laptop |
|---|---|
| ![Image illustration from looking through the back camera sensor on a phone](https://user-images.githubusercontent.com/1168857/215450386-7dd24e78-25f8-4df2-8960-f391329fe294.png) | ![Image illustration from looking through the back camera sensor on a laptop](https://user-images.githubusercontent.com/1168857/215450436-47d9a9c8-635f-4412-be9d-b6893cf15ff6.png) |

Suppose the counterclockwise sensor orientation is stored in the variable sensorOrientation. To compensate for sensor orientation, you need to **rotate the output buffers** by `sensorOrientation` **clockwise** to bring the orientation back in alignment with the natural orientation of the device.

In Android, apps can use TextureView or SurfaceView to display their camera preview. Both can handle sensor orientation if apps use them correctly. We’ll detail how you should account for sensor orientation in the following sections.

### Display Rotation

***
https://chromeos.dev/en/android/camera-orientation