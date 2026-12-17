| Código | Título | Versión | Fecha | Autor | Aprobado por |
| --- | --- | --- | --- | --- | --- |
| Plantilla 00 | Índice de plantillas | [x.y] | [dd/mm/aaaa] | EXXN | [Rellenar] |

# Qué son estas plantillas
Las plantillas ayudan a rellenar, para cada producto, todo lo que IEC 62443-4-1 pide que quede por escrito. **No son obligatorias**: lo obligatorio son los procedimientos de la serie SDLP. Quien no las use debe poder demostrar lo mismo con otros documentos.

No forman parte de la serie SDLP, ninguno de sus procedimientos las cita y el índice del SDLP (§5) no las incluye, por ser documentos de un producto concreto. Por eso se identifican por su número y su título, y no llevan código con prefijo.

# Cómo se usan
- **Un registro es una copia de la plantilla.** El registro se identifica con el producto y el número de la plantilla, por ejemplo «INFIMO-05».
- **Cabecera común:** código, título, versión, fecha, autor y aprobado por. El autor es siempre EXXN. Quien aprueba lo fija la matriz de PSM-02 §3.1.
- **Dónde se guarda:** los registros que cada procedimiento manda al repositorio de la empresa (plantillas 01, 17, 18, 19, 20 y 21), con acceso restringido los que llevan datos personales, claves o información del entorno (01, 17, 18 y 21). Las demás, al repositorio del producto.
- **Informe de penetración:** no tiene plantilla; se guarda en el repositorio del producto con acceso restringido (PSVV-01 §7).
- **Campos entre corchetes:** se rellenan. Los párrafos que empiezan por «Instrucción» se borran antes de aprobar.
- **Nada se borra:** un punto que no aplica se deja con «No aplica» y su motivo.
- **Problemas, huecos y acciones:** se abren como Issues de GitHub y en el documento solo se anota su número.
- **Referencias:** a otros documentos, siempre por código de procedimiento y apartado (por ejemplo, PSM-02 §3.1) o por número de plantilla.

# Lista de plantillas
| Nº | Plantilla | Formato | Procedimiento | Requisitos 4-1 | Cuándo |
| --- | --- | --- | --- | --- | --- |
| 01 | Nombramientos y competencia | Word | PSM-02, PSVV-01 §6 | SM-2, SM-4, SVV-5 | Antes del proyecto |
| 02 | Ficha de alcance | Excel | PSM-05 §3.2 | SM-3, SM-5 | Al abrir un proyecto o cambio |
| 03 | Contexto de seguridad y modelo de amenazas | Word | PSR-01 §2 y §3 | SR-1, SR-2 | Tras la ficha de alcance |
| 04 | Registro de amenazas | Excel | PSR-01 anexo A | SR-2 | Con la plantilla 03 |
| 05 | Especificación de requisitos de seguridad | Word | PSR-01 §4 y §5 | SR-3, SR-4, SR-5, SM-1 f | Tras la plantilla 03 |
| 06 | Requisitos, catálogo 4-2 y trazabilidad | Excel | PSR-01 anexo B, PSM-01 §5 | SR-3, SR-4, SM-1 b | Con la plantilla 05 y durante todo el proyecto |
| 07 | Diseño seguro | Word | PSD-01 | SD-1 a SD-4 | Antes de implementar |
| 08 | Componentes externos (SBOM) | Excel | PSM-04, PSUM-01 §4 | SM-9, SM-10, SUM-3 | Al incorporar un componente y en cada versión |
| 09 | Plan de pruebas de seguridad | Word | PSVV-01 | SVV-1 a SVV-5 | Antes de probar |
| 10 | Casos y ejecuciones de pruebas | Excel | PSVV-01, PSM-01 §7 | SVV-1 a SVV-3, SM-1 d | Al diseñar y ejecutar las pruebas |
| 11 | Integridad y entregas | Excel | PSM-05 §4 | SM-6 | En cada entrega y al cambiar un fichero |
| 12 | Instrucción de grabación y carga de claves | Word | PSM-03 §3.4, PSM-06 | SM-7, SM-8 | Antes de fabricar |
| 13 | Guía de seguridad | Word | PSG-01 | SG-1 a SG-7 | Antes de publicar cada versión |
| 14 | Gestión de vulnerabilidades del producto | Word | PDM-01, PSUM-01 | DM-1, DM-5, CRA art. 14 | Antes del soporte |
| 15 | Comprobación antes de publicar | Word | PSM-05 §5 | SM-11, SM-12 | En cada versión y parche |
| 16 | Cualificación y aviso de un parche | Word | PSUM-01, PDM-01 §6 | SUM-1, SUM-2, DM-5 | En cada parche |
| 17 | Claves de firma y registro de firmas | Excel | PSM-06 | SM-8 | Al crear una clave y en cada firma |
| 18 | Entorno de desarrollo | Excel | PSM-03 | SM-7 | Al incorporar equipos, asistentes y accesos |
| 19 | Lista de productos y partes | Word | PSM-05 §3.1 | SM-3 | Al crear o retirar un producto |
| 20 | Acta de la revisión anual | Word | PSM-05 §6 | SM-1, SM-13, DM-6 | Una vez al año |
| 21 | Registro de compilación y grabación | Excel | PSM-03 §3.3 y §3.4 | SM-7 | En cada compilación y grabación |

Las plantillas 17 a 20 son nuevas: recogen registros que los procedimientos exigen y que no tenían plantilla. La 21 sale de dividir la 11, porque sus registros van a repositorios distintos.

# Plantillas de GitHub
Las revisiones que los procedimientos registran en una pull request o en una Issue usan las plantillas de la carpeta .github del repositorio de cada producto. La carpeta se copia en la raíz del repositorio de cada producto con el nombre «.github». El repositorio de la empresa no tiene plantillas de pull request: sus documentos se revisan con la regla general de PSM-02 §3.1.

| Fichero | Uso | Procedimiento |
| --- | --- | --- |
| PULL_REQUEST_TEMPLATE/requisitos.md | Revisión de la especificación (plantillas 05 y 06), con las cuatro disciplinas | PSR-01 §5 (SR-5) |
| PULL_REQUEST_TEMPLATE/modelo_amenazas.md | Revisión del modelo (plantillas 03 y 04), también la anual | PSR-01 §3.2 (SR-2) |
| PULL_REQUEST_TEMPLATE/diseno.md | Revisión del diseño (plantilla 07) | PSD-01 §5 (SD-3) |
| PULL_REQUEST_TEMPLATE/codigo.md | Revisión de cada cambio de código, esquemas, placas o lógica programable | PSI-01 §2.3 (SI-1) |
| PULL_REQUEST_TEMPLATE/documentacion.md | Revisión de la guía y los manuales (plantilla 13) | PSG-01 §4 (SG-7) |
| ISSUE_TEMPLATE/problema_seguridad.yml | Registro de cada problema de seguridad | PDM-01, PSUM-01 §6 |
| ISSUE_TEMPLATE/error_documentacion.yml | Errores y omisiones de la documentación | PSG-01 §4 (SG-7) |

# Orden de trabajo
Ficha de alcance (02) → contexto y modelo de amenazas (03) y registro de amenazas (04) → especificación (05) y requisitos (06) → diseño (07) → plan de pruebas (09) y casos (10) → integridad y entregas (11), con el registro de compilación y grabación (21) → guía de seguridad (13) → comprobación antes de publicar (15). La 01 se hace antes de empezar, y la 08 y la 12 cuando el diseño ya tiene componentes y claves.
