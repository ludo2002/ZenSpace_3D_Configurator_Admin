---
tags: [zenspace, admin-panel, requirements, traceability]
aliases: [ZenSpace Requirements Coverage]
---

# ZenSpace Requirements Coverage Matrix

> Traceability mapping from business/functional requirements to prototype implementation.

| Requirement ID | Description | Component / Module | Implementation Status | Implementation Notes |
|---|---|---|---|---|
| **REQ-01** | Scene Hierarchy Outliner | Three.js Hierarchy Inspector | **Implemented** | Displays complete scene graph with collapsible groups, custom icons, and child counts. |
| **REQ-02** | High-Impact 3D Selection Feedback | Viewport Shader & Helpers | **Implemented** | Features `THREE.EdgesGeometry` contours (`#00f0ff`), `THREE.BoxHelper` bounds, intense emissive highlighting, and viewport floating badge. |
| **REQ-03** | IndexedDB 3D Binary Persistence | Storage Layer | **Implemented** | Database `zenspace_3d_db` persists uploaded `.glb` files across page refreshes. |
| **REQ-04** | PBR Finish & Preset Editor | Attribute Inspector | **Implemented** | Supports Albedo, Roughness, Metalness, Normal maps, Alpha, and 1-click material presets. |
| **REQ-05** | Visibility & Hardware Variants | Attribute Inspector | **Implemented** | Supports toggles, price surcharges, and state controls. |
| **REQ-06** | **Dedicated Mutual Exclusion Groups (`type: 'exclusion'`)** | Attribute Inspector & Storefront | **Implemented** | **Groups alternative 3D meshes (e.g. `Logging_Screen` vs `Logging_ScreenV2` vs `None`) with guaranteed mutual exclusion, in-editor 3D testing (`👁️ View in 3D`), and storefront radio grouping with price calculation.** |
| **REQ-07** | Furniture Instancing & Mutually Exclusive Layouts | Mobiliario Module | **Implemented** | Shared library instancing with Pos X/Z, Rot Y, Scale sliders, and automatic full-model cleanup when switching layouts. |
| **REQ-08** | Final View Attribute Ordering | Final View Editor | **Implemented** | Native HTML5 Drag & Drop (`⠿`) with drop target visual indicators. |
| **REQ-09** | Dual Mode (Edit vs. Preview Storefront) | App Shell & Viewport | **Implemented** | Instant toggle between Admin Mode and interactive End-User Storefront with real-time price calculator. |
| **REQ-10** | Canonical v2.1 JSON Export | Schema Generator | **Implemented** | Produces strict `$schema: https://zenspace.io/schemas/configurator-v2.json` payload. |