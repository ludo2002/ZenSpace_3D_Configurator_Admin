---
tags: [zenspace, customization, textures, uv, engraving]
aliases: [ZenSpace Customization, Custom Textures, Engraving]
---

# ZenSpace — Customization (Textures & Engraving)

> Note: This specific customization functionality applies exclusively to **one product (Event Pod)**.  
> It is maintained here for future integration into the main configurator engine.

## Architectural Context
Only the Event Pod requires custom client artwork / decals. The technique depends directly on the surface geometry and UV unwrap:
it projects custom sponsor logos and branding directly onto the **model UVs**, which differentiates it from standard global material swaps.

## Technical Approaches
- **Direct UV Texture Projection:** Utilize the model's dedicated UV mapping layer to render uploaded client brand graphics.
- **Three.js Decal Geometry:** Project dynamically positioned decal textures onto the outer shell for custom engraving and sponsor badging.

## Related Documents
- Main Spec: [[ZenSpace Admin Panel]]
- Coverage Matrix: [[ZenSpace Requirements Coverage]]
