| Código | Título | Versión | Fecha | Autor | Aprobado por |
| --- | --- | --- | --- | --- | --- |
| Plantilla 09 | Plan de pruebas de seguridad | [x.y] | [dd/mm/aaaa] | EXXN | [Rellenar] |

> Instrucción (se borra al aprobar): se hace antes de probar. Los casos concretos y sus ejecuciones están en la plantilla 10. Los fallos se abren como Issues y se tratan según PDM-01.

**Producto:** [nombre] · **Versión del producto:** [versión]

# Cuándo y dónde se prueba
| Punto | Contenido |
| --- | --- |
| Pruebas que exige la ficha de alcance (plantilla 02) | [SVV-1, SVV-2, SVV-3, SVV-4 que aplican] |
| Entorno de pruebas, que reproduce el contexto de seguridad (plantilla 03) | [Rellenar] |
| Diferencias con el contexto de seguridad | [Rellenar o «Ninguna»; se repiten en cada informe] |
| Versión probada | La que se entrega, identificada por su hash |

# Pruebas y herramientas
Una fila por prueba, con la herramienta o método que la hace (PSVV-01 §2 a §4). Todo requisito de seguridad tiene al menos una prueba y toda mitigación del modelo de amenazas, dos: que funciona y un intento de saltársela (plantilla 10).

| Prueba | Qué se hace | Herramienta o método | Interfaces o elementos cubiertos |
| --- | --- | --- | --- |
| SVV-1 a) Funcionales | Al menos una por requisito | [Rellenar] | [Rellenar] |
| SVV-1 b) Rendimiento y escalabilidad | Funciones de seguridad con la carga máxima prevista | [Rellenar] | [Rellenar] |
| SVV-1 c) Límites, estrés y entradas mal formadas | Valores en y fuera de los límites, ráfagas, mensajes truncados | [Rellenar] | [Rellenar] |
| SVV-2 Mitigaciones | Funciona como se diseñó e intento de saltársela; cada capa si hay varias | [Rellenar] | [IDs de amenazas] |
| SVV-3 a) Casos de abuso y entradas mal formadas | En todas las interfaces externas y protocolos con herramienta | [Por ejemplo, fuzzing] | [Rellenar] |
| SVV-3 b) Superficie de ataque | Vías de entrada y salida, permisos débiles, puertos, servicios con privilegios | [Rellenar] | [Rellenar] |
| SVV-3 c) Escaneo de vulnerabilidades conocidas (caja negra) | Desde fuera, en todas las interfaces de red | [Rellenar] | [Rellenar] |
| SVV-3 d) Composición de los binarios | Todos los ejecutables, incluido el firmware (sección 4) | [Rellenar] | [Rellenar] |
| SVV-3 e) Gestión de recursos en ejecución | Fugas de memoria, recursos sin liberar, agotamiento, memoria compartida sin autenticar | [Rellenar] | [Rellenar] |

**Fuente de vulnerabilidades (SVV-3):** NVD, consultada o actualizada en la herramienta el mismo día de la prueba; la fecha se anota en cada informe.

# Composición de los binarios (SVV-3 d)
Se analiza siempre el binario entregado, o el fichero del que se genera en la misma compilación. El resultado se contrasta con la SBOM (plantilla 08). Si una herramienta no cubre alguno de los cuatro puntos en un tipo de binario, se indica otro método sobre el binario, aprobado por el asesor de seguridad.

| Debe detectar | Binario o tipo | Herramienta o método | Aprobado por el asesor |
| --- | --- | --- | --- |
| 1) Vulnerabilidades conocidas en los componentes | [Rellenar] | [Rellenar] | [Si es método alternativo] |
| 2) Enlace con bibliotecas vulnerables | [Rellenar] | [Rellenar] | [Si es método alternativo] |
| 3) Incumplimiento de reglas de seguridad (PSI-01) | [Rellenar] | [Rellenar] | [Si es método alternativo] |
| 4) Ajustes de compilación peligrosos | [Rellenar] | [Rellenar] | [Si es método alternativo] |

# Pruebas de penetración (SVV-4)
| Punto | Contenido |
| --- | --- |
| ¿Se hace? | [Sí / No. Si no, motivo y aprobación del CEO (PSM-05 §3.2)] |
| Quién (organización independiente, con conocimiento de este tipo de producto) | [Rellenar] |
| Alcance: producto, interfaces, defensa en profundidad y documentación de usuario | [Rellenar] |
| Método: manual, herramientas o ambos | [Rellenar] |
| Informe: método, hallazgos, cómo reproducirlos y gravedad | Confidencial (PSM-03 §3.6) |

# Independencia de quien prueba (SVV-5)
Los niveles y la condición del responsable de pruebas están en PSVV-01 §6; la comprobación para este producto, en la plantilla 01.

| Prueba | Independencia exigida | Quién la hace | Cumple |
| --- | --- | --- | --- |
| SVV-1 y SVV-2 | Departamento independiente | [Rellenar] | [Sí/No] |
| SVV-3 | Persona independiente | [Rellenar] | [Sí/No] |
| SVV-4 | Departamento u organización independiente | [Rellenar] | [Sí/No] |

Los asistentes de inteligencia artificial no aportan independencia: cuenta la persona que ejecuta y firma.
