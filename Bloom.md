## Setup

- In the project window, right click and select `Create/Toon RP/Post-Processing/Bloom`.
- Go to your pipeline asset, make sure the post-processing is enabled, and add the newly created asset to the Post-Processing `Passes` list.

## Effect

![Bloom](https://github.com/Delt06/toon-rp/assets/32465621/80afe14b-1636-4f57-88e5-02c0ac3268ca)

Bloom detects bright areas of a picture and blurs their edges.

Parameters:

- `Intensity`: controls the overall power of the effect;
- `Threshold`: a minimum luminance for bloom to apply;
- `Threshold Knee`: smoothness of the bloom threshold;
- `Max Iterations`: bloom performs blurring in several steps, each of them halves the resolution. Reducing it to a low value like 4 improves performance but can also cause flickering artifacts.
- `Resolution Factor`: reduces the resolution used for the overall effect;
- `Downsample Limit`: minimum texture size for blur steps;
- `Bicubic Upsampling`: a higher quality mode for bloom upsampling;
- `Pattern`: applies a stylized (dotted) pattern to the bloom result.

| Bloom Off | Bloom On | Bloom On + Pattern |
|-|-|-|
| ![Bloom Off](https://github.com/Delt06/toon-rp/assets/32465621/32362b21-0177-4187-94c0-61b4cd70530e) | ![Bloom On](https://github.com/Delt06/toon-rp/assets/32465621/9e5f4927-d7a0-47f5-b491-7415a887e5e4) | ![Bloom On + Pattern](https://github.com/Delt06/toon-rp/assets/32465621/80afe14b-1636-4f57-88e5-02c0ac3268ca) | 

