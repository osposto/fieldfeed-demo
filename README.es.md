<div align="center">

# FieldFeed — Sistema Offline-First de Relevamiento de Parcelas Agrícolas y Sensores IoT

**Aplicación móvil de alto contraste para exteriores diseñada para delimitar lotes en hectáreas, documentar inspecciones agronómicas con fotografías y geolocalizar sensores IoT — incluso sin señal.**

[🇬🇧 English](./README.md) | 🇪🇸 **Español**

[![Folleto ES](https://img.shields.io/badge/Folleto-Espa%C3%B1ol-198754?style=for-the-badge)](./docs/FOLLETO.es.md)
[![Brochure EN](https://img.shields.io/badge/Brochure-English-0B5ED7?style=for-the-badge)](./docs/BROCHURE.en.md)
[![Dominio](https://img.shields.io/badge/Dominio-AgTech%20%2F%20SIG%20de%20Campo-15803D?style=for-the-badge)](#arquitectura-de-alto-nivel)
[![Showcase](https://img.shields.io/badge/Repo-Demo%20%2F%20Showcase-6366F1?style=for-the-badge)](#acerca-de-este-repositorio)

</div>

---

## Acerca de este repositorio

Este es un **repositorio público de demostración (showcase)** que presenta los flujos de campo, la arquitectura general y el folleto comercial de **FieldFeed**. El código fuente, los esquemas de base de datos y los servicios backend se mantienen en un repositorio privado.

> ¿Buscás un resumen comercial listo para compartir? Abrí el **[Folleto en Markdown](./docs/FOLLETO.es.md)** o el **[Folleto visual imprimible (HTML → PDF)](./docs/folleto-es.html)**.

---

## El problema

Los equipos agronómicos, contratistas rurales y operadores de campo trabajan en entornos donde las aplicaciones de oficina fallan:

- **Conectividad inestable en zona rural:** Muchas parcelas carecen de cobertura móvil, provocando pérdida de datos cuando la herramienta depende de conexión permanente.
- **Sol intenso y operación en movimiento:** Colores de bajo contraste y botones pequeños generan errores de pulsación al operar con una mano o con guantes.
- **Información dispersa:** Perímetros de lotes, fotografías en sitio, notas técnicas y ubicaciones de sensores suelen quedar repartidos entre chats, planillas y apps aisladas.
- **Falta de trazabilidad operativa:** Sin marcas horarias precisas ni registro estructurado de jornadas, resulta difícil analizar productividad y costos reales por hectárea.

## La solución

**FieldFeed** es una **plataforma colectora móvil Offline-First con servidor central**, pensada de punta a punta para el trabajo en terreno:

1. **Colector Móvil para Exteriores:** Paleta de alto contraste legible bajo luz solar directa, botones de gran tamaño, indicador permanente de estado *Online/Offline* y guardado local con sincronización automática.
2. **Mapeo Asistido e Inspecciones:** Delimitación de polígonos con mira central (*crosshair*), cálculo automático de superficie en hectáreas, visualización de lotes previos para evitar solapamientos, captura fotográfica y despliegue de sensores IoT con GPS.
3. **Gestión Centralizada y Trazabilidad:** Mapas multicapa (base, satelital y topográfico), consola de configuración *white-label* y registro integral de operadores, equipamiento, horarios y gastos de campaña.

---

## Funcionalidades destacadas

| Área | Lo más importante |
| :--- | :--- |
| **Ergonomía para exteriores** | Paleta de alto contraste pensada para sol pleno, áreas táctiles amplias para operar con una sola mano o guantes y navegación sin distracciones. |
| **Trabajo Offline-First** | Opera sin señal móvil, muestra un indicador claro de estado *Online/Offline*, resguarda los datos en el dispositivo y sincroniza al recuperar conexión. |
| **Delimitación asistida de lotes** | Captura de vértices con mira central, deshacer último punto, pausa/reanudación entre puntos distantes, cálculo automático en **hectáreas (ha)** y referencia visual de lotes previos del cliente. |
| **Inspecciones agronómicas** | Consulta de parcelas por propietario, fotos directas con cámara, notas técnicas y exclusión del análisis (*baja lógica*) preservando todo el historial. |
| **Deploy de sensores IoT** | Alta guiada por propietario y parcela para **Estación Meteorológica**, **Pluviómetro** y **Sensor de humedad de suelo** con captura automática de coordenadas GPS. |
| **Capas cartográficas y control** | Alternancia entre mapa base, vista satelital de alta resolución y curvas de nivel, junto con backend preparado para trazabilidad de operadores, tiempos y gastos por hectárea. |

---

## Arquitectura de alto nivel

FieldFeed desacopla la captura en terreno (con respaldo local) de la administración central para asegurar cero pérdida de datos en el campo:

```mermaid
flowchart LR
    Field["Colector Móvil de Campo<br/>(Offline-First + Alto Contraste)"]
    Local["Respaldo Local en Dispositivo<br/>(Polígonos, Fotos y GPS)"]
    Backend["Servidor Central y Base de Datos<br/>(Sincronización + Consola White-Label)"]
    Maps["Cartografía Multicapa<br/>(Base, Satelital y Topográfica)"]

    Maps -->|"Capas de mapa y satélite"| Field
    Field -->|"Registra vértices, fotos y sensores"| Local
    Local -->|"Sincroniza al recuperar señal"| Backend
```

### Flujo de relevamiento en campo

```mermaid
flowchart LR
    A["1. Selección de Cliente<br/>Visualiza lotes previos"] --> B["2. Mapeo o Inspección<br/>Vértices, fotos y notas"]
    B --> C["3. Deploy de Sensores<br/>Captura GPS automática"]
    C --> D["4. Guardado y Sincronización<br/>Hectáreas y trazabilidad total"]
```

### Panorama tecnológico (resumen)

- **Cliente de campo:** Aplicación web *mobile-first* con mapas interactivos, cálculo geodésico de superficie, integración de cámara y almacenamiento local offline.
- **Servidor central:** Backend modular en Python con base de datos relacional preparada para múltiples organizaciones (*white-label*) y análisis de costos de campaña.
- **Cartografía:** Capas abiertas vectoriales, fotografía satelital de alta resolución y topografía de relieve.

---

## Vista previa (Capturas de pantalla)

> *Nota: Se muestran marcadores temporales hasta agregar las capturas finales en [`assets/screenshots/`](./assets/screenshots/). Consultá la [guía de capturas](./assets/screenshots/README.md).*

### Colector Móvil de Campo

| Menú principal y estado Offline | Delimitación de parcela | Inspección y fotografías | Deploy de sensores IoT |
| :---: | :---: | :---: | :---: |
| ![Menú Principal](assets/screenshots/01-inicio-menu.png) | ![Mapa Delimitación](assets/screenshots/02-mapa-delimitacion.png) | ![Inspección Parcela](assets/screenshots/03-inspeccion-parcela.png) | ![Deploy Sensores](assets/screenshots/04-deploy-sensores.png) |
| *Alto contraste para sol pleno* | *Mira central y cálculo en ha* | *Lotes por cliente, fotos y notas* | *Sensores georreferenciados* |

### Vista Satelital y Consola de Configuración

| Cartografía satelital y gestión central |
| :---: |
| ![Vista Satelital y Consola](assets/screenshots/05-capa-satelital-consola.png) |
| *Capa satelital con parcelas delimitadas, sensores desplegados o consola white-label* |

---

## Folleto comercial y material de presentación

- **Folleto en Markdown (lectura directa en GitHub):** [docs/FOLLETO.es.md](./docs/FOLLETO.es.md) | [docs/BROCHURE.en.md](./docs/BROCHURE.en.md)
- **Folleto imprimible (HTML listo para exportar a PDF):** [docs/folleto-es.html](./docs/folleto-es.html) | [docs/brochure-en.html](./docs/brochure-en.html)

---

## Contacto y consultas

¿Querés coordinar una demostración en vivo, adaptar FieldFeed con tu marca o integrar flujos propios de relevamiento rural?

- **Desarrollador:** Orlando
- **WhatsApp:** [+54 381 472-0355](https://wa.me/543814720355)
- **Correo electrónico:** [info@mastercode.net.ar](mailto:info@mastercode.net.ar)
- **GitHub:** [github.com/osposto](https://github.com/osposto)

---

<div align="center">
<sub>© 2026 Orlando — Repositorio público de demostración. El código fuente y el modelo de datos son propietarios y pueden revisarse en demostración privada bajo consulta.</sub>
</div>
