| Código | Título | Versión | Fecha | Autor | Aprobado por |
| --- | --- | --- | --- | --- | --- |
| Plantilla 01 | Nombramientos y competencia | [x.y] | [dd/mm/aaaa] | EXXN | [Rellenar] |

# Nombramientos (SM-2)
**Producto:** [nombre] · **Versión del producto:** [versión]

Se completa antes de empezar el proyecto y se actualiza cuando cambia alguna persona. Al nombrar a cada una se le entregan las instrucciones para notificar problemas de seguridad (PDM-01 §2.2); su conformidad incluye haberlas recibido.

| Rol | Nombre | Responde de | Fecha y conformidad |
| --- | --- | --- | --- |
| Responsable de producto | [Rellenar] | Proceso, requisitos, vulnerabilidades y publicación | [fecha y conformidad] |
| Ingeniero HW | [Rellenar] | Diseño seguro del hardware e interfaces físicas | [fecha y conformidad] |
| Ingeniero SW/FW | [Rellenar] | Diseño y codificación segura, SBOM y correcciones | [fecha y conformidad] |
| Responsable de pruebas | [Rellenar] | Plan y ejecución de pruebas, registro de defectos | [fecha y conformidad] |
| Asesor de seguridad | [Rellenar] | Apoyo y revisión en materia de seguridad | [fecha y conformidad] |
| Autorizados a firmar | [Rellenar] | Uso de las claves según PSM-06 | [fecha y conformidad] |

Un rol puede ser de varias personas y una persona puede tener varios roles, siempre que nadie apruebe su propio trabajo ni pruebe lo que ha diseñado o programado (SDLP §2). Quién realiza, revisa y aprueba cada requisito está en PSM-02 §3.1.

# Independencia del responsable de pruebas (SVV-5)
Condición de PSVV-01 §6, comprobada para este producto:

| Comprobación | Respuesta | Evidencia |
| --- | --- | --- |
| 1. ¿Ha diseñado o programado el producto? | [Sí/No] | [Rellenar] |
| 2. ¿Depende del mismo jefe directo que algún desarrollador del producto? | [Sí/No] | [Nombre del jefe directo] |
| 3. ¿Está asignado formalmente a una función de calidad? | [Sí/No] | [Rellenar] |

**Cumple la condición** si la respuesta 1 es «No» **y** la 2 es «No» o la 3 es «Sí». Cumple: [Sí/No].

Si no la cumple, SVV-1 y SVV-2 las hace otra persona de nivel «departamento independiente»: [nombre y motivo]. La prueba de penetración (SVV-4) la hace una organización independiente (PSVV-01 §5).

# Competencia (SM-4)
Se evalúa a cada persona frente a la competencia que exige su rol (PSM-02 §4.1). La experiencia previa se acepta como evidencia. Se reevalúa al cambiar de rol, al cambiar las herramientas o normas que usa y, al menos, una vez al año (PSM-02 §4).

## Evaluación
| Persona y rol | ¿Suficiente? | Si no: formación que falta, plazo y cómo se comprobará | Próxima evaluación |
| --- | --- | --- | --- |
| [Rellenar] | [Sí/No] | [Rellenar] | [dd/mm/aaaa] |
| [Rellenar] | [Sí/No] | [Rellenar] | [dd/mm/aaaa] |

## Registro de competencia y formación
Una fila por cada formación o experiencia acreditada (PSM-02 §4.3). La evidencia es el certificado, el test o el ejercicio práctico.

| Persona | Formación o experiencia | Fecha | Horas | Evidencia |
| --- | --- | --- | --- | --- |
| [Rellenar] | [Rellenar] | [dd/mm/aaaa] | [horas] | [Rellenar] |
| [Rellenar] | [Rellenar] | [dd/mm/aaaa] | [horas] | [Rellenar] |

# Aprobación
Registro en el repositorio de la empresa con acceso restringido, porque contiene datos personales (PSM-02 §5). Lo realiza y aprueba el responsable de producto y lo revisa otra persona (PSM-02 §3.1, nota 1). El registro es la pull request aprobada o, si se entrega como documento, su PDF firmado.

| Rol | Nombre | Fecha |
| --- | --- | --- |
| Responsable de producto (realiza y aprueba) | [Rellenar] | [dd/mm/aaaa] |
| Revisión de otra persona | [Rellenar] | [dd/mm/aaaa] |
