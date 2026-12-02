# Changelog

Todos los cambios notables de este proyecto se documentan en este archivo.
Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/);
versiones según [SemVer](https://semver.org/lang/es/).

## [2027-A.0] - 2026-12-02

### Agregado

- **paquetes**: un examen cifrado por estudiante, con la clave a la hora de GitHub (Ola 47) (`24573a7`)
- **consigna**: sellar la consigna del examen y liberarla en start_utc con la hora de GitHub (`063d461`)
- **cli**: ayuda y errores de argparse en español (N-ECO-14) (`0a5f860`)
- **audit**: informar las violaciones de configuración del editor (N-GRID-01) (`83ead40`)

### Documentación

- **readme**: actualizar información de contacto (`b77e6d6`)
- **readme**: regenerar la referencia de comandos desde ayuda de la CLI (`5cffa81`)
- uatu-admin consigna sellar, liberar y hash (`622fdb0`)
- **readme**: limitaciones, códigos de salida y salida JSON (N-ECO-09) (`70dee48`)
- **readme**: comandos y opciones de argparse en la referencia generada (N-ECO-09) (`110cd9a`)
- **readme**: referencia generada de requisitos por sistema y comandos (N-ECO-09) (`ab4ee7b`)

### Mantenimiento

- **workflows**: actualizar actions a versiones con Node.js 24 (`63fe858`)
- **pyproject**: actualizar URLs de organización a INGCOM-UNRN (`cacc243`)
- **workflows**: actualizar organización de uatu a INGCOM-UNRN (`b6758a1`)
- **workflows**: actualizar setup-uv a v7 para soporte nativo de Node 24 (`4bffe59`)
- **mypy**: tipos del paquete sin errores y exigidos en el CI (`35968d1`)
- **ruff**: exigir las reglas B (bugbear, sin B008) (`9a975f7`)
- **cli**: aceptar las opciones de argparse con o sin comillas (`d0be1b8`)

## [2.2.0] - 2026-09-28

Primera versión con registro de cambios; lo anterior está en el historial de git.

### Agregado

- **cli**: --version, -v y doctor [--json] en uatu-audit y uatu-admin (N-ECO-04, N-UATU-TOOLS-01) (`fc8664b`)

### Documentación

- agregar el texto de la licencia GPL-3.0-or-later que declara pyproject (N-ECO-06) (`d3f87c8`)
- incorporar manual de uso integral y referencia tecnica (uatu-tools) (`0849ede`)

### Mantenimiento

- **calidad**: verificar errores de Python y dependencias vulnerables (N-ECO-08, N-ECO-13) (`d2e35d9`)
