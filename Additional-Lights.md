Apart from the main light, Toon RP supports additional (point) lights.

## Setup

In the Toon RP pipeline asset's `Camera Renderer` section, find `Additional Lights` and set it to either `Per Pixel` or `Per Vertex`.

> 📝 Note: this page describes the traditional approach for additional lights. Toon RP also provides an option of [Fake Additional Lights](./Fake-Additional-Lights).

> ⚠️ Warning: additional lights have a limit of 4 lights per object.

## Modes

### Per Pixel

Calculated in the pixel shader using the same diffuse ramp as the main light (global or overridden).

![Per Pixel](https://github.com/Delt06/toon-rp/assets/32465621/28d87fba-7d24-420f-a59d-2284db3c99d7)

### Per Vertex

Calculated in the vertex shader and passed to the pixel shader as an varying (interpolated) value. It uses a basic Lambertian lighting model.

The accuracy of this method is highly dependent on the polygon density of rendered geometry and is, generally, much lower than in `Per Pixel`. However, this makes `Per Vertex` significantly more performant.

![Per Vertex](https://github.com/Delt06/toon-rp/assets/32465621/58a18ca2-e443-4f60-b8cd-928720e9cc01)

## Limitations

- Only points lights are supported.
- Additional lights do not support shadows.
