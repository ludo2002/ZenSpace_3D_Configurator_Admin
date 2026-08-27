---
tags: [zenspace, configurador, variables, tabla, compartir]
aliases: [Zenspace Variables Configurador, Tabla Variables Zenspace]
---

# Zenspace — Tabla de variables del configurador

> Material de trabajo para compartir. Última actualización: 2026-08-26.
> Origen del código: `zenspace-prototype/index.html` → función `renderFinal()`.

## Modelo de datos de cada variable (atributo)

| Campo | Descripción | Ejemplo |
| --- | --- | --- |
| **id** | Identificador único interno de la variable | `c1f8h2...` |
| **name** | Nombre de la variable, mostrado al usuario final (editable en Final View) | `Screen Type` |
| **type** | Tipo de atributo: `finish` / `visibility` / `furniture` | `visibility` |
| **copy** | Texto descriptivo mostrado al cliente (editable en Final View) | `Choose your screen` |
| **targetName** | Nombre del nodo 3D en el outliner al que se asocia la variable | `Exterior_Color` |
| **options** | Lista de opciones/variaciones según el tipo | `Solid`, `Half Glass` |

## Orden de las variables

| Elemento | Función actual | Pendiente |
| --- | --- | --- |
| Arrastre ⠿ | Está dibujado pero **no opera** | 🟡 Falta el drag & drop real |
| Flechas ↑↓ | ✅ Funcionan (`move()` + `save()`) | — |

## Cómo se generan según el tipo

| Tipo | Opciones que contiene | Se crea desde |
| --- | --- | --- |
| **finish** | Acabados: canales PBR (albedo, roughness, metalness, normal, opacity). Cada uno = textura/valor | Outline → Properties |
| **visibility** | Estado inicial (visible/hidden) + precio activable + exclusividad | Outline → Properties |
| **furniture** | Configuraciones de mobiliario (piezas + toggle editable finish) | Library de mobiliario |

## Ejemplo de JSON de exportación de una variable

```json
{
  "id": "c1f8h2",
  "name": "Screen Type",
  "type": "visibility",
  "copy": "Choose your screen",
  "targetName": "Exterior_Color",
  "options": ["Solid", "Half Glass"]
}
```

## Notas
- Los atributos persisten en `localStorage` (clave `zenspace_projects_v2`).
- Pending backlog relacionado: drag & drop real para reordenar atributos en la Final View.