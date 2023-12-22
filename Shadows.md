## Setup

To enable shadows:

- In the pipeline asset's `Shadows` section, set `Mode` to `Shadow Mapping`;
- Ensure the `Directional` toggle in `Shadows/Shadow Maps` is enabled;
- Ensure the main (directional) light on the scene is:
  - enabled;
  - `Mode` is set to `Realtime` or `Mixed`;
  - `Shadow Type` is any mode other than `No Shadows`.

> 📝 Note: this page describes the traditional approach for shadow maps. Toon RP also supports [Variance Shadow Maps](./Variance-Shadow-Maps-(VSM)) and [Blob Shadows](./Blob-Shadows).

## Common Parameters

> 📝 Note: a smooth penumbra can be achieved via either [Soft Shadows](./Soft-Shadows) or [Variance Shadow Maps](./Variance-Shadow-Maps-(VSM)).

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

## Directional Shadows

### Cascades

Cascaded shadow maps work by splitting the view into several sections, and rendering shadows separately for each of them. While a bit costly, this allows having different pixel densities per-cascade. This means more resolution for closer objects, less for farther ones.

![CSM Shadow Quality](https://github.com/Delt06/toon-rp/assets/32465621/22ed28d6-26ca-4a37-9129-747481453933)

> Picture taken from [learn.microsoft.com](https://learn.microsoft.com/en-us/windows/win32/dxtecharts/cascaded-shadow-maps).

The maximum number of cascades is 4. The beginning of each cascade relative to the camera can be controlled via `Cascade Ratio 1`, `Cascade Ratio 2`, and `Cascade Ratio 3` respectively.

### Bias

Shadow acne is a very common problem associated with shadow mapping.

A solution is to increase `Depth` and `Slope` biases. However, if set too high, they can cause so-called Peter Panning (a shadow disconnected from the object casting it).

| No Bias | Right Amount of Depth and Slope Bias | Too High Bias |
|-|-|-|
|![Acne](https://github.com/Delt06/toon-rp/assets/32465621/fb28c093-988f-48f3-8cef-e3c820f22374)|![No Acne](https://github.com/Delt06/toon-rp/assets/32465621/ffe54ba0-d242-4a69-bed8-6c75b71da4b7)|![Peter Panning](https://github.com/Delt06/toon-rp/assets/32465621/27a61b82-e683-4788-addf-f0bcba301e31)|

Another solution is to work around `Normal Bias`. It offsets the shadow mesh along the geometry normals. Sometimes, however, it causes shadows to be too narrow. Not only it causes incorrect visuals, it can also make the light "bleed" - pass where it shouldn't.

In Toon RP, `Normal Bias` can be both positive and negative. Positive values "inflate" the geometry, while negative ones "deflate" it.

| No Bias | Right Amount of Normal Bias | Too High Bias |
|-|-|-|
|![Acne](https://github.com/Delt06/toon-rp/assets/32465621/fb28c093-988f-48f3-8cef-e3c820f22374)|![No Acne](https://github.com/Delt06/toon-rp/assets/32465621/519df2e5-3438-4469-9bf6-9aea15e963c3)|![Light Bleeding](https://github.com/Delt06/toon-rp/assets/32465621/8fe03589-1975-4356-85d6-50535fe755bd)|







