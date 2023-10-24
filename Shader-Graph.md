The following graph types are implemented at the moment:
- [Default](#default)
- [Unlit](#unlit)
- [Particles (Unlit)](#particles-unlit)

### Common Properties

Fragment outputs:
- `Albedo` - Color
- `Emission` - HDR Color
- `Alpha` - Float
- `Alpha Clip Threshold` - Float

Graph settings:
- `Surface Type` - `Opaque`/`Transparent`
- `Blending Mode` - `Alpha`/`Premultiply`/`Additive`/`Multiply`
- `Render Face` - `Back`/`Front`/`Both`
- `Depth Write` - `Auto`/`Force Enabled`/`Force Disabled`
- `Depth Test`
- `Alpha Clipping`
- `Control Outlines Stencil Layer` - enables `Outlines Stencil Layer` in material inspector, used to prevent inner outlines (applicable to [Inverted Hull Outlines](https://github.com/Delt06/toon-rp/wiki/Inverted-Hull-Outlines))
- `Fog`
- `Cast Shadows`

### Default

### Unlit

### Particles (Unlit)

## Known Issues

Unsupported nodes:
- `Scene Color`: [#136](https://github.com/Delt06/toon-rp/issues/136)



