# Evidencias para la auditoría IEC 62443-4-1 (ALTER, 18/01/2027)

Qué se enseña al auditor por cada requisito y cómo se obtiene. Los registros en Markdown se enseñan directamente en GitHub (con su historial y la pull request que los aprobó); las capturas y exportaciones se guardan en esta carpeta, en una subcarpeta por requisito (`SM-1/`, `SM-7/`…).

Reglas de las capturas: se toman en la organización de GitHub definitiva de EXXN, con la sesión iniciada, y en cada una deben verse la dirección de la página, la fecha y la hora, y el usuario. Nombre del fichero: `<requisito>_<código de captura>_<aaaammdd>.png`.

## Ya disponibles

| Evidencia | Requisitos | Dónde |
| --- | --- | --- |
| Procedimientos aprobados (14 PDF) y control documental | Todos, SM-1 | `procedimientos/pdf_es/`, `procedimientos/indice.md` |
| Certificados del taller CRA e IEC 62443 de ALTER (9 personas, 8 h) | SM-4 | `certificates-of-external-training/` |
| Propuesta de ciberseguridad de INFIMO para CIRCE v1.0 (diseño de la solución y estado frente a IEC 62443-4-2) | SD-1, SD-2, SR-4 | Repositorio de INFIMO, `docs/propuesta-circe/` |

## Capturas y exportaciones que hay que sacar del repositorio real

| Código | Requisito | Qué debe verse | Quién |
| --- | --- | --- | --- |
| P1 | SM-1 | Portada e historial de revisiones de SDLP y PSM-01, y los apartados de PSM-01 §4 a §9 (si los PDF se firman, el panel de firma) | Cualquiera |
| P2a | SM-1 a | Página principal del repositorio de INFIMO con las carpetas de firmware, lógica programable, hardware, BOM, herramientas, docs y registros, con ficheros de diseño reales | Lectura del repositorio |
| P2b | SM-1 a | Lista de etiquetas con una versión que incluya hardware, lógica programable y firmware, y el commit de cada una | Lectura |
| P3 | SM-1 a | Audit log de la organización filtrado por el repositorio de INFIMO: integraciones de pull requests, etiquetas y cambios de reglas, con filtro y fechas visibles; exportación JSON/CSV | Propietario de la organización |
| P4a | SM-1 a, SM-7 | Ruleset de la rama principal activo, con «Require a pull request before merging» desplegado (al menos 1 aprobación), bloqueo de forzados y de borrado, y comprobaciones obligatorias | Administrador |
| P4b | SM-1 a | Una pull request sin aprobación con la integración bloqueada | Cualquiera con escritura |
| P5 | SM-1 c, SD-3, SI-1 | La pull request de revisión del diseño (plantilla `diseno.md`) aprobada, y una pull request de código con la lista de `codigo.md` marcada, revisor distinto del autor y el análisis estático en verde | Lectura |
| P6 | SM-1 e, SM-2 | Pull requests aprobadas de los registros de INFIMO (`registros/aprobaciones.md`), con aprobador distinto del autor según PSM-02 §3.1; pull request de los nombramientos con la conformidad de cada persona | Lectura |
| P7 | SM-1 f, SG | Guía de seguridad y especificación con el periodo de soporte de 5 años | Lectura |
| P8 | SR-5 | Pull request de la especificación con las cuatro disciplinas, incluido CIRCE | Lectura |
| P9 | SR-2 | Pull request del modelo de amenazas aprobada por el equipo | Lectura |
| P10 | SM-11, DM-1 a DM-4 | Lista de Issues «seguridad» del repositorio de INFIMO, y una Issue completa con revisión, CVSS 4.0, causa y decisión | Lectura |
| P11 | SM-7 | Organización > Authentication security con 2FA obligatorio; People con los permisos; capturas de BitLocker, antivirus y cuenta sin administrador de cada equipo; ajuste de privacidad de cada asistente de IA | Propietario y cada persona |
| P12 | SM-8 | Fotografía o captura del HSM o token (sin PIN), su ubicación con acceso restringido y la configuración del equipo de firma | Responsable de producto |
| P13 | SM-9 | Fichero CycloneDX de la versión y resultado de la consulta a NVD con fecha | Ingeniero SW/FW |
| P14 | DM-1 | Buzón de seguridad creado, atendido por dos personas, y la página web con las instrucciones para notificar y la clave pública | Responsable de producto |
| P15 | SM-13, DM-6 | Acta de la revisión anual aprobada y las Issues de sus acciones | Lectura |
| P16 | SVV | Plan, casos e informes de CIRCE en `registros/pruebas/` del repositorio de INFIMO, y la matriz con los identificadores de sus casos | Lectura |

## Lo que no se puede evidenciar con INFIMO antes del 18/01/2027

INFIMO no tiene aún versión publicada, parches ni usuarios. Para estos requisitos se enseña el procedimiento y el registro preparado, y se explica cuándo se generará la evidencia:

| Requisito | Por qué no hay evidencia | Qué se enseña |
| --- | --- | --- |
| SM-12 | No hay versión publicada | PSM-05 §5 y plantilla 15; se rellenará para la versión 1.0 |
| SVV-1, SVV-2, SVV-4 | Pruebas de CIRCE en curso | Plan INFIMO-09 y, si llegan a tiempo, los primeros informes |
| DM-5 | No hay usuarios ni problemas notificables | PDM-01 §6, INFIMO-14 §4 y plantilla 16 |
| SUM-1, SUM-2, SUM-4, SUM-5 | No hay parches | PSUM-01, plantilla 16 y el mecanismo de actualización firmada de INFIMO |
