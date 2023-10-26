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

