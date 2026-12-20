# Using ai_sr to upscale video directly on GPU

This option in the latest ffmpeg allows us to upscale video using an Arc GPU directly in video memory using an AI Upscaler. When enabled this will take over options typically found in QSV settings and will be processed directly on the GPU itself and not via CPU.

1. How Super Resolution (XeSS-SR) Works
- Sub-Pixel Jittering: The game engine renders frames at a lower internal resolution (e.g., 1080p) while applying a slight sub-pixel camera offset ("jitter") to each consecutive frame so every pass captures slightly different spatial details.
- Per-Frame Engine Inputs: For every frame, the game feeds XeSS-SR three core buffers: the low-resolution color buffer, the depth buffer, and motion vectors (tracking how objects and the camera moved since the last frame).
- Motion Vector Dilation & Reprojection: The pipeline internally upsamples the motion vectors to the target high-resolution grid and uses the depth buffer to dilate edges. It then warps ("reprojects") previously rendered high-resolution frames to align with the current frame's perspective.
- AI Temporal Accumulation & Reconstruction: Rather than using fixed mathematical heuristics (like FSR 2/3) to blend past and current frames, a trained neural network evaluates the aligned history buffer against the new low-res frame—automatically rejecting ghosting artifacts, disocclusions, and aliasing while reconstructing fine detail at the target resolution (e.g., 4K).

2. Models & Software Implementations Involved
- Two-Tier Model Architecture (Dispatcher-Selected): At initialization, the XeSS-SR dispatcher detects the GPU and loads one of two distinct neural network backends:
  * XMX-Accelerated Model (Used by Arc B70): A deeper, higher-precision convolutional/recurrent autoencoder network trained specifically for Intel's dedicated matrix hardware, yielding superior edge stability and particle/foliage reconstruction.
  * DP4a Fallback Model: A lighter, quantized cross-vendor model using standard Shader Model 6.4 integer dot-product instructions for GPUs lacking XMX cores.
- Resolution-Specialized Weights: During pipeline initialization (xessD3D12Init / xessVKInit), XeSS-SR compiles layer specializations and uploads pre-trained network weights tailored to your exact target output resolution and quality preset (ranging from 1.0x Native AA up to Ultra Performance).
- Companion Models in the XeSS 2 / XeSS 3 Stack: On modern Arc GPUs, XeSS-SR frequently pairs with XeSS-FG (an optical-flow + AI frame interpolation network that generates intermediate frames) and XeLL (Xe Low Latency, which synchronizes simulation and render queues to offset inference delay).

3. How It Is Processed on the Intel Arc Pro B70 GPU
- Xe2 (Battlemage) Compute Layout: The Arc Pro B70 houses 32 Xe2-cores, each containing 8 2048-bit XMX (Xe Matrix eXtensions) AI engines (256 XMX engines total) alongside 8 512-bit vector engines.
- Systolic Array Execution: When the shader executes the XeSS-SR pass, matrix multiply-accumulate (MMA) operations are offloaded directly to the XMX systolic arrays using low-precision INT8 and FP16/BF16 data types. With up to 367 INT8 TOPS of peak throughput, the B70 executes the upscaling inference in a fraction of a millisecond—leaving the standard 512-bit vector engines free for traditional rasterization and ray tracing.
- Memory & Cache Efficiency: The Xe2 architecture features native SIMD16 execution and enlarged L1/L2 caches, allowing the neural network's intermediate feature maps and temporal history buffers to stay close to the compute units before writing out across the B70's 32 GB GDDR6 (608 GB/s, 256-bit) memory bus.
- Driver Note for Workstation vs. Gaming: Because the Arc Pro B70 is a workstation card, it ships with ISV-certified Pro drivers by default; enabling full day-0 gaming features and XeSS overrides typically involves switching to or layering Intel's consumer Arc driver stack.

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