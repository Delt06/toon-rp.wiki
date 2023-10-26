## Setup

- In the project window, right click and select `Create/Toon RP/Post-Processing/Debug`.
- Go to your pipeline asset, make sure the post-processing is enabled, and add the newly created asset to the Post-Processing `Passes` list.

## Usage

> 📝 Note: Debug Pass only works in development builds and the Editor.

### Tiled Lighting

Visualizes the number of lights put in each tile after light culling.

- `Show Opaque`: displays the visible lights for opaque geometry as a green-red gradient. Green means fewer lights, red - more lights.
- `Show Transparent`: displays the visible lights for transparent geometry with blur color. The brighter the blur, the more lights a tile has.

![Tiled Lighting](https://github.com/Delt06/toon-rp/assets/32465621/2dd71f78-7591-4807-a6b8-d3a0bfbea75d)

### Depth

Shows the texture generated after the [Depth Pre-Pass](./Pre-Pass).

![Depth](https://github.com/Delt06/toon-rp/assets/32465621/b84249b2-6c31-4ae0-900c-5a3c9736b642)

### Normals

Shows the texture generated after the [Normals Pre-Pass](./Pre-Pass).

![Normals](https://github.com/Delt06/toon-rp/assets/32465621/c42717d2-db20-4835-9c21-cca4580c7230)

### Motion Vectors

Shows the texture generated after the [Motion Vectors Pre-Pass](./Pre-Pass).

![Motion Vectors](https://github.com/Delt06/toon-rp/assets/32465621/89f7187a-baf9-4beb-88b1-8502af3313fc)

