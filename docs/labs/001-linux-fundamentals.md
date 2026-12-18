<p align="center"><img src="../../banner.webp" width="100%" alt="HOMELAND PROJECT 2.0 — MDL Systemd" /></p>

# HOMELAND LAB 001 — Linux Fundamentals

**MDL Systemd · Bonaire · Nivel inicial**  
**Duración orientativa:** 30–45 minutos · **Estado:** pendiente de ejecución

> Guía práctica de aprendizaje. Ningún ejercicio se considera completado hasta que Manuelito ejecute los pasos y registre el resultado real. Utiliza un entorno Linux de práctica autorizado con Bash y una cuenta normal, sin sudo ni cambios de configuración del sistema.

[Inicio del proyecto](../../README.md) · [Documentación](../README.md) · [Ecosistema de software](../software.md)

## Objetivos

- Identificar el entorno de Linux y buscar documentación por cuenta propia.
- Navegar por directorios; crear, copiar, organizar y leer archivos de ejemplo.
- Interpretar permisos de archivos de práctica y reconocer el proceso de la terminal.
- Registrar evidencias verificadas y lecciones aprendidas.

## 1 · Identificar el entorno (solo lectura)

Abre una terminal en tu entorno de práctica. Ejecuta cada comando individualmente. No incluyas el carácter del prompt.

~~~bash
cat /etc/os-release
uname -s
pwd
~~~

| Comando | Qué debes observar |
| --- | --- |
| cat /etc/os-release | Nombre y edición de la distribución |
| uname -s | Nombre del núcleo |
| pwd | Directorio de trabajo actual |

Anota la distribución y su versión para uso privado. No publiques la ruta de tu carpeta personal ni detalles de un equipo de producción.

## 2 · Consultar la documentación de Linux

~~~bash
man ls
~~~

Busca la descripción de la opción -l. Pulsa q para salir del manual.

~~~bash
ls --help
help cd
~~~

Si tu distribución tiene GNU Info instalado, prueba también:

~~~bash
info ls
~~~

Pulsa q para salir. Si man o info no están disponibles, registra esa limitación y utiliza --help; no necesitas instalar paquetes para esta práctica. help cd corresponde a Bash.

**Pregunta:** ¿en qué se diferencian man, info, --help y help?

## 3 · Crear un espacio de trabajo aislado

Ejecuta el siguiente bloque. Crea una carpeta nueva de nombre único dentro de tu directorio personal y entra en ella. Si el comando devuelve un error, detente; no ejecutes los siguientes bloques fuera de la carpeta de práctica.

~~~bash
LAB_DIR=$(mktemp -d "$HOME/homeland-lab-001.XXXXXX") && cd -- "$LAB_DIR" && pwd
~~~

Comprueba que la última ruta contiene homeland-lab-001 antes de continuar. Trabaja en la misma terminal y ubicación durante los siguientes ejercicios.

~~~bash
mkdir notas evidencia
printf '%s\n' 'HOMELAND PROJECT 2.0' 'LAB 001 — Linux Fundamentals' > notas/objetivo.txt
ls -l
cat notas/objetivo.txt
~~~

## 4 · Copiar y organizar archivos de ejemplo

~~~bash
cp notas/objetivo.txt evidencia/copia.txt
mv evidencia/copia.txt evidencia/objetivo-copia.txt
ls -l notas evidencia
cmp notas/objetivo.txt evidencia/objetivo-copia.txt && printf '%s\n' 'OK: archivos idénticos'
~~~

**Resultado esperado:** ambos archivos contienen el mismo texto. No marques la prueba como aprobada si cmp detecta una diferencia.

## 5 · Permisos y procesos (práctica de bajo riesgo)

~~~bash
ls -l notas/objetivo.txt
chmod u+rw,go-rwx notas/objetivo.txt
ls -l notas/objetivo.txt
ps -p $$ -o pid,comm
~~~

El cambio de permisos se aplica exclusivamente al archivo de ejemplo recién creado. No lo ejecutes sobre otros archivos ni rutas del sistema. El último comando identifica el proceso de la shell actual; no detiene ni modifica servicios.

**Pregunta:** ¿qué permisos tiene ahora el propietario del archivo? ¿Qué cambió para el grupo y otros usuarios?

## 6 · Evidencia de aprendizaje

Sin publicar rutas privadas, números de serie, nombres de usuarios, direcciones IP, tokens ni capturas completas de un equipo real, registra lo que observaste. Puedes redactar tu respuesta con este formato:

| Campo | Tu resultado real |
| --- | --- |
| Fecha | Pendiente |
| Distribución Linux de práctica | Pendiente |
| Documentación consultada | Pendiente |
| Carpeta de práctica creada | Pendiente |
| Copia verificada con cmp | Pendiente |
| Permisos interpretados | Pendiente |
| Lección o error encontrado | Pendiente |
| Estado final | Pendiente de ejecución |

## Lista de validación

- [ ] Identifiqué la distribución y el núcleo.
- [ ] Consulté la documentación y expliqué sus diferencias.
- [ ] Creé un directorio nuevo para la práctica.
- [ ] Creé, copié, renombré y comparé archivos ficticios.
- [ ] Interpreté los permisos de un archivo de práctica.
- [ ] Identifiqué mi proceso de shell.
- [ ] Revisé y documenté evidencias sin datos sensibles.

## Criterio de cierre

El LAB 001 se considera completado cuando sus resultados reales estén revisados. La siguiente práctica será LAB 002 (administración básica de archivos y procesos). No es necesario adquirir o configurar YESHUA o IESOUS para completar este primer ejercicio.
