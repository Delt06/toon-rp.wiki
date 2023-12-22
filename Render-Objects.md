## Setup

In the project window, right click and select `Create/Toon RP/Extensions/Render Objects`.
Go to your pipeline asset and add the newly created asset to the Extensions list.

## Usage

`Render Objects` is used to create extra geometry passes with configurable render order, queue, layer mask, and light mode.

In addition, one can override the drawing material, depth-stencil state, and camera field of view. The latter, for example, can be used to render first person geometry, which typically has a field of view different from the main render passes.

Example:
- Camera FOV: 100;
- Pistol FOV: 45.

![Example](https://github.com/Delt06/toon-rp/assets/32465621/51b79997-e82b-420c-9175-bed9d3b3f4b8)

![Example Parameters](https://github.com/Delt06/toon-rp/assets/32465621/aa68d965-4409-4085-ac08-ebc7fb14e8fe)