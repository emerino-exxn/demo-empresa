# Inventario de claves (sin su valor)

Claves privadas con las que EXXN firma el firmware, los documentos de fábrica y los certificados de los equipos de INFIMO (propuesta de ciberseguridad para CIRCE, cap. 3). Todas se rigen por PSM-06: se generan y guardan en un HSM o token y no salen de él en claro.

| ID de la clave | Para qué firma | Dispositivo y custodia | Creación | Caducidad | Copia de seguridad | Equipo de firma designado | Última revisión |
| --- | --- | --- | --- | --- | --- | --- | --- |
| KEY-FW-INFIMO | Paquetes de firmware de INFIMO (clave de firmware, ECDSA P-256; su pública va compilada en el firmware) | [HSM o token: modelo y número de serie] · [lugar con acceso restringido] | [dd/mm/aaaa] | [Sin certificado: fecha de renovación prevista] | [Dispositivo de respaldo o copia cifrada en otro lugar] | [Identificador] | [dd/mm/aaaa] |
| KEY-MFR-INFIMO | Vouchers que dan cada equipo a su propietario (clave del fabricante; su pública va compilada en el firmware) | [Rellenar] | [dd/mm/aaaa] | [Rellenar] | [Rellenar] | [Identificador] | [dd/mm/aaaa] |
| KEY-DCA-INFIMO | Certificados de dispositivo en fabricación (CA de dispositivos; su pública la llevan la aplicación, el colector y las herramientas) | [Rellenar] | [dd/mm/aaaa] | [Rellenar] | [Rellenar] | [Equipo de grabación de fábrica] | [dd/mm/aaaa] |

Las claves ya se han usado (firmware entregado a CIRCE). Si hoy no están en un HSM o token, se migran antes de la auditoría: se genera la clave nueva en el dispositivo, se vuelve a firmar lo que siga en uso y se anota aquí el cambio (PSM-06 §3.1, paso 4).
