| Código | Título | Versión | Fecha | Autor | Aprobado por |
| --- | --- | --- | --- | --- | --- |
| Plantilla 05 | Especificación de requisitos de seguridad | [x.y] | [dd/mm/aaaa] | EXXN | [Rellenar] |

> Instrucción (se borra al aprobar): los requisitos uno a uno están en la plantilla 06, que es a la vez el anexo B de PSR-01 y la matriz de trazabilidad. Esta plantilla recoge el resto de la especificación y es la que se revisa en la pull request (SR-5).

**Producto o función:** [nombre] · **Versión del producto:** [versión]

# Alcance y límites (SR-4)
| Alcance | Contenido |
| --- | --- |
| Físico: placas, carcasa, puertos | [Rellenar] |
| Lógico: software, firmware, servicios, interfaces | [Rellenar] |
| Fuera de alcance, con motivo | [Rellenar] |

# Nivel de seguridad de capacidad (SL-C)
Tipo de componente según IEC 62443-4-2: [dispositivo embebido / equipo anfitrión / dispositivo de red / aplicación software].

| Requisito fundamental (FR) | SL-C objetivo | Justificación |
| --- | --- | --- |
| FR 1 Control de identificación y autenticación | [1 a 4] | [Rellenar] |
| FR 2 Control de uso | [1 a 4] | [Rellenar] |
| FR 3 Integridad del sistema | [1 a 4] | [Rellenar] |
| FR 4 Confidencialidad de los datos | [1 a 4] | [Rellenar] |
| FR 5 Flujo de datos restringido | [1 a 4] | [Rellenar] |
| FR 6 Respuesta oportuna a eventos | [1 a 4] | [Rellenar] |
| FR 7 Disponibilidad de recursos | [1 a 4] | [Rellenar] |

El mismo valor se pone en la hoja «Configuración» de la plantilla 06, que calcula con él los requisitos de IEC 62443-4-2 exigidos.

# Requisitos en todo el ciclo de vida (SR-3)
Los requisitos incluyen los técnicos (por ejemplo, complejidad de contraseñas) y los de uso del negocio (datos sensibles, autorizaciones, separación de funciones). Como mínimo cada momento define lo siguiente (PSR-01 §4):

| Momento | Mínimo que se define | Requisitos (ID de la plantilla 06) |
| --- | --- | --- |
| Instalación | Privilegios necesarios, opciones de seguridad y eliminación de contraseñas por defecto | [IDs] |
| Operación | Privilegios necesarios y opciones de seguridad | [IDs] |
| Mantenimiento | Privilegios necesarios, opciones de seguridad y actualizaciones | [IDs] |
| Retirada | Acciones al dejar de usarlo: borrar datos sensibles y claves | [IDs] |

# Periodo de soporte (SM-1 f)
| Dato | Contenido |
| --- | --- |
| Fecha de comercialización | [dd/mm/aaaa] |
| Fecha de fin de soporte | [dd/mm/aaaa] |
| Si es menos de cinco años: justificación del uso previsto | [Rellenar o «No aplica»] |

La fecha se repite en la guía de seguridad (plantilla 13).

# Revisión (SR-5)
La revisión se hace en la pull request de la plantilla requisitos.md. Ella recoge las cuatro disciplinas que participan y las comprobaciones de PSR-01 §5, y la pull request aprobada es el registro. Pull request: [#].
