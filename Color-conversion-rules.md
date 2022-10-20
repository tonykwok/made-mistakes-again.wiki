``` Cpp
/**
 * This class approximates the standard YUV to RGB conversions by factoring the matrix
 * coefficients to 1/256th-s (as dividing by 256 is easy to do with right shift). The chosen value
 * of 256 is somewhat arbitrary and was not dependent on the bit-depth, but it does limit the
 * precision of the matrix coefficients (KR & KB).
 *
 * The maximum color error after clipping from using 256 is a distance of:
 *   0.4 (8-bit) / 1.4 (10-bit) for greens in BT.601
 *   0.5 (8-bit) / 1.9 (10-bit) for cyans in BT.709, and
 *   0.3 (8-bit) / 1.3 (10-bit) for violets in BT.2020 (it is 0.4 for 10-bit BT.2020 limited)
 *
 * Note for reference: libyuv is using a divisor of 64 instead of 256 to ensure no overflow in
 * 16-bit math. The maximum color error for libyuv is 3.5 / 14.
 *
 * The clamping is done using a lookup vector where negative indices are mapped to 0
 * and indices > 255 are mapped to 255. (For 10-bit these are clamped to 0 to 1023)
 *
 * The matrices are assumed to be of the following format (note the sign on the 2nd row):
 *
 * [ R ]     [ _y     0    _r_v ]   [ Y -  C16 ]
 * [ G ]  =  [ _y  -_g_u  -_g_v ] * [ U - C128 ]
 * [ B ]     [ _y   _b_u     0  ]   [ V - C128 ]
 *
 * C16 is 1 << (bitdepth - 4) for limited range, and 0 for full range
 * C128 is 1 << (bitdepth - 1)
 * C255 is (1 << bitdepth) - 1
 *
 * The min and max values from these equations determine the clip range needed for clamping:
 *
 * min = - (_y * C16 + max((_g_u + _g_v) * (C255-C128), max(_r_v, _b_u) * C128)) / 256
 * max = (_y * (C255 - C16) + max((_g_u + _g_v) * C128, max(_r_v, _b_u) * (C255-C128)) + 128) / 256
 *
 * Color conversion rules are dictated by ISO (e.g. ISO:IEC 23008:2)
 *
 * Limited range means Y is in [16, 235], U and V are in [16, 224] corresponding to [-0.5 to 0.5].
 *
 * Full range means Y is in [0, 255], U and V are in [0.5, 255.5] corresponding to [-0.5 to .5].
 *
 * RGB is always in full range ([0, 255])
 *
 * The color primaries determine the KR and KB values:
 *
 * For full range (assuming 8-bits) ISO defines:
 *
 * (   Y   )   (  KR      1-KR-KB       KB  )
 * (       )   (                            )   (R)
 * (       )   (-KR/2   -(1-KR-KB)/2        )   ( )
 * (U - 128) = (-----   ------------    0.5 ) * (G)
 * (       )   ((1-KB)     (1-KB)           )   ( )
 * (       )   (                            )   (B)
 * (       )   (        -(1-KR-KB)/2  -KB/2 )
 * (V - 128)   ( 0.5    ------------  ----- )
 *             (           (1-KR)     (1-KR))
 *
 * (the math is rounded, 128 is (1 << (bitdepth - 1)) )
 *
 * From this
 *
 * (R)      ( 1       0        2*(1-KR)   )   (   Y   )
 * ( )      (                             )   (       )
 * ( )      (    2*KB*(KB-1)  2*KR*(KR-1) )   (       )
 * (G)  =   ( 1  -----------  ----------- ) * (U - 128)
 * ( )      (      1-KR-KB      1-KR-KB   )   (       )
 * ( )      (                             )   (       )
 * (B)      ( 1   2*(1-KB)         0      )   (V - 128)
 *
 * For limited range, this becomes
 *
 * (R)      ( 1       0        2*(1-KR)   )   (255/219  0  0)   (Y -  16)
 * ( )      (                             )   (             )   (       )
 * ( )      (    2*KB*(KB-1)  2*KR*(KR-1) )   (             )   (       )
 * (G)  =   ( 1  -----------  ----------- ) * (0  255/224  0) * (U - 128)
 * ( )      (      1-KR-KB      1-KR-KB   )   (             )   (       )
 * ( )      (                             )   (             )   (       )
 * (B)      ( 1   2*(1-KB)         0      )   (0  0  255/224)   (V - 128)
 *
 * ( For non-8-bit, 16 is (1 << (bitdepth - 4)), 128 is (1 << (bitdepth - 1)),
 * 255 is ((1 << bitdepth) - 1), 219 is (219 << (bitdepth - 8)) and
 * 224 is (224 << (bitdepth - 8)), so the matrix coefficients slightly change. )
 */

struct ColorConverter::Coeffs {
    int32_t _y;
    int32_t _r_v;
    int32_t _g_u;
    int32_t _g_v;
    int32_t _b_u;
};

/**
 * BT.601:  K_R = 0.299;  K_B = 0.114
 *
 * clip range 8-bit: [-277, 535], 10-bit: [-1111, 2155]
 */
const struct ColorConverter::Coeffs BT601_FULL      = { 256, 359,  88, 183, 454 };
const struct ColorConverter::Coeffs BT601_LIMITED   = { 298, 409, 100, 208, 516 };
const struct ColorConverter::Coeffs BT601_LTD_10BIT = { 299, 410, 101, 209, 518 };

/**
 * BT.709:  K_R = 0.2126; K_B = 0.0722
 *
 * clip range 8-bit: [-289, 547], 10-bit: [-1159, 2202]
 */
const struct ColorConverter::Coeffs BT709_FULL      = { 256, 403,  48, 120, 475 };
const struct ColorConverter::Coeffs BT709_LIMITED   = { 298, 459,  55, 136, 541 };
const struct ColorConverter::Coeffs BT709_LTD_10BIT = { 290, 460,  55, 137, 542 };

/**
 * BT.2020:  K_R = 0.2627; K_B = 0.0593
 *
 * clip range 8-bit: [-294, 552], 10-bit: [-1175, 2218]
 *
 * This is the largest clip range.
 */
const struct ColorConverter::Coeffs BT2020_FULL      = { 256, 377,  42, 146, 482 };
const struct ColorConverter::Coeffs BT2020_LIMITED   = { 298, 430,  48, 167, 548 };
const struct ColorConverter::Coeffs BT2020_LTD_10BIT = { 299, 431,  48, 167, 550 };

constexpr int CLIP_RANGE_MIN_8BIT = -294;
constexpr int CLIP_RANGE_MAX_8BIT = 552;
constexpr int CLIP_RANGE_MIN_10BIT = -1175;
constexpr int CLIP_RANGE_MAX_10BIT = 2218;
```


