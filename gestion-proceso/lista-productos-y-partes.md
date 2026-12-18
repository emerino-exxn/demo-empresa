| Código | Título | Versión | Fecha | Autor | Aprobado por |
| --- | --- | --- | --- | --- | --- |
| Plantilla 19 | Lista de productos y partes | 1.1 | 18/12/2026 | EXXN | Pendiente: CEO, con la opinión del asesor de seguridad |

Criterios de entrada (PSM-05 §3.1): a) la empresa lo desarrolla, mantiene o suministra, y se entrega a un cliente; b) forma parte de un producto que se quiere certificar, aunque lo haya desarrollado un tercero; c) afecta a la seguridad de otro producto de la empresa.

| Producto o parte | ¿Entra en el proceso? | Criterio o motivo de exclusión | ¿Entra en el certificado? | Fecha de la decisión |
| --- | --- | --- | --- | --- |
| INFIMO: equipo (hardware, firmware y lógica programable) | Sí | a) y b) | Sí: muestra de aplicación del proceso (IEC 62443-4-1) y componente que se certifica (IEC 62443-4-2) | 01/12/2026 |
| INFIMO: aplicación de gestión y colector | Sí | a) y b) | Sí | 01/12/2026 |
| INFIMO: servidor de autorización | Sí | a), b) y c): firma las autorizaciones de las sesiones | Sí | 18/12/2026 |
| INFIMO: herramientas del propietario (`infimoadmin`) | Sí | a) y c): firman los documentos de propiedad | Sí | 18/12/2026 |
| Herramientas de fabricación de EXXN (firma de firmware, emisión de vouchers y certificados de dispositivo) | Sí | c): herramientas de firma (PSM-05 §3.1) | No: uso interno | 18/12/2026 |
| Herramienta de actualización de uso único de la evaluación (`tools/infimoadmin/update_unit.py`) | No | Solo para la unidad de evaluación de CIRCE; no forma parte de la solución ni se suministra a clientes | No | 18/12/2026 |
| Disector de Wireshark del protocolo de gestión (`tools/wireshark`) | [Sí/No] | [Herramienta de análisis: decidir si se suministra a clientes o a evaluadores] | No | [dd/mm/aaaa] |

| Rol | Nombre | Fecha |
| --- | --- | --- |
| Opinión del asesor de seguridad | JO | [dd/mm/aaaa] |
| Aprobación del CEO | FJC | [dd/mm/aaaa] |
| Última revisión anual | Acta 2026 | [dd/mm/aaaa] |
