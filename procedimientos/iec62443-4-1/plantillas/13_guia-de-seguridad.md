| Código | Título | Versión | Fecha | Autor | Aprobado por |
| --- | --- | --- | --- | --- | --- |
| Plantilla 13 | Guía de seguridad | [x.y] | [dd/mm/aaaa] | EXXN | [Rellenar] |

> Instrucción (se borra al aprobar): se escribe con el producto ya diseñado (plantilla 07) y con su contexto y modelo de amenazas (plantilla 03). Cada capítulo cumple un requisito SG y se redacta con datos del producto; un punto que no aplica se deja con «No aplica» y su motivo. Debe poder leerla un instalador o un proveedor de servicios del cliente.

**Producto:** [nombre] · **Versión del producto a la que se refiere:** [versión] · **Fin de soporte:** [dd/mm/aaaa]

# Defensa en profundidad del producto (SG-1)
| Punto | Contenido |
| --- | --- |
| a) Capacidades de seguridad y su papel en la defensa en profundidad | [De la plantilla 07, sección 3] |
| b) Amenazas que cubre la estrategia, e incluso las que quedan sin cubrir | [Del modelo de amenazas, plantilla 04] |
| c) Medidas que debe aplicar el usuario ante los riesgos conocidos, incluidos los del código heredado o de terceros | [Rellenar] |
| Medidas compensatorias (requisitos cumplidos con una medida del entorno, IEC 62443-4-2 CCSC 2) | [Cada una con su requisito] |

# Medidas esperadas en el entorno (SG-2)
Lo que debe proporcionar la instalación, según el contexto de la plantilla 03, más las medidas que salgan de la gestión de defectos (PDM-01 §5).

| Medida | Motivo |
| --- | --- |
| [Aislamiento de red, acceso físico, segmentación, protección de puertos de depuración…] | [Rellenar] |

# Endurecimiento (SG-3)
| Punto | Contenido |
| --- | --- |
| a) Integrar el producto, con sus componentes de terceros, en su contexto | [Rellenar] |
| b) Integrar sus APIs y protocolos con las aplicaciones del usuario | [Rellenar] |
| c) Aplicar y mantener la defensa en profundidad | [Rellenar] |
| d) Configuración y uso de cada opción de seguridad | Apartado 3.1 |
| e) Herramientas de administración, supervisión, gestión de incidentes y evaluación | [Rellenar] |
| f) Tareas periódicas de mantenimiento, incluidas las actualizaciones (PSUM-01) | [Rellenar] |
| g) Cómo notificar incidentes a la empresa | Instrucciones para notificar (plantilla 14, sección 2) |
| h) Buenas prácticas de mantenimiento y administración | [Rellenar] |

## Opciones de seguridad (SG-3 d)
Una fila por cada opción de seguridad del producto.

| Opción | Papel en la defensa en profundidad | Valores y valor por defecto; efecto en seguridad y en el trabajo | Cómo fijarla, cambiarla o borrarla |
| --- | --- | --- | --- |
| [Rellenar] | [Rellenar] | [Rellenar] | [Rellenar] |

# Retirada segura (SG-4)
| Punto | Contenido |
| --- | --- |
| a) Cómo retirar el producto de su entorno | [Rellenar] |
| b) Referencias y datos de configuración que quedan en otros equipos, servidores o listas de acceso, y cómo quitarlos | [Rellenar] |
| c) Cómo borrar de forma segura los datos guardados, incluidas claves y credenciales | [Rellenar] |
| d) Cómo desechar el producto para que no se divulguen datos que no se pudieron borrar | [Rellenar] |

# Operación segura (SG-5)
| Punto | Contenido |
| --- | --- |
| a) Responsabilidades de usuarios y administradores: certificados y contraseñas, copias, registros y respuesta ante incidentes | [Rellenar] |
| b) Suposiciones sobre su comportamiento de las que depende la seguridad | [Rellenar] |

# Gestión de cuentas (SG-6)
| Punto | Contenido |
| --- | --- |
| a) Permisos y privilegios necesarios, en cuentas del sistema operativo, del sistema de control y de bases de datos | [Rellenar] |
| b) Cuentas por defecto y cómo cambiar sus nombres y contraseñas | [Rellenar] |

| Cuenta | Para qué sirve | Rol y permisos (IEC 62443-4-2, CR 2.1) | Valor por defecto | Cómo cambiarlo |
| --- | --- | --- | --- | --- |
| [Rellenar] | [Rellenar] | [Rellenar] | [Rellenar] | [Rellenar] |

# Soporte
Fecha de fin de soporte: [dd/mm/aaaa] (plantilla 05). Instrucciones para notificar incidentes y web de soporte: [dirección y URL].

# Revisión de la documentación (SG-7)
Se hace en la pull request de la plantilla documentacion.md (PSG-01 §4), que recoge las comprobaciones de cobertura, integración y prácticas seguras. Pull request: [#]. Cada error u omisión se abre como Issue (plantilla error_documentacion) y se cierra con su corrección: [números].
