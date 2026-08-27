# ZenSpace & Event Pods - Session Notes (August 19, 2026)

## Overview
Session focused on modular sub-object separation for furniture (sofas and tables) in the Event Pod (EVT-02 and EVT-03) and planning the GLB / Three.js web configurator pipeline.

## Topics Covered
1. **Event Pod Model Separation (EVT-02 & EVT-03)**
   - Furniture components (sofas, tables) successfully separated into modular sub-objects.
   - Naming convention standard established:
     - `GEO_[Component]_[Variant]` (e.g., `GEO_Sofa_Fabric_DarkGrey`)
     - `MAT_[MaterialName]` (e.g., `MAT_AcousticFelt_Blue`)
     - `COL_[ColliderName]` (if raycasting)
     - Root hierarchy: `POD_Event_Root`

2. **Zenspace GLB File Optimization**
   - Testing required: Need to verify if a separate metal shader is necessary for metal items on furniture.

3. **Developer Hand-off & Architecture**
   - Investigating **Three.js instancing** strategies for performance.
   - Designing configuration data / manifest passing mechanisms for developers.

## Links & References
- [[ZenSpace Master Tracker]]
- [[3D Working Pods Pipeline]]

## Tags
#zenspace #event-pod #blender #threejs #glb #architecture #pipeline
