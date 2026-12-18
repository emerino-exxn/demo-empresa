| Código | Título | Versión | Fecha | Autor | Aprobado por |
| --- | --- | --- | --- | --- | --- |
| Plantilla 03 | Contexto de seguridad y modelo de amenazas | [x.y] | [dd/mm/aaaa] | EXXN | [Rellenar] |

> Instrucción (se borra al aprobar): se hace tras la ficha de alcance (plantilla 02). Las amenazas se registran una por fila en la plantilla 04; aquí solo se describe el modelo. Si un punto no aplica, se escribe «No aplica» y el motivo.

**Producto:** [nombre] · **Versión del producto:** [versión]

# Contexto de seguridad (SR-1)
Requisitos mínimos del entorno y supuestos necesarios para alcanzar el nivel de seguridad del producto (PSR-01 §2).

| Punto | Qué se anota | Contenido |
| --- | --- | --- |
| a) Ubicación en la red | Red y zona donde se instala y con qué se comunica | [Rellenar] |
| b) Seguridad del entorno | Protecciones físicas y lógicas del lugar. Si se necesita seguridad física, se dice | [Rellenar] |
| c) Aislamiento | Si la red está aislada y cómo se conecta con otras | [Rellenar] |
| d) Impacto potencial | Qué puede pasar si el producto falla o es atacado (personas, producción, equipos) | [Rellenar] |
| Supuestos y reparto | Qué se da por cierto y qué protege el entorno frente a lo que protege el producto | [Rellenar] |
| Lo que el diseño espera del entorno | Medidas que el diseño (plantilla 07) da por existentes. De aquí las toma la guía de seguridad (plantilla 13, capítulo 2) | [Rellenar] |

# Modelo de amenazas (SR-2)
Ajustado al alcance del trabajo en curso. En un cambio se indica qué partes afecta y se actualizan (PSR-01 §3). Las amenazas se identifican con STRIDE.

| Punto | Qué se anota | Contenido |
| --- | --- | --- |
| a) Flujos de información | Cómo circula, por tipo: órdenes, configuración, credenciales, claves, firmware, registros | [Rellenar, con diagrama] |
| b) Límites de confianza | Dónde cambia quién puede acceder o en qué se confía | [Rellenar] |
| c) Procesos | Tareas y programas que tratan la información | [Rellenar] |
| d) Almacenes de datos | Memorias, ficheros y elementos seguros | [Rellenar] |
| e) Entidades externas | Usuarios, equipos y servicios que interactúan | [Rellenar] |
| f) Protocolos | Internos y externos | [Rellenar] |
| g) Puertos físicos externos | Todos los accesibles desde fuera, incluidos los de depuración | [Rellenar] |
| h) Conexiones de la placa | JTAG, conectores de depuración y otros puntos que permitan atacar el hardware | [Rellenar] |
| i) Vectores de ataque | Por dónde se puede atacar, incluido el hardware | [Rellenar] |
| j) Amenazas y gravedad | Cada amenaza con su CVSS 4.0 | Plantilla 04 |
| k) Mitigación o decisión | Qué se hace con cada amenaza | Plantilla 04 |
| l) Problemas de seguridad | Los detectados al hacer o revisar el modelo | Issues: [números] |
| m) Dependencias externas | Controladores y aplicaciones de terceros enlazados en el producto | Plantilla 08 |

# Revisión y mantenimiento
El equipo de desarrollo revisa el modelo y confirma que es correcto y que lo entiende, en la pull request de la plantilla modelo_amenazas.md (PSM-01 §4). En productos publicados se revisa al menos una vez al año, y ante amenazas nuevas aunque el diseño no cambie. La fecha de la última revisión está en la plantilla 04 y se actualiza en cada revisión (PSR-01 §3.2).

# Aprobación
Pull request de la plantilla de modelo de amenazas. La realizan los ingenieros HW y SW/FW y la aprueba el responsable de producto (PSM-02 §3.1, SR-1 y SR-2).

| Rol | Nombre | Fecha |
| --- | --- | --- |
| Realiza | [Rellenar] | [dd/mm/aaaa] |
| Aprueba | [Rellenar] | [dd/mm/aaaa] |
