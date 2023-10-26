## Modes

Screen-Space Outline can work in two modes:

- `Default`: as a post-processing pass;
- `After Opaque`: when it is drawn on top of the camera render target after rendering opaque geometries. This mode uses hardware blending, thus it draws directly to the render target.

> 📝 Note: Screen-Space Outlines do not apply any blur or anti-aliasing on their own. An anti-aliasing effect like [FXAA](https://github.com/Delt06/toon-rp/wiki/Anti‐Aliasing#fxaa) can help smoothing them out.

## Setup

### Default

- In the project window, right click and select `Create/Toon RP/Post-Processing/Screen-Space Outline`.
- Go to your pipeline asset, make sure the post-processing is enabled, and add the newly created asset to the Post-Processing `Passes` list.

### After Opaque

- In the project window, right click and select `Create/Toon RP/Extensions/Screen-Space Outline (After Opaque)`.
- Go to your pipeline asset and add the newly created asset to the `Extensions` list.

## Effect

![Screen-Space Outline](https://github.com/Delt06/toon-rp/assets/32465621/ae4ea40c-04cc-4cc3-b062-5fe5f2547802)

### Filters

The outlines are applied using an edge detection algorithm. Edges can be detected based on scene color, depth, and normals. Multiple filters can be enabled at the same time.

#### Color

> 📝 Note: `After Opaque` mode does not support the `Color Filter`.

![Color Filter](https://github.com/Delt06/toon-rp/assets/32465621/49a8728d-df03-44fe-b670-19f1c109f551)

#### Depth

> 📝 Note: `Depth Filter` requires [Depth Pre-Pass]((./Pre-Pass)).

![Depth Filter](https://github.com/Delt06/toon-rp/assets/32465621/1e83fecf-329f-40b6-9de5-206986af2c96)

#### Normals

> 📝 Note: `Normals Filter` requires [Depth Normals Pre-Pass]((./Pre-Pass)).

![Normals Filter](https://github.com/Delt06/toon-rp/assets/32465621/c871ee2b-51a5-468d-bfe6-b3326ac17e43)

#### All Filters Combined

![All Filters Combined](https://github.com/Delt06/toon-rp/assets/32465621/ae4ea40c-04cc-4cc3-b062-5fe5f2547802)

### Other Properties

- `Color`: color of the outlines (HDR). Transparency of outlines can be set via the alpha channel.
- `Use Fog`: if enabled, applies fog from the scene settings to the outlines;
- `Max Distance`: the outlines fade distance;
- `Distance Fade`: smoothness of the distance fade.
