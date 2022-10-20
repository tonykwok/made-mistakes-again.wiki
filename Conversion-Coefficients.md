# Conversion Coefficients

|Coefficients | BT. 601 | BT. 709 | BT.2020 |
| --- | --- | --- | --- |
| `Kr` | `0.299` | `0.2126` | `0.2627` |
| `Kg` | `0.587` | `0.7152` | `0.678` |
| `Kb` | `0.114` | `0.0722` | `0.0593` |

* https://en.wikipedia.org/wiki/YCbCr#ITU-R_BT.601_conversion
* https://en.wikipedia.org/wiki/YCbCr#ITU-R_BT.709_conversion
* https://en.wikipedia.org/wiki/YCbCr#ITU-R_BT.2020_conversion

***

* BT.601 Full Range YUV -> RGB Conversion

```

R' = Y' +        0 * (U' - 128) +    1.402 * (V' - 128)
G' = Y' - 0.344136 * (U' - 128) - 0.714136 * (V' - 128)
B' = Y' +    1.722 * (U' - 128) +        0 * (V' - 128)

private static final float[] MATRIX_YUV_TO_RGB_COLOR_TRANSFORM = {
    1f,      1f,        1f,
    0f,     -0.344136f, 1.772f,
    1.402f, -0.714136f, 0.00000f,
};

GLES20.glUniformMatrix3fv(mUniformColourTransform, /* count= */ 1, /* transpose= */ false, MATRIX_YUV_TO_JPEG_COLOR_TRANSFORM, /* offset= */ 0);

vec3 yuv = texture(...);
yuv.r = yuv.r - 0.0;
yuv.g = yuv.g - 0.5;
yuv.b = yuv.b - 0.5;

vec3 rgb = clamp(uColorTansform * yuv, 0.0, 1.0);

```

* BT.601 Full Range RGB -> YUV Conversion

```
Y' =   0 + (   0.299 * R') + (   0.587 * G') + (   0.114 * B')
U' = 128 - (0.168736 * R') - (0.331264 * G') + (     0.5 * B')
V' = 128 + (     0.5 * R') - (0.418688 * G') - (0.081312 * B')
```


