**Use `ffmpeg` to modify `colour_description` in `vui_parameters` to `BT.709`**

* H.264

`ffmpeg -y -i in.mp4 -map 0 -c copy -map_metadata 0 -bsf:v h264_metadata=colour_primaries=1:transfer_characteristics=1:matrix_coefficients=1 out.mp4
`

* H.265

`ffmpeg -y -i in.mp4 -map 0 -c copy -map_metadata 0 -bsf:v hevc_metadata=colour_primaries=1:transfer_characteristics=1:matrix_coefficients=1 out.mp4
`

**Use `mediainfo` to find the position of `colr` box in the mp4 file**

`mediainfo out2.mp4 --Details=1 | grep -iE -15 "colr|vui"`

**Use `ghex` to modify `colr` box in the mp4 file**

Note: every index occupied `2` bytes

**ISO definitions**

https://developer.apple.com/library/archive/documentation/QuickTime/QTFF/QTFFChap3/qtff3.html#//apple_ref/doc/uid/TP40000939-CH205-125526

| colour_description | colour_primaries | transfer_characteristics | matrix_coefficients |
| --- | --- | --- | --- |
| `BT.601 PAL (625-line)` | `5` | `6` | `6` |
| `BT.601 NTSC (525-line)` | `6` | `6` | `6` |
| `BT.709` | `1` | `1` | `1` |

***

* `NTSC = SMPTE 170M = BT 601 525`

* `PAL = BT 470 BG = BT 601 625`

See https://video.stackexchange.com/questions/16840/ffmpeg-explicitly-tag-h-264-as-bt-601-rather-than-leaving-unspecified