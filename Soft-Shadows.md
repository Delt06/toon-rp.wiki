## Setup

Soft Shadows can be enabled in the pipeline asset: `Shadows/VSM/Soft Shadows`.

> 📝 Note: Soft Shadows are only available when VSM Blur is turned off.

## Options

![Soft Shadows](https://github.com/Delt06/toon-rp/assets/32465621/f53b2e62-e42e-434e-9c71-892263965ccc)

### Quality

- `Low` - 4 samples per-pixel;
- `High` - 16 samples per-pixel. Allows `Early Bail`.

### Mode

- `Poisson` - samples are taken directly from a Poisson disk. High `Spread` can introduce banding.
- `Poisson Stratified` - each sample's disk value is picked at random. Requires strong anti-aliasing to mask noise.
- `Poisson Rotated` - samples from a Poisson disk are randomly rotated. Typically provides best results: no banding and less noise.

> 📝 Note: samples of Poisson disk are uniformly distributed and form a naturally looking pattern.

![image](https://github.com/Delt06/toon-rp/assets/32465621/cb31015f-06e2-49f8-a915-9b48b337ec97)

Example outputs of each mode ([Temporal AA](https://github.com/Delt06/toon-rp/wiki/Anti‐Aliasing#taa) is enabled to smooth out visual noise):

| Poisson | Poisson Stratified | Poisson Rotated |
|-|-|-|
| ![Poisson](https://github.com/Delt06/toon-rp/assets/32465621/f53b2e62-e42e-434e-9c71-892263965ccc) | ![Poisson Stratified](https://github.com/Delt06/toon-rp/assets/32465621/59825188-b1a8-4a9c-b471-17d3c2b7d00d) | ![Poisson Rotated](https://github.com/Delt06/toon-rp/assets/32465621/29a1885f-5cb7-4e35-b688-79e726411399) | 

### Early Bail

Early Bail is based on the assumption that the majority of pixels are either fully lit or shadowed.
It takes first 4 samples, and if all of them are either lit or shadowed, we assume that the rest will be the same, and skip the remaining samples.

> 📝 Note: it can introduce artifacts with high `Spread` values.

### Spread

Controls the penumbra size. Higher values yield softer shadows.

### Rotated Poisson Sampling Texture

Stores random values used in the `Poisson Rotated` mode. Default texture should be sufficient, but if there is a need to get another, one can be generated via the built-in utility under `Window/Toon RP/Rotated Poisson Sampling Texture Generator`.