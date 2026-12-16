# demo-empresa

> **REPOSITORIO DE ENSAYO (DEMO).** Contiene datos de ejemplo y personas ficticias. No es evidencia real de EXXN Engineering, AI And Telecom, S.L. y no debe presentarse al auditor como tal. Sirve de guía de cómo debe estar creado el repositorio de la empresa y qué documentación debe contener.

Es el repositorio de la **empresa**, distinto del de cada producto (por ejemplo `demo-infimo`). Guarda los documentos y registros generales del proceso de desarrollo seguro (SDLP §6). En el repositorio real tiene **acceso restringido**, porque contiene datos personales, claves (sin su valor) y datos del entorno de desarrollo (PSM-02 §5, PSM-03 §5, PSM-06 §4).

## Estructura

| Carpeta | Contenido | Procedimiento | Requisito 4-1 | Plantilla |
| --- | --- | --- | --- | --- |
| `procedimientos/` | Índice y control documental; aquí se guardan los PDF aprobados | SDLP §5 y §6 | SM-1 | |
| `nombramientos-competencia/` | Nombramientos, independencia del responsable de pruebas, competencia y formación | PSM-02 §5 | SM-2, SM-4, SVV-5 | 01 |
| `entorno-desarrollo/` | Equipos, asistentes de IA, accesos a GitHub, copia de seguridad, registro de compilación y de grabación | PSM-03 §5 | SM-7 | 18, 21 |
| `claves-firma/` | Inventario de claves (sin su valor), personas autorizadas y registro de firmas | PSM-06 §4 | SM-8 | 17 |
| `gestion-proceso/` | Lista de productos y partes; acta de la revisión anual | PSM-05 §7 | SM-3, SM-13 | 19, 20 |
| `.github/` | Plantilla de pull request para documentos y de Issue para acciones | PSM-01 §8 | SM-1 e | |

Además, `configuracion-github.md` recoge cómo debe estar configurada la organización y el repositorio (PSM-03 §5).

## Reglas

- Todo cambio parte de una Issue o de una acción de la revisión anual, va en una rama propia y se integra con una pull request revisada por otra persona (PSM-01 §8). La matriz de PSM-02 §3.1 dice quién realiza, revisa y aprueba cada registro.
- Nunca se guardan contraseñas, claves privadas ni el valor de una clave (PSM-03 §5, PSM-06 §4).
- Los registros se conservan durante el periodo de soporte del producto y, como mínimo, 10 años (SDLP §6). Los que contienen datos personales, solo mientras sean necesarios.
- Las remisiones entre documentos se hacen por código y apartado, sin enlaces ni versión (SDLP §6).
- Los registros por producto (especificación, diseño, pruebas, SBOM, entregas…) **no** van aquí: van en el repositorio de cada producto.

## Qué es de ejemplo en este ensayo

Los ficheros de las carpetas llevan una fila o una sección de ejemplo con la forma que debe tener el registro rellenado. Los hash, los números de serie y las fechas son inventados.
