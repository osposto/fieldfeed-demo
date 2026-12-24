<div align="center">

# FieldFeed — Offline-First Agricultural Parcel Mapping & IoT Sensor Collector

**Mobile-first, sunlight-readable field application for mapping agricultural parcels in hectares, documenting agronomic inspections with photos, and deploying GPS-tagged IoT sensors — even without mobile signal.**

🇬🇧 **English** | [🇪🇸 Español](./README.es.md)

[![Brochure EN](https://img.shields.io/badge/Brochure-English-0B5ED7?style=for-the-badge)](./docs/BROCHURE.en.md)
[![Folleto ES](https://img.shields.io/badge/Folleto-Espa%C3%B1ol-198754?style=for-the-badge)](./docs/FOLLETO.es.md)
[![Domain](https://img.shields.io/badge/Domain-AgTech%20%2F%20Field%20GIS-15803D?style=for-the-badge)](#high-level-architecture)
[![Showcase](https://img.shields.io/badge/Repo-Product%20Showcase-6366F1?style=for-the-badge)](#about-this-repository)

</div>

---

## About This Repository

This is a **public showcase repository** presenting the field workflows, high-level architecture, and product brochure of **FieldFeed**. The application source code, database schemas, and backend services remain private.

> Looking for a client-ready summary? Open the **[English Brochure (Markdown)](./docs/BROCHURE.en.md)** or the **[Printable One-Pager (HTML → PDF)](./docs/brochure-en.html)**.

---

## The Problem

Agricultural field teams, agronomists, and rural contractors work in conditions where standard office web apps fail:

- **Unreliable rural connectivity:** Fields frequently lack mobile signal, causing data loss when forms require constant internet access.
- **Direct sunlight & gloved operation:** Low-contrast interfaces and tiny buttons lead to mis-taps and slow surveys in the field.
- **Fragmented field records:** Parcel boundaries, site photos, agronomic notes, and IoT sensor coordinates often end up scattered across separate apps, chats, and spreadsheets.
- **Missing field traceability:** Without exact capture timestamps and structured trip records, it is hard to audit survey productivity and real cost per hectare.

## The Solution

**FieldFeed** is an **Offline-First mobile web collector and central backend platform** engineered specifically for agricultural terrain work:

1. **Outdoor-Ready Mobile Collector:** High-contrast colors, oversized one-handed touch buttons, live Online/Offline status indicator, and local storage with automatic synchronization.
2. **Assisted Parcel Mapping & Inspection:** Crosshair-guided polygon capture, automatic hectare calculation, visual reference of existing parcels to prevent overlaps, photo evidence, and GPS-tagged IoT sensor deployment.
3. **Turnkey Central Management:** Multi-layer cartography (base, satellite, topographic), white-label configuration console, and full field-trip traceability (operators, equipment, timestamps, and expenses).

---

## Key Capabilities

| Area | Highlights |
| :--- | :--- |
| **Outdoor Mobile Ergonomics** | High-contrast palette readable under direct sunlight, oversized touch controls for one-handed or gloved field operation, and distraction-free flows. |
| **Offline-First Operation** | Works without mobile coverage, displays a clear Online/Offline status badge, queues field data locally, and syncs cleanly once connectivity returns. |
| **Assisted Polygon Mapping** | Crosshair-based vertex capture, undo control, pause/resume between distant field corners, automatic surface calculation in **hectares (ha)**, and overlay of existing client parcels. |
| **Agronomic Inspections** | Filter parcels by owner, capture site photos directly from the device camera, record technical observations, and exclude parcels from active analysis (*soft delete*) without losing historical records. |
| **IoT Sensor Deployment** | Guided owner/parcel selection for **Weather Stations**, **Rain Gauges**, and **Soil Moisture Sensors** with automatic GPS coordinate capture and map visualization. |
| **Multi-Layer Maps & Traceability** | Switch between street, high-resolution satellite, and topographic layers, paired with backend tracking for certified operators, timestamps, equipment, and field expenses. |

---

## High-Level Architecture

FieldFeed separates the offline-capable mobile field collector from the central storage and management layer so field crews never lose work:

```mermaid
flowchart LR
    Field["Mobile Field Collector<br/>(Offline-First + High Contrast)"]
    Local["Local Device Queue<br/>(Polygons, Photos & GPS)"]
    Backend["Central Server & Database<br/>(Sync + White-Label Console)"]
    Maps["Multi-Layer Cartography<br/>(Base, Satellite & Topo)"]

    Maps -->|"Map & satellite layers"| Field
    Field -->|"Captures vertices, photos & sensors"| Local
    Local -->|"Auto-sync when online"| Backend
```

### Field Survey Workflow

```mermaid
flowchart LR
    A["1. Select Owner<br/>Load existing parcels"] --> B["2. Map or Inspect<br/>Crosshair vertices, photos & notes"]
    B --> C["3. Deploy Sensors<br/>Auto GPS coordinates"]
    C --> D["4. Save Offline & Sync<br/>Hectares & full audit trail"]
```

### Technology Overview (High Level)

- **Field Client:** Responsive mobile-first web application with interactive mapping, geodesic area calculation, camera integration, and local offline persistence.
- **Central Backend:** Modular Python API and relational database designed for multi-organization white-label deployments and field-cost analytics.
- **Cartography:** Open-access vector, high-resolution satellite imagery, and topographic elevation layers.

---

## Visual Preview (Screenshots)

> *Note: Placeholder graphics are shown below until final screenshots are added to [`assets/screenshots/`](./assets/screenshots/). See the [screenshot checklist](./assets/screenshots/README.md).*

### Mobile Field Collector

| Home & Offline Status | Assisted Parcel Mapping | Parcel Inspection & Photos | IoT Sensor Deployment |
| :---: | :---: | :---: | :---: |
| ![Home Menu](assets/screenshots/01-inicio-menu.png) | ![Parcel Mapping](assets/screenshots/02-mapa-delimitacion.png) | ![Parcel Inspection](assets/screenshots/03-inspeccion-parcela.png) | ![Sensor Deployment](assets/screenshots/04-deploy-sensores.png) |
| *High-contrast outdoor menu* | *Crosshair vertices & hectares* | *Owner parcels, photos & notes* | *GPS-tagged field sensors* |

### Satellite View & Configuration Console

| Multi-Layer Satellite & Management View |
| :---: |
| ![Satellite and Console](assets/screenshots/05-capa-satelital-consola.png) |
| *High-resolution satellite overlay with mapped parcels, sensors, or white-label setup* |

---

## Commercial Brochure & Materials

- **Markdown Brochure (GitHub-friendly):** [docs/BROCHURE.en.md](./docs/BROCHURE.en.md) | [docs/FOLLETO.es.md](./docs/FOLLETO.es.md)
- **Printable Brochure (HTML ready for PDF export):** [docs/brochure-en.html](./docs/brochure-en.html) | [docs/folleto-es.html](./docs/folleto-es.html)

---

## Contact & Inquiries

Interested in a live demonstration, white-label AgTech deployment, or custom field-collection workflows?

- **Developer:** Orlando
- **WhatsApp:** [+54 381 472-0355](https://wa.me/543814720355)
- **Email:** [info@mastercode.net.ar](mailto:info@mastercode.net.ar)
- **GitHub:** [github.com/osposto](https://github.com/osposto)

---

<div align="center">
<sub>© 2026 Orlando — Public Showcase Repository. Source code and database designs are proprietary and available for live review upon request.</sub>
</div>
