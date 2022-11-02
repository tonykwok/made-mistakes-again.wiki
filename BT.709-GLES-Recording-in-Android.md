When recording `BT.709` camera preview stream uses `GLES` and `MediaCodec` on Android:

* `MediaCodec` without setting `COLOR_STANDARD` explicitly (same as preview?)

```
Color range                              : Limited
Color primaries                          : BT.709
Transfer characteristics                 : BT.709
transfer_characteristics_Original        : BT.601
Matrix coefficients                      : BT.709
matrix_coefficients_Original             : Identity
Codec configuration box                  : avcC
```

* `MediaCodec` with `COLOR_STANDARD` being set to BT.709 explicitly (RED becomes ORANGE)

```
Color range                              : Limited
Color primaries                          : BT.709
Transfer characteristics                 : BT.709
Matrix coefficients                      : BT.709
mdhd_Duration                            : 4650
Codec configuration box                  : avcC

```

* `MediaCodec` with `COLOR_STANDARD` being set to BT.601 APL explicitly (same as preview)

```
Color range                              : Limited
Color primaries                          : BT.601 PAL
Transfer characteristics                 : BT.709
transfer_characteristics_Original        : BT.601
Matrix coefficients                      : BT.601
Codec configuration box                  : avcC
```

* `MediaCodec` with `COLOR_STANDARD` being set to BT.601 NTSC explicitly (same as preview)

```
Color range                              : Limited
Color primaries                          : BT.601 NTSC
Transfer characteristics                 : BT.709
transfer_characteristics_Original        : BT.601
Matrix coefficients                      : BT.601
Codec configuration box                  : avcC
```
