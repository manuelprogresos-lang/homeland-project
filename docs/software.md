<p align="center"><img src="../banner.webp" width="100%" alt="HOMELAND PROJECT 2.0 — MDL Systemd" /></p>

# Ecosistema de software — HOMELAND PROJECT 2.0

**MDL Systemd · Bonaire** · Revisión 0.1 · 18 de diciembre de 2026

> **Estado: planificación.** Este documento propone tecnologías y prácticas de aprendizaje. No indica que estén instaladas. La selección definitiva, las versiones y la asignación a YESHUA o IESOUS dependen del inventario y de pruebas de compatibilidad.

[Documentación](README.md) · [Arquitectura](arquitectura.md) · [YESHUA](servidores/yeshua.md) · [IESOUS](servidores/iesous.md) · [Sitio oficial](https://manuelprogresos-lang.github.io/homeland-project/#tecnologias)

## Principios

- Aprender los fundamentos antes de añadir complejidad.
- Empezar con un entorno de prueba y datos ficticios; ampliar una capacidad a la vez.
- Registrar versiones, decisiones, resultados y lecciones sin publicar datos privados.
- Mantener el sitio público separado de los servicios internos del laboratorio.

## Catálogo propuesto

| Capa | Tecnología candidata | Propósito | Estado |
| --- | --- | --- | --- |
| Sistema operativo | Linux (Ubuntu Server como candidato) | Administración, terminal, servicios y archivos | Planificado |
| Virtualización | Proxmox VE, sujeto a compatibilidad | Laboratorio de máquinas virtuales y contenedores | Planificado |
| Contenedores | Docker y Docker Compose | Servicios reproducibles de laboratorio | Planificado |
| Automatización | Ansible y scripts de shell | Tareas repetibles y documentación de configuración | Planificado |
| Observabilidad | Prometheus; paneles por evaluar | Métricas y seguimiento del entorno | Planificado |
| Almacenamiento | NAS o almacenamiento local, según equipo | Datos de prueba y copias | Planificado |
| IA | Entorno de inferencia local por evaluar | Experimentos con recursos y datos apropiados | Planificado |
| Orquestación | Kubernetes, fase avanzada opcional | Aprendizaje de aplicaciones en clúster | Planificado |

No se asume que todo deba instalarse simultáneamente. Kubernetes será una fase posterior, no un requisito del primer servicio. La IA se evaluará según memoria, CPU, almacenamiento, aceleración disponible y consumo. No se ha seleccionado ningún producto de almacenamiento ni modelo de IA.

## Secuencia de aprendizaje e implementación

~~~mermaid
flowchart TD
    A["Linux · fundamentos"] --> B["Virtualización · laboratorio"]
    B --> C["Contenedores · primer servicio"]
    C --> D["Datos · copia y restauración"]
    D --> E["Monitorización y automatización"]
    E --> F["IA y orquestación · opcional"]
    classDef mono fill:#252525,color:#ffffff,stroke:#999999,stroke-width:1px;
    class A,B,C,D,E,F mono;
~~~

| Fase | Práctica de laboratorio | Evidencia requerida |
| --- | --- | --- |
| 1 · Linux | Archivos, permisos de prueba, paquetes, servicios, registros y documentación (man, info, --help) | Bitácora, comandos revisados y resultado reproducible |
| 2 · Virtualización | Crear un entorno de prueba tras verificar compatibilidad | Arranque, recursos comprobados y acceso administrativo autorizado |
| 3 · Contenedores | Ejecutar un servicio de ejemplo con datos ficticios | Configuración sin secretos y prueba funcional |
| 4 · Continuidad | Copiar y restaurar datos ficticios | Comparación de archivos recuperados y resultado documentado |
| 5 · Automatización | Repetir una tarea inocua en un entorno de prueba | Ejecución reproducible y registro revisado |
| 6 · Observabilidad | Registrar una métrica de un servicio de prueba | Métrica visible y resultado comprobado |
| 7 · IA y orquestación | Evaluar recursos y realizar un experimento aislado si procede | Medición de recursos, resultados y limitaciones |

## Primer laboratorio: fundamentos Linux

**[Abrir HOMELAND LAB 001 — Linux Fundamentals](labs/001-linux-fundamentals.md)** · Guía de comandos, ejercicios y registro de resultados.

**Objetivo:** continuar la formación de Manuelito en Linux, aplicándola a un entorno de prueba, antes de instalar servicios en los servidores definitivos.

- [ ] Disponer de un entorno Linux de práctica autorizado; confirmar su distribución y versión.
- [ ] Explorar la documentación local con man, info y --help.
- [ ] Crear una carpeta de práctica y archivos de ejemplo.
- [ ] Documentar operaciones de lectura, navegación y organización de archivos.
- [ ] Identificar procesos y servicios sin cambiar su configuración.
- [ ] Registrar lo aprendido, resultados y dudas en una bitácora revisada.

## Registro de validación

Cada prueba incluirá fecha, objetivo, software y versión, entorno de prueba, resultado (pendiente/éxito/fallo), observaciones y siguiente acción. No registrar resultados de ejemplo como reales. No publicar credenciales, direcciones, configuraciones privadas, datos de clientes ni capturas sin revisar.

## Referencias oficiales para estudiar

- [Ubuntu Server — documentación](https://ubuntu.com/server/docs/)
- [Proxmox VE — guía de administración](https://pve.proxmox.com/pve-docs/pve-admin-guide.pdf)
- [Docker Compose — documentación](https://docs.docker.com/compose/)
- [Ansible — primeros pasos](https://docs.ansible.com/projects/ansible/latest/getting_started/index.html)
- [Prometheus — primeros pasos](https://prometheus.io/docs/introduction/first_steps/)
- [Kubernetes — conceptos](https://kubernetes.io/docs/concepts/overview/)

## Registro de cambios

| Revisión | Cambio |
| --- | --- |
| 0.1 | Catálogo inicial, secuencia de aprendizaje, laboratorio Linux propuesto y fuentes oficiales. |
