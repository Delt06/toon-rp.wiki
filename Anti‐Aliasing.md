## MSAA

In the render pipeline asset's `Camera Renderer` section, select the desired MSAA option.

![MSAA](https://github.com/Delt06/toon-rp/assets/32465621/93742b6e-0571-4365-a4f4-44de409eded9)


## FXAA

Requires [a post-processing stack](../Post‐Processing-Stack#setup).

`High Quality` option is slightly more expensive, but helps reducing even more aliasing artifacts.

![FXAA](https://github.com/Delt06/toon-rp/assets/32465621/056d40bd-10b7-4ccb-aedf-5b5e4198650b)

## TAA

- In the project window, right click and select `Create/Toon RP/Post-Processing/Temporal AA`.
- In the pipeline asset, make sure the post-processing is enabled and add the newly created TAA asset to the post-processing list.

> 📝 Note: TAA requires Motion Vectors Pre-Pass.

Parameters:
- `Jitter Scale`: typical values are between 0 and 1. Higher values result in less aliasing, but more temporal instability (flickering, visible jittering, etc.).
- `Modulation Factor`: weight of the previous frame when combined with the current one. Higher values result in less aliasing and better temporal stability but more ghosting artifacts.

![TAA](https://github.com/Delt06/toon-rp/assets/32465621/1c63699f-3e0f-46b1-8ca1-db53e207d5f0)

## References

- [Geeks 3D - Fast Approximate Anti-Aliasing (FXAA) Demo](https://www.geeks3d.com/20110405/fxaa-fast-approximate-anti-aliasing-demo-glsl-opengl-test-radeon-geforce/3/)
- [Sugu Lee - Temporal Anti-Aliasing(TAA) Tutorial](https://sugulee.wordpress.com/2021/06/21/temporal-anti-aliasingtaa-tutorial/)