# BT.2020 10bit Limited Range conversion

    1.16438f,  0.00000f, 1.67867f, -0.91569f,
    1.16438f, -0.18733f, -0.65042f, 0.34746f,
    1.16438f, 2.14177f,  0.00000f, -1.14815f,
    0.00000f,  0.00000f, 0.00000f, 1.00000f

    B = 1.168  *(Y - 64) + 2.148  *(U - 512)
    G = 1.168  *(Y - 64) - 0.652  *(V - 512) - 0.188  *(U - 512)
    R = 1.168  *(Y - 64) + 1.683  *(V - 512)

    B = 1196/1024  *(Y - 64) + 2200/1024  *(U - 512)
    G = 1196/1024  *(Y - 64) -  668/1024  *(V - 512) - 192/1024  *(U - 512)
    R = 1196/1024  *(Y - 64) + 1723/1024  *(V - 512)

    min_B = (1196  *(- 64) + 2200  *(- 512)) / 1024 = -1175
    min_G = (1196  *(- 64) - 668  *(1023 - 512) - 192  *(1023 - 512)) / 1024 = -504
    min_R = (1196  *(- 64) + 1723  *(- 512)) / 1024 = -937

    max_B = (1196  *(1023 - 64) + 2200  *(1023 - 512)) / 1024 = 2218
    max_G = (1196  *(1023 - 64) - 668  *(- 512) - 192  *(- 512)) / 1024 = 1551
    max_R = (1196  *(1023 - 64) + 1723  *(1023 - 512)) / 1024 = 1980

    clip range -1175 .. 2218

# BT.709 10bit Limited Range conversion

    (It Seems AOSP is wrong? It uses BT.601?)

    1.16438f,  0.00000f, 1.79274f, -0.97295f,
    1.16438f, -0.21325f, -0.53291f, 0.30148f,
    1.16438f, 2.11240f,  0.00000f, -1.13340f,
    0.00000f,  0.00000f, 0.00000f, 1.00000f

    B = 1.164 * (Y - 64) + 2.018 * (U - 512)
    G = 1.164 * (Y - 64) - 0.813 * (V - 512) - 0.391 * (U - 512)
    R = 1.164 * (Y - 64) + 1.596 * (V - 512)

    B = 1192/1024 * (Y - 64) + 2068/1024 * (U - 512)
    G = 1192/1024 * (Y - 64) -  832/1024 * (V - 512) - 400/1024 * (U - 512)
    R = 1192/1024 * (Y - 64) + 1636/1024 * (V - 512)

    min_B = (1192 * (- 64) + 2068 * (- 512)) / 1024 = -1108
    max_B = (1192 * (1023 - 64) + 517 * (1023 - 512)) / 1024 = 2148

    clip range -1108 .. 2148


# BT.601 10bit Limited Range conversion

    1.16438f,  0.00000f, 1.59603f, -0.87420f,
    1.16438f, -0.39176f, -0.81297f, 0.53167f,
    1.16438f, 2.01723f,  0.00000f, -1.08563f,
    0.00000f,  0.00000f, 0.00000f, 1.00000f

    B = 1.164 * (Y - 64) + 2.018 * (U - 512)
    G = 1.164 * (Y - 64) - 0.813 * (V - 512) - 0.391 * (U - 512)
    R = 1.164 * (Y - 64) + 1.596 * (V - 512)

    B = 1192/1024 * (Y - 64) + 2068/1024 * (U - 512)
    G = 1192/1024 * (Y - 64) -  832/1024 * (V - 512) - 400/1024 * (U - 512)
    R = 1192/1024 * (Y - 64) + 1636/1024 * (V - 512)

    min_B = (1192 * (- 64) + 2068 * (- 512)) / 1024 = -1108
    max_B = (1192 * (1023 - 64) + 517 * (1023 - 512)) / 1024 = 2148

    clip range -1108 .. 2148

***

* https://cs.android.com/android/platform/superproject/+/master:frameworks/av/media/libstagefright/colorconversion/ColorConverter.cpp;l=668-670;drc=487adf977a50cac3929eba15fad0d0f461c7ff0f
* https://hg.mozilla.org/mozilla-central/rev/529a9a8efae1
