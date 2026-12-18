<p align="center">
  <img src="banner.webp" alt="HOMELAND PROJECT 2.0 — MDL Systemd, Bonaire" width="100%" />
</p>

<h1 align="center">HOMELAND PROJECT 2.0</h1>
<p align="center"><strong>INFRASTRUCTURE · SYSTEMS · INNOVATION</strong></p>
<p align="center">MDL Systemd · Bonaire, Caribe Neerlandés</p>
<p align="center"><a href="#proyecto">Proyecto</a> · <a href="#infraestructura">Infraestructura</a> · <a href="#tecnologías">Tecnologías</a> · <a href="#hoja-de-ruta">Hoja de ruta</a> · <a href="docs/README.md">Documentación</a> · <a href="#english">English</a></p>

<p align="center"><strong><a href="https://manuelprogresos-lang.github.io/homeland-project/">Visitar el sitio web oficial de HOMELAND ↗</a></strong></p>

---

> **Estado del proyecto: planificación y documentación inicial.** HOMELAND es un laboratorio de aprendizaje y experimentación. Las especificaciones de hardware y los servicios se publicarán a medida que se confirmen y se validen.

## Proyecto

HOMELAND es el laboratorio tecnológico de Manuelito, vinculado al desarrollo futuro de **MDL Systemd** en Bonaire.

### Misión

Desarrollar conocimientos prácticos en infraestructura de servidores, Linux, redes, automatización y servicios digitales, creando una base técnica para soluciones profesionales orientadas a negocios, iglesias y organizaciones.

### Visión

Construir un entorno de aprendizaje y experimentación reproducible, seguro y escalable que contribuya al desarrollo tecnológico de Bonaire y, a futuro, de otras islas del Caribe Neerlandés.

## Infraestructura

Los dos sistemas proyectados comparten una identidad cristiana y monocromática inspirada en los nombres de Jesús en hebreo y griego.

| YESHUA | IESOUS |
| :---: | :---: |
| <img src="assets/logos/YESHUA.png" width="320" alt="Logotipo original de YESHUA" /> | <img src="assets/logos/IEOUS.png" width="320" alt="Logotipo original de IESOUS" /> |
| **ישוע** | **Ἰησοῦς** |
| Identidad hebrea | Identidad griega |
| Hardware por confirmar | Hardware por confirmar |
| Función técnica por definir | Función técnica por definir |
| Planificado | Planificado |
| [Ficha técnica YESHUA](docs/servidores/yeshua.md) | [Ficha técnica IESOUS](docs/servidores/iesous.md) |

[Consultar los logotipos originales](assets/logos/README.md).

### Arquitectura conceptual

~~~mermaid
flowchart TD
    N["Red del laboratorio"] -.-> Y["YESHUA"]
    N -.-> I["IESOUS"]
~~~

*Propuesta conceptual, no topología implementada. La imagen de portada es ilustrativa y no representa el inventario real de equipos.*

## Tecnologías

| Área | Tecnología o enfoque previsto | Estado |
| --- | --- | --- |
| Sistemas | Linux | Planificado |
| Virtualización | Proxmox VE | Planificado |
| Contenedores | Docker | Planificado |
| Orquestación | Kubernetes | Planificado |
| Redes | Diseño y segmentación | Planificado |
| Almacenamiento | NAS y copias de seguridad | Planificado |
| Inteligencia artificial | Experimentación local y automatización | Planificado |
| Seguridad | Administración segura y monitorización | Planificado |

**Estados:** Planificado = por diseñar o confirmar; En desarrollo = trabajo iniciado; Implementado = configurado y verificado.

## Hoja de ruta

- [x] Crear el repositorio de GitHub.
- [x] Definir la dirección visual monocromática.
- [x] Crear el banner principal y la documentación inicial.
- [x] Incorporar los logotipos originales de YESHUA e IESOUS.
- [ ] Documentar el inventario de hardware (fichas iniciales creadas; datos pendientes).
- [ ] Diseñar la arquitectura de red detallada.
- [ ] Preparar el entorno Linux y de virtualización.
- [ ] Validar servicios, seguridad y copias de seguridad.
- [x] Construir y publicar GitHub Pages.

## Documentación técnica

- [Índice de documentación](docs/README.md).
- [YESHUA: ficha de hardware, sistema y arquitectura](docs/servidores/yeshua.md).
- [IESOUS: ficha de hardware, sistema y arquitectura](docs/servidores/iesous.md).

## Seguridad

Este repositorio es público. Las credenciales, claves SSH, tokens, configuraciones privadas, direcciones IP internas, datos de clientes y copias de seguridad no deben publicarse aquí.

## English

**HOMELAND PROJECT 2.0** is a learning and infrastructure lab by Manuelito, connected to the future MDL Systemd initiative in Bonaire. Its planned areas include Linux, virtualization, networking, storage, AI, automation and secure administration. Hardware specifications and service status will be published only when confirmed.

---

<p align="center"><strong>HOMELAND PROJECT 2.0</strong> · MDL Systemd · Bonaire</p>
