1. Interlaced video does not play smoothly at frame rate doubling on high refresh rate displays.

Reason: In order for the video renderer to output more frames than it receives, it is necessary to queue frames. Currently, MPC Video Renderer does not have such functionality.


2. Deinterlacing does not work correctly on some AMD graphics adapters.

Reason: Some AMD graphics adapters require Future Frames for the D3D11 video processor. Currently MPC Video Renderer does not support Future Frames.