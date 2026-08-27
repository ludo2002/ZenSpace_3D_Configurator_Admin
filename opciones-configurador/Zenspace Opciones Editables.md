---
tags: [zenspace, configurator, options, finish, aura, atom, arc, element]
aliases: [ZenSpace Editable Options, ZenSpace Configurator Options]
---

# ZenSpace — Configurator Editable Options

> Options configurable by the end customer per pod collection.  
> Last updated: 2026-08-26.

## Customizable vs. Non-Customizable Pods

| Collection | Customizable | Available Options |
| :--- | :---: | :--- |
| **Aura** | ✅ | Exterior/interior finish, carpet floor, sofa upholstery, table tops |
| **Element** | ✅ | Exterior/interior finish, carpet floor, sofa upholstery, table tops |
| **Atom** | ✅ | Exterior/interior finish, carpet floor |
| **Arc** | ✅ | Exterior/interior finish, carpet floor |
| **Event (Event Pod)** | ✅ | Login interface tablet (Small/Large), frosted glass finish, exterior custom branding |
| **ADA Pod** | ❌ | Fixed standard spec (non-customizable) |
| **6-Seater Pod** | ❌ | Fixed standard spec (non-customizable) |

---

## Editable Option Categories

### Base Finishes (Applicable to Aura, Atom, Arc, Element) — Type: `finish`
| # | Option | Type | Description |
| :--- | :--- | :--- | :--- |
| 1 | **Exterior Finish** | `finish` | Outer pod shell / acoustic wrapping |
| 2 | **Interior Finish** | `finish` | Interior panels and internal acoustic surfaces |
| 3 | **Carpet Floor** | `finish` | Floor carpet — fixed geometry element (material-only swap) |

> **Note:** Carpet flooring is a **fixed structure** (always present). It has no visibility toggle: customers only select its PBR material/color finish.

### Collection-Specific Furniture Additions (Aura and Element)
| # | Option | Type | Applies To | Description |
| :--- | :--- | :--- | :--- | :--- |
| 4 | **Furniture Color (Sofas)** | `finish` | Aura · Element | Changes upholstery color/texture on sofa cushions |
| 5 | **Table Surface** | `finish` | Aura · Element | Changes desk / table top material |

*These two options do not apply to Atom or Arc.*

### Event Pod Specific Options
| # | Option | Type | Description |
| :--- | :--- | :--- | :--- |
| 1 | **Login Interface (Tablet)** | `variant` (select) | Choose between **Small (10")** and **Large (24")** display hardware |
| 2 | **Frosted Glass** | `finish` | Adjust frosting opacity and glass roughness |
| 3 | **Custom Exterior Branding** | `customization` | Custom sponsor decal / client logo engraving on the outer shell |

---

## Collection Coverage Matrix

| Collection | Exterior Finish | Interior Finish | Carpet Floor | Sofa Color | Table Tops | Login Tablet | Frosted Glass | Exterior Branding |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Aura** | ✅ | ✅ | ✅ | ✅ | ✅ | — | — | — |
| **Element** | ✅ | ✅ | ✅ | ✅ | ✅ | — | — | — |
| **Atom** | ✅ | ✅ | ✅ | ❌ | ❌ | — | — | — |
| **Arc** | ✅ | ✅ | ✅ | ❌ | ❌ | — | — | — |
| **Event Pod** | — | — | — | — | — | ✅ (Small/Large) | ✅ | ✅ |
| **ADA Pod** | — | — | — | — | — | — | — | — |
| **6-Seater Pod** | — | — | — | — | — | — | — | — |

---

## Example JSON Manifests

### Base Pod Collections (Aura / Atom / Arc / Element)
```json
{
  "collection": "aura",
  "editableOptions": [
    {
      "key": "exterior_finish",
      "name": "Exterior Finish",
      "type": "finish",
      "target": "exterior_shell",
      "channels": ["albedo", "roughness", "metalness", "normal", "opacity"]
    },
    {
      "key": "interior_finish",
      "name": "Interior Finish",
      "type": "finish",
      "target": "interior_panels",
      "channels": ["albedo", "roughness", "metalness", "normal", "opacity"]
    },
    {
      "key": "carpet_finish",
      "name": "Carpet Floor",
      "type": "finish",
      "target": "carpet",
      "channels": ["albedo", "roughness", "metalness", "normal", "opacity"]
    }
  ]
}
```

### Furniture Finishes (Aura / Element)
```json
{
  "collection": "aura",
  "editableOptions": [
    {
      "key": "sofa_color",
      "name": "Sofa Upholstery",
      "type": "finish",
      "target": "sofas",
      "channels": ["albedo"]
    },
    {
      "key": "table_surface",
      "name": "Table Surface Finish",
      "type": "finish",
      "target": "table_tops",
      "channels": ["albedo", "roughness", "normal"]
    }
  ]
}
```

### Event Pod Custom Options
```json
{
  "collection": "event",
  "editableOptions": [
    {
      "key": "login_tablet",
      "name": "Login Interface Tablet",
      "type": "variant",
      "variants": ["small", "large"],
      "target": "login_interface"
    },
    {
      "key": "frosted_glass",
      "name": "Frosted Glass Element",
      "type": "finish",
      "target": "glass_elements",
      "channels": ["albedo", "roughness", "normal", "opacity"]
    },
    {
      "key": "exterior_branding",
      "name": "Custom Exterior Branding",
      "type": "customization",
      "target": "exterior_shell",
      "branding": true
    }
  ]
}
```