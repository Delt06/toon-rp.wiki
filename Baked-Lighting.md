Toon RP supports built-in Unity baked lighting. There are, however, some pitfalls:

- Baked lighting provides a realistic look, which might not look consistent with the rest of realtime stylized lighting.
- `Subtractive` mixed lighting mode requires significant tweaking of materials' shadow color and `Realtime Shadow Color` in the lighting window to produce correct results.
    - `Shadow Mask` is recommended instead.