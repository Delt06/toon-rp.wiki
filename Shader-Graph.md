##

The following graph types are implemented at the moment:
- [Default](#default)
- [Unlit](#unlit)
- [Particles (Unlit)](#particles-unlit)

## How to Create

To create a shader graph, right click in the `Project` window, select `Create/Shader Graph/Toon RP` and choose the required graph type.

## Graph Settings and Properties

### Shared

This subsection lists properties used in all shader graph types provided by Toon RP.

Graph settings:
- `Surface Type` - `Opaque`/`Transparent`
- `Blending Mode` - `Alpha`/`Premultiply`/`Additive`/`Multiply`
- `Render Face` - `Back`/`Front`/`Both`
- `Depth Write` - `Auto`/`Force Enabled`/`Force Disabled`
- `Depth Test`
- `Alpha Clipping`
- `Control Outlines Stencil Layer` - enables `Outlines Stencil Layer` in material inspector, used to prevent inner outlines (applicable to [Inverted Hull Outlines](https://github.com/Delt06/toon-rp/wiki/Inverted-Hull-Outlines))
- `Fog`
- `Cast Shadows`

Fragment outputs:
- `Albedo` - Color
- `Emission` - HDR Color
- `Alpha` - Float
- `Alpha Clip Threshold` - Float

Built-in material properties:
- `Outlines Stencil Layer`

### Default

A graph with the full lighting model, similar to what is offered in `Toon RP/Default`.

Graph settings:
- `Receive Shadows`
- `Override Ramp` - enables control over threshold and smoothness in the fragment shader (for diffuse, specular, and rim separately)
- `Specular` - enables specular lighting
- `Rim` - enables rim (fresnel) lighting
- `Environment Lighting`
- `Fragment Normal Space` - `Tangent`/`Object`/`World` - changes the space of the `Normal` input in the fragment stage

Fragment outputs:
- `Shadow Color` - RGB for shadow color, A for shadow opacity
- `Override Ramp Threshold`, `Override Ramp Smoothness` - threshold and smoothness for the overriden ramp. Specular and rim have their own outputs, which are only visible if the corresponding options are enabled in the `Graph Settings`.
- `Emission Shadow Blend` - controls how emisison should attenuate in shadow (1 - full emission, 0 - no emission).

Built-in material properties:
- `Receive Blob Shadows`

### Unlit

A basic unlit shader similar to `Toon RP/Unlit`.

### Particles (Unlit)

A shader for particles similar to `Toon RP/Particles/Unlit`.

Graph settings:
- `Soft Particles` - enables smooth fade when close to opaque geometry. **Requires Depth pre-pass.**. Activates the `Soft Particles Distance` and `Soft Particles Range` outputs.

Fragment outputs:
- `Soft Particles Distance` - how close to opaque geometry the fade should start
- `Soft Particles Range` - the smoothness of the soft particles fade

## Known Issues

Unsupported nodes:
- `Scene Color`: [#136](https://github.com/Delt06/toon-rp/issues/136)



