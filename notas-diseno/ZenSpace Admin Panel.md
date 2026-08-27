---
tags: [zenspace, product-configurator, admin, admin-panel]
aliases: [ZenSpace Admin, Admin Panel]
---

# ZenSpace Admin Panel

## Purpose
Design the admin interface that lets the ZenSpace product team configure the 3D product configurator for end users.

The admin panel is built to be **versatile**, modular, and capable of adapting to various product categories to be **shipped as a SaaS product**.

**Core Premise:** The admin panel must support the configuration options that are most commonly required across modular 3D products, generalizing attributes into reusable configuration primitives.

---

## Core Modules

### 1. Products
Manage the products available for 3D configuration:
- Create / edit / remove products.
- Assign a 3D model (GLB / GLTF) to each product.
- Preview the 3D model interactively before creation.

### 2. 3D Model & Hierarchy (Outliner)
Manage the 3D scene graph and how its parts map to configurable attributes:
- **Load 3D models (GLB)** with local binary persistence via IndexedDB (`zenspace_3d_db`).
- **Inspect model components in a Blender-like hierarchy tree**.
- Map meshes and groups to customizable attributes (PBR materials, mutual exclusion groups, furniture).
- **High-impact 3D visual feedback:** `THREE.EdgesGeometry` glowing contours (`#00f0ff`), `THREE.BoxHelper` 3D bounds, universal emissive shaders, and floating viewport tags.

### 3. Dedicated Mutual Exclusion Groups (`type: 'exclusion'`)
Group alternative 3D meshes that cannot coexist simultaneously (e.g. `Logging_Screen` vs `Logging_ScreenV2` vs `None`):
- **Direct Mesh-to-Variant Binding:** Explicitly choose which 3D mesh is controlled by each option.
- **In-Editor 3D Testing (`👁️ View in 3D`):** Admin can test viewing any variant in the 3D scene with 1 click in the editor.
- **Automatic Scene-Wide Exclusion:** Selecting one variant hides all others in that group.
- **Storefront Radio Groups:** Rendered as clean radio cards with live upgrade pricing calculations.

### 4. Finishes & Textures (PBR Pipeline)
Manage surface options and physical materials:
- Define **material / finish** options.
- Edit PBR channels: **Albedo** (Color or Texture), **Roughness**, **Metalness**, **Normal Maps**, and **Alpha Opacity**.
- Quick 1-click **Material Presets Palette** (*Natural Oak, Stealth Black, Frosted Glass, Brushed Metal, Acoustic Felt, Pure White, Warm Clay, Cobalt Navy*).

### 5. Shared Furniture Library (Mobiliario)
- Place instanced furniture subcomponents (`Event_Sopha.glb`, `Event_Table.glb`, `Event_TV.glb`).
- Interactive sliders for **Pos X, Pos Z, Rot Y, and Scale**.
- **Mutually Exclusive Layouts:** Switching layouts clears previously instanced furniture and loads only the active configuration.

### 6. Dual Mode: Edit Mode vs. Storefront Live Preview
- **`✏️ Edit Mode`:** Full admin editing suite with Outliner, properties inspector, and 3D transform helpers.
- **`👁️ Preview Storefront`:** Deactivates Outliner and 3D helpers; renders the customer-facing configurator with live PBR swatches, radio hardware selectors, and real-time total price calculation.

### 7. Pricing Engine & JSON Manifest Export
- Additive price modifiers for premium hardware variants.
- Export standard JSON manifests conforming to `$schema: https://zenspace.io/schemas/configurator-v2.json`.

---

## Technical Specifications & Schemas
Refer to [`design_system_and_spec.md`](file:///C:/Users/David/.gemini/antigravity/brain/0a782f39-3679-4170-8864-62297b8a0356/design_system_and_spec.md) for the complete JSON schema and architectural models.