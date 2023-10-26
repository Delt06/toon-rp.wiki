## Setup

To enable shadows:

- In the pipeline asset's `Shadows` section, set `Mode` to `Vsm`;
- Ensure the `Directional` toggle in `Shadows/VSM` is enabled;
- Ensure the main (directional) light on the scene is:
  - enabled;
  - `Mode` is set to `Realtime` or `Mixed`;
  - `Shadow Type` is any mode other than `No Shadows`.

> 📝 Note: this page describes the traditional approach for shadow maps. Toon RP also supports [Variance Shadow Maps](./Variance-Shadow-Maps-(VSM)) and [Blob Shadows](./Blob-Shadows).

## Common Parameters

### Shadow Ramp

Shadow receivers use a ramp separate from the [global](./Global-Ramp) when applying shadows.

`Threshold`, `Crisp Anti Aliased`, and `Smoothness` control the shadow ramp.

### Shadow Distance

Increasing `Max Distance` improves the general draw distance for shadows. However, the larger the distance, the less detailed shadows are.

`Distance Fade` controls how smooth should the shadows be cut off near the max distance.

### Pattern

A stylized pattern can be applied to shadows. The pattern is sampled using world space position. Tiling can be controlled via `Pattern Scale`.

Example with pattern ![Pattern Texture](https://github.com/Delt06/toon-rp/assets/32465621/8cf80aaf-02bb-4769-a215-567703fd2d30) and scale (1, 0, 1):

![Pattern Example](https://github.com/Delt06/toon-rp/assets/32465621/dd80e1b6-5b9d-460a-b5aa-5a1c100b2796)

