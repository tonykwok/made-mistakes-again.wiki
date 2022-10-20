
`NTSC = SMPTE 170M = BT 601 525`

`PAL = BT 470 BG = BT 601 625`

https://video.stackexchange.com/questions/16840/ffmpeg-explicitly-tag-h-264-as-bt-601-rather-than-leaving-unspecified


1. ColorSpace: sRGB, using built-in yuv2rgb csc (usually, `itu_601_full_range`)

* MediaCode without setting COLOR_STANDARD to BT.709 (same as preview)

```
Color range                              : Limited
Color primaries                          : BT.709
colour_primaries_Original                : BT.601 PAL
Transfer characteristics                 : BT.709
transfer_characteristics_Original        : BT.601
Matrix coefficients                      : BT.709
matrix_coefficients_Original             : BT.470 System B/G
mdhd_Duration                            : 1932
Codec configuration box                  : avcC
```

* MediaCode and setting COLOR_STANDARD to BT.709 explicitly (softer than preview)

```
Color range                              : Limited
Color primaries                          : BT.709
Transfer characteristics                 : BT.709
Matrix coefficients                      : BT.709
Codec configuration box                  : avcC
```

* MediaCode and setting COLOR_STANDARD to BT.601 PAL explicitly （same as preview）

```
Color range                              : Limited
Color primaries                          : BT.601 PAL
Transfer characteristics                 : BT.709
transfer_characteristics_Original        : BT.601
Matrix coefficients                      : BT.601
matrix_coefficients_Original             : BT.470 System B/G
mdhd_Duration                            : 1900
Codec configuration box                  : avcC
```

* MediaCode and setting COLOR_STANDARD to BT.601 NTSC explicitly （same as preview）

```
Color range                              : Limited
Color primaries                          : BT.601 NTSC
Transfer characteristics                 : BT.709
transfer_characteristics_Original        : BT.601
Matrix coefficients                      : BT.601
mdhd_Duration                            : 1878
Codec configuration box                  : avcC
```
