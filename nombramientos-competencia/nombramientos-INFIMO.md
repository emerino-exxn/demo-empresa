| Código | Título | Versión | Fecha | Autor | Aprobado por |
| --- | --- | --- | --- | --- | --- |
| INFIMO-01 | Nombramientos y competencia de INFIMO | 1.0 | 18/12/2026 | EXXN | EM (responsable de producto), con revisión de JO |

**Producto:** INFIMO · **Versión del producto:** 1.0 (firmware 4.x)

## Nombramientos (SM-2)

Al nombrar a cada persona se le entregan las instrucciones para notificar problemas de seguridad (PDM-01 §2.2; INFIMO-14, apartado 2, en el repositorio de INFIMO). Su conformidad incluye haberlas recibido.

| Rol | Nombre | Responde de | Fecha y conformidad | Instrucciones para notificar recibidas |
| --- | --- | --- | --- | --- |
| Responsable de producto | EM | Proceso, requisitos, vulnerabilidades y publicación | 01/12/2026 · conforme | [Pendiente: fecha] |
| Ingeniero HW | HF | Diseño seguro del hardware e interfaces físicas | 01/12/2026 · conforme | [Pendiente: fecha] |
| Ingeniero SW/FW | MA | Diseño y codificación segura, SBOM y correcciones | 01/12/2026 · conforme | [Pendiente: fecha] |
| Responsable de pruebas | CIRCE, persona de contacto: [nombre y cargo] | Plan y ejecución de pruebas, registro de defectos | 01/12/2026 · conforme | [Pendiente: fecha] |
| Asesor de seguridad | JO | Apoyo y revisión en materia de seguridad | 01/12/2026 · conforme | [Pendiente: fecha] |
| Autorizados a firmar | [MA o JO: unificar con `claves-firma/autorizados.md`, que autoriza a MA] | Uso de las claves según PSM-06 | [fecha · conforme] | [Pendiente: fecha] |

Nadie aprueba su propio trabajo ni prueba lo que ha diseñado o programado (SDLP §2).

## Independencia del responsable de pruebas (SVV-5, PSVV-01 §6)

| Comprobación | Respuesta | Evidencia |
| --- | --- | --- |
| 1. ¿Ha diseñado o programado el producto? | No | Contrato o pedido de servicios de evaluación con CIRCE: [referencia y fecha]. CIRCE recibe la unidad y la documentación para evaluarla (propuesta de ciberseguridad para CIRCE, cap. 1) |
| 2. ¿Depende del mismo jefe directo que algún desarrollador del producto? | No | CIRCE es otra entidad jurídica, sin relación jerárquica con EXXN |
| 3. ¿Está asignado formalmente a una función de calidad? | Sí | Su función en el contrato es la evaluación de la ciberseguridad de INFIMO |

**Cumple la condición: Sí** (respuesta 1 «No» y respuesta 2 «No»). CIRCE cumple además el nivel de organización independiente, por lo que puede hacer también la prueba de penetración (SVV-4) si su contrato la incluye (PSVV-01 §5).

## Competencia (SM-4)

Se evalúa a cada persona frente a la competencia de su rol (PSM-02 §4.1). La formación y experiencia acreditadas están en `registro-formacion.md`.

| Persona y rol | Competencia exigida (PSM-02 §4.1) | ¿Suficiente? | Si no: formación que falta, plazo y cómo se comprobará | Próxima evaluación |
| --- | --- | --- | --- | --- |
| EM, responsable de producto | IEC 62443, análisis de riesgos, gestión de vulnerabilidades | [Sí/No, con la evidencia] | [Rellenar] | 01/12/2027 |
| HF, ingeniero HW | Diseño seguro de HW, defensa en profundidad, depuración y arranque seguro, protección de claves; lógica programable: codificación segura y análisis estático, con ejercicio práctico | [Sí/No] | [Rellenar] | 01/12/2027 |
| MA, ingeniero SW/FW | Codificación segura, análisis estático, criptografía aplicada, modelado de amenazas, con ejercicio práctico | No | Curso de modelado de amenazas antes de 31/03/2027; se comprueba con el certificado (acta de la revisión anual 2026, acción 2) | 01/12/2027 |
| CIRCE, responsable de pruebas | Pruebas de seguridad, fuzzing, análisis de vulnerabilidades | [Sí, por su acreditación o experiencia como laboratorio: referencia] | | 01/12/2027 |
| JO, asesor de seguridad | IEC 62443-4-1 y 4-2, modelado de amenazas, revisión de diseños; certificaciones y años de experiencia | [Sí/No, con la evidencia] | [Rellenar] | 01/12/2027 |

## Aprobación

| Rol | Nombre | Fecha |
| --- | --- | --- |
| Responsable de producto (realiza y aprueba) | EM | [dd/mm/aaaa] |
| Revisión de otra persona | JO | [dd/mm/aaaa] |
