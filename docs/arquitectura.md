<p align="center"><img src="../banner.webp" width="100%" alt="HOMELAND PROJECT 2.0 — MDL Systemd" /></p>

# Arquitectura conceptual — HOMELAND PROJECT 2.0

**MDL Systemd · Bonaire** · Revisión 0.1 · 18 de diciembre de 2026

> **Estado: diseño en desarrollo.** Esta es una propuesta de arquitectura lógica para el futuro laboratorio, no un inventario ni una topología real. Ningún elemento de infraestructura se presenta como instalado. Las decisiones dependen de los equipos, objetivos y presupuesto que confirme Manuelito.

[Documentación](README.md) · [YESHUA](servidores/yeshua.md) · [IESOUS](servidores/iesous.md) · [Sitio oficial](https://manuelprogresos-lang.github.io/homeland-project/#arquitectura)

## Objetivo

Construir progresivamente un laboratorio de infraestructura digital para aprender administración Linux, virtualización, redes, almacenamiento, servicios, inteligencia artificial y automatización. El diseño debe ser modular y permitir pruebas controladas antes de avanzar hacia servicios para organizaciones.

## Arquitectura lógica propuesta

~~~mermaid
flowchart TB
    A["Acceso autorizado"] -.-> B["Red y control de acceso"]
    B -.-> Y["YESHUA · ישוע"]
    B -.-> I["IESOUS · Ἰησοῦς"]
    Y -.-> V["Capa de cómputo y servicios"]
    I -.-> V
    V -.-> D["Almacenamiento"]
    D -.-> R["Copias de seguridad y restauración"]
    V -.-> M["Monitorización y documentación"]
    classDef mono fill:#252525,color:#ffffff,stroke:#999999,stroke-width:1px;
    class A,B,Y,I,V,D,R,M mono;
~~~

Las líneas discontinuas expresan dependencias lógicas propuestas, no conexiones físicas. Los servicios podrán distribuirse según la capacidad de cada equipo; no se fija aún qué nodo ejecutará cada servicio. El sitio público de GitHub Pages es independiente del laboratorio y no implica acceso remoto a los servidores.

## Capas del ecosistema

| Capa | Alcance previsto | Estado |
| --- | --- | --- |
| Red | Conectividad, separación lógica y administración | En diseño |
| Cómputo | Linux y virtualización según compatibilidad | Planificado |
| Almacenamiento | Volúmenes, NAS si se confirma su adquisición | Planificado |
| Aplicaciones | Contenedores, servicios de práctica y automatización | Planificado |
| IA | Pruebas locales según recursos disponibles | Planificado |
| Continuidad | Copias, recuperación y alimentación de respaldo por evaluar | Planificado |
| Observabilidad | Registro de cambios, pruebas y monitorización | Planificado |

## Distribución de funciones — alternativas por evaluar

| Alternativa | YESHUA | IESOUS | Dependencias |
| --- | --- | --- | --- |
| A · Cómputo y servicios | Virtualización y servicios | Laboratorio de aplicaciones y automatización | CPU, RAM, almacenamiento y red suficientes |
| B · Funciones separadas | Cómputo y virtualización | Almacenamiento y copias | Capacidad de discos, conectividad, medios de copia independientes |
| C · Aprendizaje progresivo | Primer nodo de Linux | Segundo nodo experimental | Disponibilidad y compatibilidad de los equipos |

No se ha seleccionado ninguna alternativa. No se presupone un clúster, alta disponibilidad ni replicación. Las copias deberán validarse mediante restauraciones antes de confiarles datos importantes.

## Orden de implementación propuesto

| Fase | Entregable | Criterio para avanzar |
| --- | --- | --- |
| 1. Inventario | Fichas de ambos equipos | Modelo, CPU, RAM, discos y red confirmados |
| 2. Diseño | Plano lógico privado y versión pública sanitizada | Funciones, dependencias y requisitos revisados |
| 3. Base Linux | Entorno inicial de prueba | Instalación y administración verificadas |
| 4. Virtualización y servicios | Primer servicio de laboratorio | Pruebas funcionales documentadas |
| 5. Continuidad | Procedimiento de copia y restauración | Recuperación de prueba verificada |
| 6. Automatización | Flujos reproducibles y monitorización | Resultados registrados y revisados |

## Límites de publicación

Este repositorio documenta arquitectura de alto nivel. Las direcciones IP y MAC, credenciales, claves, identificadores, reglas de acceso, configuraciones reales y cualquier dato de clientes quedan fuera de la versión pública. No se publica una topología operativa ni se modifican redes o equipos desde este documento.

## Decisiones pendientes

- [ ] Equipos disponibles y presupuesto.
- [ ] Función de YESHUA e IESOUS.
- [ ] Requisitos de conectividad y capacidad.
- [ ] Selección de sistema operativo y plataforma de virtualización.
- [ ] Diseño de almacenamiento y estrategia de recuperación.
- [ ] Pruebas de validación y documentación revisada.

## Registro de cambios

| Revisión | Cambio |
| --- | --- |
| 0.1 | Primera propuesta lógica; decisiones técnicas sin confirmar. |
