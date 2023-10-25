Blob shadows are very performant circular shadows, which are projected on the XZ plane.

Because of their perspective, a high-quality picture can be achieved with a very low resolution shadow map.

> 📝 Note: Blob Shadows support shadow ramp and pattern specified in the Toon RP pipeline asset.

[[Picture]]

## Setup

### 1. Enabling Blob Shadows

In the pipeline asset's `Shadows` section, find `Mode` and set it to `Blobs`.

### 2. Preparing Receivers

For shadow receivers' materials:

- Ensure they use `Toon RP/Default`, `Toon RP/Default (Lite)`, or a `Default` type graph shaders.
- Enable `Receive Blob Shadows`.

> ⚠️ Warning: an object should not cast and receive blob shadows at the same time as this would cause full self-shadowing.

### 3. Preparing Casters

Add `Blob Shadow Renderer` components to all shadow casting geometries and configure their radii.

### 4. Tweak Parameters

Tweak `Threshold`, `Smoothness`, `Mode`, and `Saturation` to achieve the desired look.

## Modes

Blob shadow modes define how blobs should blend with one another on intersection.

### Default

[[Picture]]

### Meta Balls

Shadows "merge" when getting close.

[[Picture]]
