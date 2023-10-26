## Setup

- In the project window, right click and select `Create/Toon RP/Extensions/Inverted Hull Outline`.
- Go to your pipeline asset and add the newly created asset to the `Extensions` list.

## Effect

![Inverted Hull Outline](https://github.com/Delt06/toon-rp/assets/32465621/fdd097ac-1b87-4170-a758-895ee3cf2a23)

Inverted hull outlines work by rendering the geometry a second time with geometry inflated along normals and front face culling. This is a very cheap effect suitable even for mobile devices.

A single asset of Inverted Hull Outline can render several passes with different parameters (color, thickness, layer mask, etc.).

The parameters of a pass are:

### Name

The name of the pass when displayed in Frame Debugger;

### Layer Mask

Outlines are rendered only for opaque objects. We can also specify a mask to limit the effect to particular objects only. For example, we can have layers like `NoOutline`, `RedOutline`, etc.

### Stencil Layer

Sometimes it is not desirable to have outlines inside the geometry. To prevent drawing them inside geometry, we can enable a certain `Stencil Layer` for the pass. We also have to set the same layer on the material used by geometry where we do not want inner outlines. 

When rendering geometry itself, it will set a certain bit in the stencil bitmask. As a result, outlines are going to check for that bit and skip drawing pixels when it is is.

![Stencil Layer on a Material](https://github.com/Delt06/toon-rp/assets/32465621/679513e7-f40b-45db-8a0b-425a69bdb25c)

![Outer Outlines Only](https://github.com/Delt06/toon-rp/assets/32465621/0b090672-ab12-4c65-a450-2eaed2bb9202)

### Fixed Screen Space Thickness

Because the outlines are rendered as any other geometry, their thickness is affected by perspective distortion. `Fixed Screen Space Thickness` helps preventing that.

| Fixed Screen Space Thickness Off | Fixed Screen Space Thickness On |
|-|-|
| ![Fixed Screen Space Thickness Off](https://github.com/Delt06/toon-rp/assets/32465621/bffc4a64-6837-418d-a687-0c662e52aac4) | ![Fixed Screen Space Thickness On](https://github.com/Delt06/toon-rp/assets/32465621/0256b239-5576-48a5-b7fc-7f7d32b137da)| 

### Noise Amplitude and Noise Frequency

For more stylization, we can add slight noise to the thickness of the outlines. Both amplitude and frequency need to be non-zero for this to work.

| Noise Off | Noise On |
|-|-|
|![Noise Off](https://github.com/Delt06/toon-rp/assets/32465621/d52ccfb6-ad00-4ec8-9d86-cecdf3c8a46c)|![Noise On](https://github.com/Delt06/toon-rp/assets/32465621/ea0daa03-d6f7-4db2-bffa-3353e7718434)|




