- Modify `colr` box only to BT.709

`ffmpeg -y -i in.mp4 -map 0 -c copy -map_metadata 0 -bsf:v h264_metadata=colour_primaries=1:transfer_characteristics=1:matrix_coefficients=1 out.mp4
`

- Modify both `colr` box and VUI

`ffmpeg -i in.mp4 -color_primaries bt709 -color_trc bt709 -colorspace bt709 out.mp4`