---
tags: [zenspace, configurator, progress, instructions]
aliases: [ZenSpace Configurator Progress, ZenSpace Instructions]
---

# ZenSpace 3D Configurator — Working Progress & Instructions

> Last updated: 2026-08-26 (Phase 2 Prototype Implementation)

## Context
We are defining **what the end customer can customize in the ZenSpace 3D configurator**, collection by collection. The objective is to produce the **options manifest** provided to developers (target nodes per model, attribute types, and editable PBR channels). The source was the 3D tasks Google Sheet (5 collections, 29 models).

## Progress Overview

### 1. ✅ Model List by Collection
| Collection | Models |
| :--- | :--- |
| **Special Models** | Event Pod, ADA Pod, 6-Seater Pod |
| **Element** | Solo, Meet, Meet & Huddle, Huddle, Series |
| **Aura** | Solo, Focus, Meet, Huddle, Gather, Series |
| **Atom** | S, SL, M, ML, XL, Series |
| **Arc** | Solo/Dual/Quad × (Glass, Half Glass, Solid), Series |

### 2. ✅ Defined Configurable Options by Collection (See `Zenspace Opciones Editables.md`)
Summary:
- **Aura** ✅: Exterior/interior finish, carpet floor, sofa upholstery, table surfaces
- **Element** ✅: Exterior/interior finish, carpet floor, sofa upholstery, table surfaces
- **Atom** ✅: Exterior/interior finish, carpet floor
- **Arc** ✅: Exterior/interior finish, carpet floor
- **Event (Event Pod)** ✅: Mutual Exclusion Login Screen Variants (`Logging_Screen` vs `Logging_ScreenV2`), frosted glass, exterior custom branding
- **ADA Pod** ❌ Non-customizable
- **6-Seater Pod** ❌ Non-customizable

### 3. ✅ Prototype Implementation (`prototipo/index.html`)
- **Dedicated Mutual Exclusion Groups (`type: 'exclusion'`):** Full support for mutually exclusive hardware components (e.g. standard screen vs large display v2) with in-editor 3D testing (`👁️ View in 3D`) and storefront radio groups.
- **Mobiliario Module:** Full support for multi-configuration furniture layouts with complete automatic clearing when switching between layouts.
- **Dual Mode (Edit vs. Preview Storefront):** Instant toggle between Admin Mode and customer storefront.
- **IndexedDB Persistence (`zenspace_3d_db`):** 3D `.glb` binary caching across browser sessions.
- **High-Impact 3D Selection Feedback:** `EdgesGeometry` wireframe contours, `BoxHelper` bounding box, and emissive highlights.
- **HTML5 Drag & Drop Ordering:** Reorder configurator options with live drop indicators.

---

## File Directory Map
- **`design_system_and_spec.md`** — Technical Architecture & Design System Specification (Artifact).
- **`Zenspace Opciones Editables.md`** — Source of truth for editable options by pod collection.
- **`Zenspace Progreso e Instrucciones.md`** — Working progress and context notes.
- **`prototipo/`** — Standalone prototype application running on Three.js (`http://localhost:8765`).