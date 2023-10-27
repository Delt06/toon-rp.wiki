## Global Ramp Modes

Toon RP allows controlling lighting ramp (smoothness and threshold) globally for all materials.

To specify a custom ramp per-material, use the `Override Ramp` material option.

`Threshold` controls where the shadow should begin, `Smoothness` - how smooth should it be.
Separate sets of the parameters are available for diffuse, specular, and rim lighting.

The following global ramp modes are available:
- [Default](#default)
- [Crisp Anti-Aliased](#crisp-anti-aliased)
- [Texture](#texture)

### Default

![Default Ramp](https://github.com/Delt06/toon-rp/assets/32465621/006d78f2-c6da-44fa-87a4-7e2e3be3dc77)

### Crisp Anti-Aliased

Makes the shadow crisp as with zero `Smoothness`, but prevents aliasing artifacts.

![Crisp Anti-Aliased Ramp](https://github.com/Delt06/toon-rp/assets/32465621/4313ddfc-a544-4f83-a31d-0a856193e163)

### Texture

Specifies the ramp as a greyscale texture, which allows to specify various number steps, varying smoothness, etc.

In addition, one can make it vary along the vertical axis. By default, UV is used to compute the vertical position along the ramp, but the source can be arbitrary in a [Shader Graph](./Shader-Graph).

> 📝 Note: `Texture` mode also affects specular and rim lighting. Specular and rim ramp parameters (`Threshold` and `Smoothness`) serve as way to control the ramp for specular and rim separately and more precisely.

Example:

![HandDrawnRamp](https://github.com/Delt06/toon-rp/assets/32465621/af7d9617-13d7-4b68-a020-a110bc24e22f)

![Ramp Texture](https://github.com/Delt06/toon-rp/assets/32465621/b180659a-da28-4c87-a374-375439725c5a)

## Ramp Generation Utility

To simplify ramp texture creation, Toon RP comes with a utility to generate basic ramp textures. It is located in `Window/Toon RP/Ramp Generation Utility`.

Ramps are defined via the default Unity gradient editor. 

> 💡 Tip: crisp ramps are easier to construct using the `Fixed` gradient mode (as upposed to `Blend`).

![Ramp Generation Utility](https://github.com/Delt06/toon-rp/assets/32465621/ead8089b-5b27-4447-a846-7d4561d8413c)

## References

- [Ronja's tutorials - Partial Derivatives (fwidth)](https://www.ronja-tutorials.com/post/046-fwidth/)
