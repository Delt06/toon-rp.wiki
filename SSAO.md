## Setup

- In the project window, right click and select `Create/Toon RP/Extensions/SSAO`.
- Go to your pipeline asset and add the newly created asset to the `Extensions` list.

> 📝 Note: `SSAO` requires [Depth Normals Pre-Pass]((./Pre-Pass)).

## Effect

![SSAO](https://github.com/Delt06/toon-rp/assets/32465621/dc03df40-093a-4e9f-9b77-abbb79692ca5)

SSAO (Screen-Space Ambient Occlusion) simulates light not being able to pass into highly occluded areas of geometry.

Parameters:

- `Radius`: high radius makes the effect cover more area around geometry intersections, but decreases general accuracy.
- `Power`: intensity of the effect.
- `Kernel Size`: the number of rays shot per-pixel. Higher values improve accuracy but greatly reduce performance.
- `Resolution Factor`: internal SSAO texture's resolution in relation with the rendering resolution. Not recommended to have it as 1 (native resolution).
- `Threshold`, `Smoothness`: parameters of the ramp applied to the result.
- `Pattern`: pattern texture applied on top of the result that allows making more stylized lighting.
  - Example pattern texture: ![Pattern Texture](https://github.com/Delt06/toon-rp/assets/32465621/3fe2c105-8e3e-4863-a086-75ccf8546dc5)
- `Pattern Scale`: UV used to sample the pattern is based on world-space position of a given pixel. Scale allows controlling the tiling of the pattern per-axis.

> 💡 Tip: when using a pattern texture, the resolution and kernel size can be decreased since the pattern masks many noise/aliasing patterns.

| SSAO Off | SSAO On | SSAO On + Pattern |
|-|-|-|
|![SSAO Off](https://github.com/Delt06/toon-rp/assets/32465621/cddf9c40-44fa-4058-9123-7bc810878c6b)|![SSAO On](https://github.com/Delt06/toon-rp/assets/32465621/715a7294-1638-4592-ab81-e96ce45b8203)|![SSAO On + Pattern](https://github.com/Delt06/toon-rp/assets/32465621/dc03df40-093a-4e9f-9b77-abbb79692ca5)|

## References

- [LearnOpenGL - SSAO](https://learnopengl.com/Advanced-Lighting/SSAO)
