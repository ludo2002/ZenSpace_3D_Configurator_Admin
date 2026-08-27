---
tags: [zenspace, admin-panel, progress, prototype]
aliases: [ZenSpace Prototype Progress]
---

# ZenSpace Admin Panel — Progress Log (Prototype)

> Functional prototype change log. Last updated: 2026-08-26.  
> Reference: [[ZenSpace Admin Panel]] · [[ZenSpace Requirements Coverage]] · `design_system_and_spec.md`.

## Asset Locations & Running the App
- **Prototype App:** `prototipo/index.html` (Self-contained HTML + Three.js application).
- **3D Assets:** `prototipo/Event.glb` (pod), `Event_Sopha.glb`, `Event_Table.glb`, `Event_TV.glb` (shared furniture library).
- **HTTP Server:** `prototipo/serve.js` (Node.js) / `prototipo/serve.py` — sends `no-store` headers.
- **Access URL:** `http://localhost:8765`.

## Implemented Features

### 1. Dedicated Mutual Exclusion Groups (`type: 'exclusion'`) ✅
- **Direct Mesh-to-Variant Binding:** Explicitly group alternative 3D meshes (e.g. `Logging_Screen` vs `Logging_ScreenV2` vs `None`) into a single mutually exclusive group.
- **In-Editor 3D Testing (`👁️ View in 3D`):** Admin can click the test button on any variant inside the editor to immediately toggle and verify the 3D visibility in the viewport.
- **Automatic Scene-Wide Exclusion:** Activating any option inside an exclusion group hides **all** other meshes belonging to that group across the Three.js scene hierarchy.
- **Storefront Radio Integration:** Renders cleanly as radio buttons in the customer preview with live upgrade pricing calculation.

### 2. Mutually Exclusive Furniture Sets (Mobiliario) ✅
- Switching furniture configurations in Storefront Preview cleans up previous furniture instances across the pod and instances only the selected layout.

### 3. Dual Mode: Edit Mode vs. Storefront Live Preview Mode ✅
- Seamless toggle between Admin Inspection Mode and interactive End-User Storefront.

### 4. High-Impact Visual Selection Feedback ✅
- `THREE.EdgesGeometry` contour lines (`#00f0ff`), `THREE.BoxHelper` 3D bounding boxes, intense emissive shader highlights, and floating viewport indicator.

### 5. IndexedDB 3D Model Persistence ✅
- Uploaded GLB/GLTF binary buffers are stored in **IndexedDB (`zenspace_3d_db`)** and rehydrated across browser reloads.

### 6. Canonical v2 JSON Manifest Export ✅
- Exports complete configuration schema complying with `$schema: https://zenspace.io/schemas/configurator-v2.json`.