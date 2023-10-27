## Motivation

Because traditional rendering of additional lights in a forward renderer is quite expensive, the number of per-object lights is limited to 4.

To bypass that limitation and achieve highly performant rendering of scenes with hundreds of lights in view, Toon RP supports Tiled Lighting (i.e., Forward+).
In a nutshell, it splits the screen into small tiles (16x16 pixels in case of Toon RP) and find the lights potentially influencing each tile. 

This is done in compute shaders, therefore your target platforms must support them (see [the official documentation page](https://docs.unity3d.com/Manual/class-ComputeShader.html)) to verify support.

![Tiled Lighting](https://github.com/Delt06/toon-rp/assets/32465621/9d1c841e-74aa-4d3d-9d05-480b130ddc62)

## Setup

To enable Tiled Lighting in Toon RP:

- In the pipeline asset's `Camera Renderer` settings, ensure you have `Additional Lights` set to `Per Pixel`;
- Enable `Tiled Lighting`.

> 📝 Note: Tiled Lighting requires [Depth Pre-Pass](./Pre-Pass).

You can also configure the maximum number of lights that can be assigned to a tile: `Max Lights Per Tile`. Keep the number as low as possible to improve performance and video memory usage. However, reaching the limit in-game will introduce noticeable blocky artifacts.

![Tiled Lighting](https://github.com/Delt06/toon-rp/assets/32465621/db613a1d-78f5-4e9d-a7e5-27c843ae6409)

## Known Issues

- Tiled Lighting does not support orthographic cameras yet [[#125](https://github.com/Delt06/toon-rp/issues/125)].
- Having a [crisp anti-aliased global ramp](Global-Ramp#crisp-anti-aliased) may introduce artifacts.

## References

- [Forward vs Deferred vs Forward+ Rendering with DirectX 11](https://www.3dgep.com/forward-plus/)
