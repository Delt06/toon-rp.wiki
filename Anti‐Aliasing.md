## MSAA

In the render pipeline asset's `Camera Renderer` section, select the desired MSAA option.

![image](https://github.com/Delt06/toon-rp/assets/32465621/93742b6e-0571-4365-a4f4-44de409eded9)


## FXAA

Requires [a post-processing stack](../Post‐Processing-Stack#setup).

`High Quality` option is slightly more expensive, but helps reducing even more aliasing artifacts.

![image](https://github.com/Delt06/toon-rp/assets/32465621/056d40bd-10b7-4ccb-aedf-5b5e4198650b)


## TAA

- In the project window, right click and select `Create/Toon RP/Post-Processing/Temporal AA`.
- In the pipeline asset, make sure the post-processing is enabled and add the newly created TAA asset to the post-processing list.

> TAA automatically enables `Depth` and `Motion Vectors` in `Pre-Pass Mode`.

Parameters:
- `Jitter Scale`: typical values are between 0 and 1. Higher values result in less aliasing, but more temporal instability (flickering, visible jittering, etc.).
- `Modulation Factor`: weight of the previous frame when combined with the current one. Higher values result in less aliasing and better temporal stability but more ghosting artifacts.

![image](https://github.com/Delt06/toon-rp/assets/32465621/1c63699f-3e0f-46b1-8ca1-db53e207d5f0)


