# Using ai_sr to upscale video directly on GPU

This option in the latest ffmpeg allows us to upscale video using an Arc GPU directly in video memory using an AI Upscaler. When enabled this will take over options typically found in QSV settings and will be processed directly on the GPU itself and not via CPU.

Currently in Dec 2026 ai_sr only works in windows due to a lack of driver support in linux.

## Command Example

```bash
ffmpeg -hide_banner -hwaccel qsv -hwaccel_output_format qsv -i inputvideo.mp4 -vf "vpp_qsv=w=3840:h=2160:format=nv12:ai_sr=1" -c:v hevc_qsv -global_quality 14 -c:a copy outputvideo.mp4
```

- `-hide_banner`
    - Dont display the ffmpeg banner in output
- `-hwaccel qsv -hwaccel_output_format qsv`
    - Use Quick Sync Video capable hardware device, Arc GPU etc...
- `-i inputvideo.mp4`
    - Input file argument, the file we want to upscale
- `-vf "vpp_qsv=w=3840:h=2160:format=nv12:ai_sr=1"` 
    - `-vf "~~~"`
        - Video filter and settings
        - `vpp_qsv=w=3840:h=2160`
            - Quick Sync Video Post Processing settings, in this case upscale to 4k
        - `format=nv12`
            - Pixel output format, 8-bit 4:2:0 chroma-subsampled YUV
        - `ai_sr=1`
            - Intel OneVPL AI Super Resolution Upscale enabled
- `-c:v hevc_qsv`
    - Tells ffmpeg the codec will be video and which specific codec to use
- `-global_quality 14`
    - This is the quality level, the lower the number the higher the output filesize and quality
        - 1 is the best and 51 is the worst quality
- `-c:a copy`
    - This is the ffmpeg audio codec, in this case we are clone the same audio between the input and output file
- `outputvideo.mp4`
    - The output filename

# 720p Upscale Test to 4K

Test video: <a href="https://test-videos.co.uk/bigbuckbunny/mp4-h264">https://test-videos.co.uk/bigbuckbunny/mp4-h264</a>

720p 30MB video File: Big_Buck_Bunny_720_10s_30MB.mp4

Command:

```bash
ffmpeg -hide_banner -hwaccel qsv -hwaccel_output_format qsv -i Big_Buck_Bunny_720_10s_30MB.mp4 -vf "vpp_qsv=w=3840:h=2160:format=nv12:ai_sr=1" -c:v hevc_qsv -global_quality 14 -c:a copy Big_Buck_Bunny_4k_ai_sr.mp4
```

10 second clip took 2.69 seconds to convert to 4k with an Arc B70 32GB

```bash
frame=  300 fps=111 q=-0.0 Lsize=   72806KiB time=00:00:09.86 bitrate=60448.7kbits/s speed=3.66x elapsed=0:00:02.69
```

500% zoomed in comparison between high quality 720p and the 4K upscale with ffmpeg and ai_sr:

<img src="comp.png">

This is not worlds better but it is much sharper when upscaled and is not relying on just a 2 dimension scale-up algorithm. 

# 360p Upscale Test to 4K

500% zoomed in comparison between high quality 360p and the 4K upscale with ffmpeg and ai_sr:

<img src="360to4k.png">