# ZenSpace 3D Configurator Admin Panel

> **Interactive Administrative Platform & 3D Configurator Engine for Modular Acoustic Pods & Booths.**

---

## 🌟 Overview

The **ZenSpace 3D Configurator Admin** is a lightweight, web-based administrative workstation and runtime configurator for modular architectural and industrial products. Product managers and 3D technical artists can import 3D models (`.glb`), map component hierarchies in an interactive Blender-style outliner, configure PBR material swatches, establish **Mutual Exclusion Hardware Variant Groups**, place shared furniture subcomponents, test the 3D customer experience in real-time, and export standard JSON manifests.

---

## ✨ Key Features

- **Blender-Style Scene Hierarchy (Outliner):** Inspect Three.js scene graphs with collapsible trees, custom component icons, and mesh counts.
- **High-Impact 3D Visual Feedback:** Real-time mesh contours (`THREE.EdgesGeometry`), 3D bounding boxes (`THREE.BoxHelper`), and electric blue emissive shaders.
- **Dedicated Mutual Exclusion Groups (`type: 'exclusion'`):** Define alternative 3D meshes (e.g. `Logging_Screen` vs `Logging_ScreenV2` vs `None`) with in-editor 3D testing (`👁️ View in 3D`) and storefront radio groups with live price calculations.
- **PBR Finish & Material Palette:** Configure Albedo, Roughness, Metalness, Normal maps, and Alpha Opacity, plus 1-click material presets (*Natural Oak, Stealth Black, Frosted Glass, Brushed Metal, Acoustic Felt, Pure White, Warm Clay, Cobalt Navy*).
- **Shared Furniture Library (Mobiliario):** Instance and position subcomponents (`Event_Sopha.glb`, `Event_Table.glb`, `Event_TV.glb`) with Pos X/Z, Rot Y, and Scale sliders, featuring layout-switching cleanup.
- **Dual Mode (Edit Mode vs. Storefront Live Preview):** Instant toggle between Admin Mode and customer storefront.
- **IndexedDB 3D Binary Persistence (`zenspace_3d_db`):** Uploaded `.glb` files are cached locally and survive browser reloads.
- **Canonical JSON Schema v2.1:** Exports complete configuration payloads conforming to `$schema: https://zenspace.io/schemas/configurator-v2.json`.

---

## 🚀 Getting Started

### Prerequisites
- Node.js (v16+) or Python 3

### Running the Local Development Server

Clone the repository and start the server:

```bash
# Using Node.js (Recommended)
cd prototipo
node serve.js

# Or using Python
python serve.py
```

Open your browser and navigate to:
```
http://localhost:8765
```

---

## 📁 Repository Structure

```
ZenSpace_3D_Configurator_Admin/
├── notas-diseno/                     # Architecture and requirements documentation
│   ├── ZenSpace Admin Panel.md       # Core admin panel architecture
│   ├── ZenSpace Requirements Coverage.md # Requirement traceability matrix
│   ├── ZenSpace Customization.md     # Customization principles
│   └── ZenSpace_EventPods_Notes_2026-08-19.md
├── opciones-configurador/            # Option catalogs & variable specs
│   ├── Zenspace Opciones Editables.md # Defined options by collection
│   ├── Zenspace Progreso e Instrucciones.md # Milestone progress log
│   └── Zenspace Variables Configurador.md
├── prototipo/                        # Single-Page Web & Three.js Application
│   ├── index.html                    # Complete application UI & Three.js engine
│   ├── serve.js                      # Node.js HTTP server (no-store headers)
│   ├── serve.py                      # Python HTTP server
│   ├── PROGRESS.md                   # Prototype engineering log
│   ├── Event.glb                     # Demo Event Pod 3D model
│   ├── Event_Sopha.glb               # Instanced Sofa model
│   ├── Event_Table.glb               # Instanced Table model
│   └── Event_TV.glb                  # Instanced TV model
└── README.md                         # Project documentation
```

---

## 📄 License
Internal proprietary documentation and prototype for ZenSpace.
