| Código | Título | Versión | Fecha | Autor | Aprobado por |
| --- | --- | --- | --- | --- | --- |
| Plantilla 16 | Cualificación y aviso de un parche | [x.y] | [dd/mm/aaaa] | EXXN | [Rellenar] |

> Instrucción (se borra al aprobar): uno por parche. La cualificación la hace el responsable de pruebas y la aprueba el responsable de producto; el aviso, quien indique PSM-02 §3.1 para DM-5, tras la revisión del asesor de seguridad.

**Producto:** [nombre] · **Parche:** [nombre y versión] · **Issues que corrige:** [números] · **Origen:** [propio / proveedor de un componente / plataforma de la que depende]

# Cualificación (SUM-1)
Ningún parche se publica ni se recomienda sin cualificar (PSUM-01 §2).

| Comprobación | Pruebas hechas (plantilla 10) | Resultado | Persona y fecha |
| --- | --- | --- | --- |
| 1. Corrige lo previsto: la prueba que demostraba el problema ya no falla | [Rellenar] | [Rellenar] | [Rellenar] |
| 2. No introduce regresiones: plan de pruebas con lo afectado, funcionales y de comunicación; la defensa en profundidad no se debilita | [Rellenar] | [Rellenar] | [Rellenar] |
| 3. No contradice restricciones operativas, de seguridad funcional o legales (por ejemplo, tiempo de reinicio) | [Rellenar] | [Rellenar] | [Rellenar] |

# Plazo de entrega (SUM-5)
El plazo cuenta desde que se fija la gravedad (PDM-01 §4) e incluye entregar y cualificar el parche.

| Punto | Valor |
| --- | --- |
| Gravedad CVSS 4.0 y fecha en que se fijó | [Rellenar] |
| Plazo máximo (PSUM-01 §6) y fecha límite | [Rellenar] |
| ¿Explotada activamente? (plazo de 30 días) | [Sí/No] |
| Plazo acortado o alargado, con motivo y asesor de seguridad | [Rellenar, o «No aplica»] |
| Factores considerados: impacto, si es público, exploits publicados, equipos instalados afectados, medida alternativa eficaz | [Issue donde constan] |
| Fecha de entrega | [dd/mm/aaaa] |

# Aviso de actualización (SUM-2)
| Punto | Contenido |
| --- | --- |
| a) Versiones a las que se aplica | [Rellenar] |
| b) Cómo aplicarlo, manual y automatizado si el producto lo permite | [Rellenar] |
| c) Efectos de aplicarlo, incluido si hay que reiniciar | [Rellenar] |
| d) Cómo comprobar que se ha aplicado: versión instalada y firma | [Rellenar] |
| e) Riesgos de no aplicarlo y medidas alternativas | [Rellenar] |

# Aviso de seguridad (DM-5)
Va junto con el aviso anterior y por los mismos canales: correo y web de soporte. Quien notificó el problema lo recibe antes de su publicación (PDM-01 §6).

| Punto | Contenido |
| --- | --- |
| a) Descripción del problema, CVSS 4.0 y versiones afectadas | [Rellenar] |
| b) Solución y actualización que la instala | [Rellenar] |
| Medidas compensatorias, si se aplaza o no se corrige | [Rellenar, o «No aplica»] |
| Revisión del asesor de seguridad (consta en la Issue) | [nombre y fecha] |

# Entrega (SUM-4)
Mecanismo de integridad según PSM-05 §4 y registro en la plantilla 11, hoja «Entregas»: [referencia de la entrega].
