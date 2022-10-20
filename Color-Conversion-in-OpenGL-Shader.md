# BT.601 Full Range YUV <-> RGB Conversion

```
vec3 cscMatrix = vec3(
    1f,      1f,        1f,
    0f,     -0.344136f, 1.772f,
    1.402f, -0.714136f, 0.00000f,
};

vec3 yuv = texture(...);
yuv.r = yuv.r - 0.0;
yuv.g = yuv.g - 0.5;
yuv.b = yuv.b - 0.5;

vec3 rgb = clamp(cscMatrix * yuv, 0.0, 1.0);

yuv.r =   0 + (   0.299 * rgb.r) + (   0.587 * rgb.g) + (   0.114 * rgb.b)
yuv.g = 128 - (0.168736 * rgb.r) - (0.331264 * rgb.g) + (     0.5 * rgb.b)
yuv.b = 128 + (     0.5 * rgb.r) - (0.418688 * rgb.g) - (0.081312 * rgb.b)
```

# BT.601 Limited Range YUV <-> RGB Conversion

