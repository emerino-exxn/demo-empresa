# Inventario de equipos y asistentes de IA (PSM-03 §3.1 y §4)

Una fila por equipo de la empresa usado en el desarrollo, la compilación, la firma, la grabación o las pruebas. La comprobación se hace al dar de alta el equipo y en la revisión anual.

## Equipos

| Equipo | Uso | Responsable | Disco cifrado | Clave de recuperación guardada aparte | Cuenta propia, sin permisos de administrador | Antimalware, cortafuegos, actualizado y bloqueo de pantalla | Última comprobación |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [Identificador] | Desarrollo (EM) | EM | [Sí/No] | [Sí/No] | [Sí/No] | [Sí/No] | [dd/mm/aaaa] |
| [Identificador] | Desarrollo (HF) | HF | | | | | |
| [Identificador] | Desarrollo (MA) | MA | | | | | |
| [Identificador] | Desarrollo (JO) | JO | | | | | |
| [Identificador] | Máquina de compilación dedicada (PSM-03 §3.3) | [Rellenar] | | | | | |
| [Identificador] | Equipo de firma designado (PSM-06) | [Rellenar] | | | | | |
| [Identificador] | Equipo de grabación de fábrica (PSM-03 §3.4) | [Rellenar] | | | | | |

**Cómo se obtiene la evidencia:** en Windows, captura de BitLocker («Cifrado de unidad BitLocker: activado»), de Seguridad de Windows (antivirus y cortafuegos activos, actualizaciones al día), de la cuenta de usuario sin administrador y del bloqueo de pantalla; se guardan en `certificacion/evidencias/entorno/`.

## Asistentes de inteligencia artificial

| Asistente | Plan y versión | Cuenta de empresa autorizada | Datos excluidos del entrenamiento | Evidencia del ajuste | Sin acceso a claves de firma, HSM ni equipos de producción | Fecha |
| --- | --- | --- | --- | --- | --- | --- |
| [Cada asistente usado: nombre] | [Plan de empresa y versión] | [Sí/No] | [Por contrato o por ajuste] | [Captura del ajuste en `certificacion/evidencias/entorno/`] | [Sí/No] | [dd/mm/aaaa] |
