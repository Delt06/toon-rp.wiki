## Global Ramp Modes

Toon RP allows controlling lighting ramp (smoothness and threshold) globally for all materials.

There is a possibility for to specify custom ramps per-material with the `Override Ramp` material option.

- [Default](#default)
- [Crisp Anti-Aliased](#crisp-anti-aliased)
- [Texture](#texture)

### Default

`Threshold` controls where the shadow should begin, `Smoothness` - how smooth should it be.

[picture]

### Crisp Anti-Aliased

Makes the shadow crisp as with zero `Smoothness`, but prevents aliasing artifacts.

[picture]

### Texture

Specifies the ramp as a greyscale texture, which allows to specify various number steps, varying smoothness, etc.

In addition, one can make it vary along the vertical axis. By default, UV is used compute the vertical position along the ramp, but the source can be arbitrary in a [Shader Graph](./Shader-Graph).

[ramp picture]


[picture]