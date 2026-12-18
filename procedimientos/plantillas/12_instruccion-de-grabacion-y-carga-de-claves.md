| Código | Título | Versión | Fecha | Autor | Aprobado por |
| --- | --- | --- | --- | --- | --- |
| Plantilla 12 | Instrucción de grabación y carga de claves | [x.y] | [dd/mm/aaaa] | EXXN | [Rellenar] |

> Instrucción (se borra al aprobar): se hace antes de fabricar. El registro por número de serie va en la hoja «Grabación» de la plantilla 21. La aprueba el responsable de producto (PSM-02 §3.1, SM-7).

**Producto:** [nombre] · **Versión del producto:** [versión]

# Alcance
| Punto | Valor |
| --- | --- |
| Producto y modelos | [Rellenar] |
| Quién fabrica o monta | [La empresa o el tercero contratado] |
| Lugar y equipos de grabación, con acceso restringido | [Rellenar] |
| Personas autorizadas, por el responsable de producto | [Nombres] |

# Pasos
| Paso | Acción | Comprobación y registro |
| --- | --- | --- |
| 1 | Obtener el firmware publicado de [ubicación] | Se verifica su integridad ([hash o firma]) frente al registro de entregas (plantilla 11) |
| 2 | Grabar el firmware con [herramienta] | Nº de serie, versión y hash en la plantilla 21, hoja «Grabación» |
| 3 | Cargar las claves y certificados del equipo: [cuáles; nunca claves de firma de código] | Identificador de la clave o certificado, sin su valor |
| 4 | Dejar los valores de fábrica: [sin contraseñas por defecto compartidas] | [Rellenar] |
| 5 | Comprobar que sale sin accesos de desarrollo: puertos de depuración cerrados (plantilla 07, sección 5), cuentas de prueba eliminadas | Resultado en la plantilla 21 |

# Claves
Las claves privadas de firma de código no se cargan en los equipos y se custodian según PSM-06. Lo mismo vale para la clave de la autoridad de certificación que emite certificados para los equipos, si la hay.

| Punto | Valor |
| --- | --- |
| Claves o certificados por equipo: tipo, cómo se generan y dónde se guardan | [Rellenar] |
| Raíces de confianza del proveedor (IEC 62443-4-2, CR 3.12) | [Cómo se cargan, o «No aplica»] |
| Raíces de confianza del propietario (IEC 62443-4-2, CR 3.13) | [Cómo puede cargarlas el cliente, o «No aplica»] |

# Fabricación por un tercero
Si fabrica o monta un tercero, el contrato le exige estas mismas medidas y la empresa verifica su cumplimiento con su registro de grabación (PSM-03 §3.4). Contrato: [referencia, o «No aplica»].
