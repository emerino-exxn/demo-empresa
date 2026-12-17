| Código | Título | Versión | Fecha | Autor | Aprobado por |
| --- | --- | --- | --- | --- | --- |
| Plantilla 07 | Diseño seguro | [x.y] | [dd/mm/aaaa] | EXXN | [Rellenar] |

> Instrucción (se borra al aprobar): se hace con el contexto de seguridad, el modelo de amenazas y los requisitos ya aprobados (plantillas 03, 05 y 06). Se revisa en una pull request antes de implementar.

**Producto:** [nombre] · **Versión del producto:** [versión]

# Diagrama y límites de confianza (SD-1)
[Insertar diagrama de bloques con todos los componentes, también los de terceros, y los límites de confianza marcados.]

# Interfaces (SD-1)
Lista de todas las interfaces, externas e internas, físicas y lógicas. Las iguales pueden ir en una fila. Después, una ficha por cada una (PSD-01 §3).

| Interfaz | Nombre | Externa / interna | Física / lógica |
| --- | --- | --- | --- |
| IF-01 | [Rellenar] | [Rellenar] | [Rellenar] |

## Ficha de la interfaz IF-[nn]
| Punto | Contenido |
| --- | --- |
| a) Accesibilidad | [Externa, interna o ambas] |
| b) Contexto de seguridad | [Qué protege el entorno y qué vulnerabilidades introduce, según la plantilla 03] |
| c) Usuarios y activos | [Quién la usa y a qué activos da acceso, directa o indirectamente] |
| d) Límite de confianza | [Si el acceso lo cruza] |
| e) Consideraciones | [Supuestos, limitaciones y amenazas aplicables] |
| f) Roles y permisos | [Lo necesario para usarla y llegar a los activos] |
| g) Protecciones | [Mecanismos, medidas compensatorias, validación de entradas, gestión de salidas y errores] |
| h) Terceros | [Productos de terceros que la implementan y su seguridad] |
| i) Documentación de uso | [Solo si es externa: dónde se explica cómo usarla] |
| j) Mitigación | [Cómo mitiga las amenazas del modelo (IDs de la plantilla 04)] |

# Defensa en profundidad (SD-2)
Cada capa se diseña suponiendo que la anterior puede haber sido superada. Las filas son orientativas: la que se quita lleva el motivo, y se pueden añadir otras (PSD-01 §4).

| Capa | Responsabilidad | Mecanismo | Amenazas que cubre |
| --- | --- | --- | --- |
| Entorno de instalación | Limitar el acceso físico y de red | [Rellenar] | [IDs] |
| Acceso físico al equipo | Dificultar la manipulación y la depuración | [Rellenar] | [IDs] |
| Arranque y firmware | Ejecutar solo software íntegro | [Rellenar] | [IDs] |
| Comunicaciones | Proteger los datos y órdenes en tránsito | [Rellenar] | [IDs] |
| Control de acceso | Identificar y autorizar usuarios y equipos | [Rellenar] | [IDs] |
| Datos y claves | Proteger secretos y configuración | [Rellenar] | [IDs] |
| Registro de eventos | Permitir detectar e investigar | [Rellenar] | [IDs] |

# Buenas prácticas de diseño seguro (SD-4)
| Práctica | Cómo se ha aplicado, o excepción justificada |
| --- | --- |
| Mínimo privilegio | [Rellenar] |
| Componentes probados | [Rellenar] |
| Simplicidad | [Rellenar] |
| Patrones de diseño seguro | [Rellenar] |
| Reducir la superficie de ataque | [Rellenar] |
| Límites de confianza documentados | [Rellenar] |
| Depuración cerrada: puertos, conectores y trazas | [Eliminados en producción, o documentados con su protección] |

# Revisión del diseño (SD-3)
La revisión se hace en la pull request de la plantilla diseno.md (PSD-01 §5), que recoge las comprobaciones. Entre ellas, que las medidas de seguridad no impiden las funciones esenciales del producto (CCSC 1 de IEC 62443-4-2). Pull request: [#]. Problemas encontrados: Issues [números]. Cada requisito se enlaza con su elemento de diseño en la plantilla 06.
