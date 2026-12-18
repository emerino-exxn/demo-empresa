| Código | Título | Versión | Fecha | Autor | Aprobado por |
| --- | --- | --- | --- | --- | --- |
| Plantilla 15 | Comprobación antes de publicar | [x.y] | [dd/mm/aaaa] | EXXN | [Rellenar] |

> Instrucción (se borra al aprobar): una por versión o parche. La rellena el responsable de pruebas. Se recorren todos los requisitos «Aplica» de la ficha de alcance (plantilla 02) y cada uno debe tener su registro (SM-12). Una respuesta «No» impide publicar; «No aplica» exige justificación.

**Producto:** [nombre] · **Versión:** [versión] · **Fecha:** [dd/mm/aaaa] · **Commit etiquetado:** [etiqueta]

# Comprobación
| Comprobación (requisitos) | Evidencia | Sí / No / No aplica | Referencia o justificación |
| --- | --- | --- | --- |
| Ficha de alcance aprobada (SM-3, SM-5) | Plantilla 02 | [ ] | [ ] |
| Responsables nombrados y competencia evaluada (SM-2, SM-4) | Plantilla 01 | [ ] | [ ] |
| Entorno protegido y claves custodiadas (SM-7, SM-8) | Revisión de accesos (plantilla 18) y registro de firmas (plantilla 17) | [ ] | [ ] |
| Componentes y proveedores evaluados (SM-9, SM-10) | Plantilla 08 | [ ] | [ ] |
| Requisitos y modelo de amenazas (SR) | Plantillas 03 a 06 aprobadas | [ ] | [ ] |
| Diseño seguro y revisión (SD) | Plantilla 07 y su pull request | [ ] | [ ] |
| Implementación revisada y analizada (SI) | Pull requests e informe del análisis estático de la versión | [ ] | [ ] |
| Verificación y validación (SVV) | Plantilla 10, informes e informe de penetración | [ ] | [ ] |
| Requisitos trazados hasta diseño, implementación y prueba (SM-1 b) | Plantilla 06 de la versión, sin requisitos aplicables abiertos | [ ] | [ ] |
| Gestión de defectos (DM) | Issues abiertas revisadas y lo decidido (PDM-01 §5.3) | [ ] | [ ] |
| Actualizaciones de seguridad (SUM) | Plantilla 16 y registro de entregas | [ ] | [ ] |
| Guías de seguridad (SG) | Plantilla 13 y notas de versión | [ ] | [ ] |
| Compilado desde un commit etiquetado (SM-1) | Plantilla 21, hoja «Compilación» | [ ] | [ ] |
| Periodo de soporte declarado (SM-1 f) | Plantillas 05 y 13 | [ ] | [ ] |
| Integridad de todos los ficheros (SM-6) | Plantilla 11 | [ ] | [ ] |
| Problemas de seguridad tratados y cerrados (SM-11) | Issues y riesgos aceptados (sección 2) | [ ] | [ ] |

# Problemas de seguridad abiertos (SM-11)
Ninguna versión ni parche se publica con una vulnerabilidad conocida explotable en el uso previsto. Umbrales y quién decide: PSM-05 §5.1.

| Issue | CVSS 4.0 | ¿Explotable en el uso previsto? | Decisión y medida | Plan de corrección y fecha | Decide |
| --- | --- | --- | --- | --- | --- |
| [#] | [0 a 10] | [Sí/No] | [Rellenar] | [Rellenar] | [Rol] |

# Aprobación
| Rol | Nombre | Fecha |
| --- | --- | --- |
| Responsable de pruebas (realiza) | [Rellenar] | [dd/mm/aaaa] |
| Aprobación según PSM-02 §3.1 (SM-12) | [Rellenar] | [dd/mm/aaaa] |
| CEO (solo con gravedad 7,0 o más) | [Rellenar] | [dd/mm/aaaa] |
