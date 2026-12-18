# EXXN · Repositorio de la empresa: proceso de desarrollo seguro

Repositorio de la **empresa** EXXN Engineering, AI And Telecom, S.L., distinto del de cada producto. Guarda los procedimientos y los registros generales del proceso de desarrollo seguro (SDLP §6), según IEC 62443-4-1 y los requisitos añadidos por el Reglamento (UE) 2024/2847 (CRA). Tiene **acceso restringido**, porque contiene datos personales, claves (sin su valor) y datos del entorno de desarrollo (PSM-02 §5, PSM-03 §5, PSM-06 §4).

## Estructura

| Carpeta | Contenido | Procedimiento | Requisito 4-1 |
| --- | --- | --- | --- |
| `procedimientos/` | Procedimientos aprobados (PDF y fuentes Word, en español e inglés), control documental (`indice.md`) y plantillas de registros | SDLP §5 y §6 | SM-1 |
| `nombramientos-competencia/` | Nombramientos por producto, independencia del responsable de pruebas, competencia y registro de formación | PSM-02 §5 | SM-2, SM-4, SVV-5 |
| `entorno-desarrollo/` | Equipos, asistentes de IA, accesos a GitHub, copia de seguridad, registro de compilación y de grabación | PSM-03 §5 | SM-7 |
| `claves-firma/` | Inventario de claves (sin su valor), personas autorizadas y registro de firmas | PSM-06 §4 | SM-8 |
| `gestion-proceso/` | Lista de productos y partes; actas de la revisión anual | PSM-05 §7 | SM-3, SM-13, DM-6 |
| `certificacion/` | GAP Analysis de IEC 62443-4-1 completado, índice de evidencias e informe de preparación de la auditoría | | Todos |
| `docs/alter/`, `docs/normativa/` | Material de ALTER (GAP Analysis original, presentaciones, CRA) y normas IEC 62443-4-1 y 4-2 (uso interno, con licencia) | | |
| `.github/` | Plantillas de pull request para documentos y de Issue para acciones | PSM-01 §8 | SM-1 e |
| `doc-no-necesaria/` | Documentos que no se necesitan para la certificación, conservados en lugar de borrarlos | | |

`configuracion-github.md` recoge cómo debe estar configurada la organización de GitHub (PSM-03 §3.2).

## Reglas

- Todo cambio parte de una Issue o de una acción de la revisión anual, va en una rama propia y se integra con una pull request revisada por otra persona (PSM-01 §8). La matriz de PSM-02 §3.1 dice quién realiza, revisa y aprueba cada registro.
- Nunca se guardan contraseñas, claves privadas ni el valor de una clave (PSM-03 §3.7, PSM-06 §3).
- Los registros se conservan durante el periodo de soporte del producto y, como mínimo, 10 años (SDLP §6). Los que contienen datos personales, solo mientras sean necesarios.
- Las remisiones entre documentos se hacen por código y apartado, sin enlaces ni versión (SDLP §6).
- Los registros por producto (especificación, modelo de amenazas, diseño, pruebas, SBOM, entregas, guía) van en el repositorio de cada producto.
