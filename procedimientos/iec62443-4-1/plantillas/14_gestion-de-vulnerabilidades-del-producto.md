| Código | Título | Versión | Fecha | Autor | Aprobado por |
| --- | --- | --- | --- | --- | --- |
| Plantilla 14 | Gestión de vulnerabilidades del producto | [x.y] | [dd/mm/aaaa] | EXXN | [Rellenar] |

> Instrucción (se borra al aprobar): esta plantilla recoge solo los datos del producto. Plazos, criterios y pasos son los de PDM-01 y PSUM-01 y no se copian aquí. Cada problema se registra como Issue privada con la etiqueta «seguridad».

**Producto:** [nombre] · **Versión del producto:** [versión]

# Recepción de notificaciones (DM-1)
| Punto | Valor |
| --- | --- |
| Buzón de seguridad (en 5 días laborables, Issue y acuse de recibo) | [dirección] |
| Personas que lo atienden, al menos dos | [nombre 1] · [nombre 2] |
| Clave pública para cifrar | [huella y dónde se publica] |
| Personas con acceso a las Issues de seguridad (las que PSM-02 asigna a DM-1 a DM-6) | [nombres] |
| Dónde se publican las instrucciones para notificar | Guía de seguridad (plantilla 13) y web: [URL] |

# Instrucciones para notificar
Se publican junto al buzón, en la documentación del producto y en la web, y se entregan a cada persona del equipo al nombrarla (PDM-01 §2.2).

| Punto | Contenido |
| --- | --- |
| a) Información que facilitar para poder validar | [Versión, descripción, pasos para reproducir y efecto] |
| b) Cómo se protege la confidencialidad | [Issues privadas; intercambio cifrado con la clave pública si se pide] |
| c) Qué comunicación recibe quien notifica | [Acuse de recibo, resultado de la revisión en 10 días laborables y aviso antes de publicarlo] |
| d) Plazo para notificar internamente un problema en una versión publicada | [El mismo día laborable] |
| e) Vulnerabilidades de componentes de terceros halladas internamente | [Se notifican al proveedor y no se divulgan antes que él, salvo que ya sean públicas] |

# Versiones con soporte
| Versión | Fecha de publicación | Fin de soporte | Observaciones |
| --- | --- | --- | --- |
| [Rellenar] | [dd/mm/aaaa] | [dd/mm/aaaa] | [Rellenar] |

# Avisos a los usuarios (DM-5)
| Punto | Valor |
| --- | --- |
| Lista de correo de clientes, integradores y propietarios | [referencia] |
| Web de soporte | [URL] |

# Notificación a las autoridades (CRA, artículo 14)
Solo si el producto se comercializa en la Unión Europea (PDM-01 §7).

| Punto | Valor |
| --- | --- |
| ¿Se comercializa en la UE? | [Sí/No] |
| Estados miembros donde está disponible (se usa en la alerta temprana) | [lista] |
| Suplente del responsable de producto, designado por escrito | [nombre y fecha de designación] |
| Cuenta en la plataforma única de notificación de ENISA | [referencia] |

# Componentes de los que depende (SUM-3)
La tabla de compatibilidad con las actualizaciones de sistemas operativos y plataformas está en la plantilla 08, hoja «Compatibilidad».
