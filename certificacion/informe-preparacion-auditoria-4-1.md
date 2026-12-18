# Preparación de la certificación IEC 62443-4-1 de EXXN con ALTER

| Dato | Valor |
| --- | --- |
| Fecha del análisis | 18/12/2026 |
| Auditoría | IEC 62443-4-1 con ALTER, 18/01/2027 |
| Producto de muestra | INFIMO |
| Repositorios analizados | Empresa (`demo-empresa`) e INFIMO (`demo-infimo`), que se pasarán a los repositorios definitivos |
| Base | GAP Analysis de ALTER (`docs/alter/iec62443_4_1b_Compliance Checklist_Gap Analysis.xlsx`), los 14 procedimientos aprobados y la propuesta de ciberseguridad de INFIMO para CIRCE v1.0 |

## 1. Conclusión

**Los procedimientos cubren los 47 requisitos de IEC 62443-4-1.** No he encontrado ningún requisito sin procedimiento: la serie SDLP, PSM-01 a PSM-06, PSR, PSD, PSI, PSVV, PDM, PSUM y PSG desarrolla cada uno, con responsables (matriz de PSM-02 §3.1) y registros definidos. También recoge las obligaciones del CRA que ALTER señala como «gap fuera de 4-1»: la notificación a ENISA, la SBOM legible por máquina y el periodo de soporte mínimo. Faltan algunos puntos del CRA en PSUM-01 (apartado 6).

**El punto débil es la evidencia de que el proceso se aplica.** A 18/12/2026, aplicando el proceso a INFIMO:

- **2 requisitos cumplen** (SI-2, SVV-5).
- **30 no cumplen todavía.** Casi todos solo necesitan que se redacten, revisen y aprueben en pull request los registros de INFIMO. He dejado redactados casi todos.
- **15 no se pueden evaluar** con INFIMO en su fase actual: sin versión publicada, sin parches, sin usuarios y con las pruebas de CIRCE en curso.

**Previsión para el 18/01/2027, si se ejecuta el plan del apartado 5:** 34 cumplen, 1 no aplica (SM-10, por confirmar) y 9 siguen sin poder evaluarse por la fase del producto. Quedan en riesgo de **no cumplir** tres requisitos que dependen de cosas que no he podido comprobar:

- **SM-7 (entorno de desarrollo).** Los registros del entorno no tienen datos reales. Además, la compilación entregada a CIRCE no procede de un commit etiquetado.
- **SM-8 (claves de firma).** No consta dónde se custodian las tres claves de EXXN de INFIMO: firmware, fabricante y CA de dispositivos. Si hoy están en ficheros, la auditoría dará una no conformidad.
- **SI-1 (revisión de la implementación).** No he podido ver el repositorio real de desarrollo de INFIMO, así que no sé si las pull requests de código llevan revisión y análisis estático automático.

**Recomendación.** IEC 62443-4-1 se evalúa por niveles de madurez:

- **ML2:** proceso documentado y gestionado.
- **ML3:** proceso practicado, con evidencia de su ejecución completa en un producto.

Con INFIMO a mitad de ciclo, lo realista el 18/01/2027 es demostrar **ML2 con evidencia parcial de ML3** en las fases ya recorridas: requisitos, diseño, implementación y entorno. ALTER plantea en su presentación un objetivo ML2 o ML3. Conviene acordar con ALTER, antes de la auditoría, cómo tratará los requisitos no evaluables: como «N/E» o con una auditoría de seguimiento cuando INFIMO publique la versión 1.0.

## 2. Tu duda: requisitos, pruebas, CIRCE y ALTER

**Sí, los requisitos de seguridad se entregan a CIRCE y a ALTER. Y no, no basta con declarar «SL-2».**

1. **IEC 62443-4-1 exige que el fabricante documente sus requisitos de seguridad.** SR-3 y SR-4 piden el alcance, el SL objetivo y el contenido de los requisitos. El propio PSR-01 §4 de EXXN exige incluir todos los requisitos de IEC 62443-4-2 del SL-C declarado por FR, indicando cómo se cumple cada uno. Decir «cumple SL-2» es el objetivo, no la especificación: el auditor buscará la lista, su revisión (SR-5) y su trazabilidad (SM-1 b).

2. **La independencia de quien prueba no exige que desconozca los requisitos.** SVV-5 y PSVV-01 §6 exigen que quien diseña, ejecuta y firma las pruebas no haya diseñado ni programado el producto. Las pruebas SVV-1 son, precisamente, pruebas contra los requisitos. Además, SR-5 exige que los «probadores» participen en la revisión de los requisitos. Lo que EXXN no debe hacer es diseñarles los casos ni decirles cómo atacar. Esto ya lo respeta la propuesta para CIRCE: da el comportamiento esperado, no herramientas ni ataques.

3. **La trazabilidad es de EXXN; los casos de prueba son de CIRCE.** El reparto queda así (detalle en `registros/plan-pruebas.md`, apartado 1, del repositorio de INFIMO):
   - EXXN entrega a CIRCE la especificación (INFIMO-05), el modelo de amenazas (INFIMO-03) y la guía (INFIMO-13).
   - CIRCE diseña sus casos con su propio identificador y anota en cada uno el requisito (RQ-nnn o el CR/EDR de 4-2) o la amenaza (T-nn) que comprueba.
   - CIRCE ejecuta los casos y firma los informes.
   - EXXN copia el identificador de CIRCE en la columna «Prueba» de la matriz y marca el requisito como «probado».

   Así que sí, la relación entre requisitos y pruebas te la da CIRCE, pero solo si le das los requisitos y le pides que cada caso los cite. Pídeselo ya por escrito.

4. **ALTER no es el probador del proceso de EXXN.** Su evaluación según IEC 62443-4-2 es la de la certificación. Para hacerla necesita:
   - el SL-C declarado por FR;
   - los requisitos y cómo los cumple el producto;
   - la guía de seguridad;
   - el equipo.

   Sus resultados no sustituyen las pruebas SVV que exige 4-1. Esas pruebas deben ser de CIRCE o de otra organización independiente.

5. **Para la certificación 4-2 a SL-2, hay huecos que cerrar.** Según el capítulo 8 de la propuesta para CIRCE, la solución actual no cubre todavía varios requisitos exigibles en SL-2:
   - CR 1.7: robustez de contraseñas;
   - CR 1.12: aviso de uso;
   - EDR 2.13: consola UART sin autenticar;
   - EDR 3.11: manipulación física;
   - EDR 3.14: arranque seguro;
   - CR 2.11 RE(1): sincronización horaria;
   - CR 3.9: registro protegido solo con CRC;
   - CR 4.2: borrado completo;
   - varios parciales más.

   Además, el capítulo solo trata los requisitos base, no las mejoras RE(1) que exige SL-2. Antes de entregar el equipo a ALTER hay que cerrarlos, declarar medidas compensatorias o rebajar el SL-C de algún FR. La matriz de trazabilidad deja hoy 36 requisitos pendientes.

## 3. Estado requisito a requisito

La misma valoración está en el Excel completado: `certificacion/iec62443_4_1b_Compliance Checklist_Gap Analysis.xlsx`. Su columna J lleva los comentarios y he añadido cuatro columnas:

- K: autoevaluación de hoy;
- L: previsión para el 18/01/2027;
- M: evidencias;
- N: pendiente.

Las columnas K y L usan la lista de veredictos de ALTER (Pass, Fail, N/A y N/E). El original de ALTER sigue sin tocar en `docs/alter/`.

| Req. | Hoy | 18/01 | Situación | Evidencias | Pendiente |
| --- | --- | --- | --- | --- | --- |
| SM-1 | Fail | Pass | Proceso documentado y aprobado: SDLP v1.1 (§3 ciclo, §4 reglas, §6 documentos) y PSM-01 v1.0 (§4 a §9 cubren a-f). Aplicación en INFIMO: flujo Issue-rama-pull request revisada ya ensayado en GitHub; especificación, matriz de trazabilidad (75 requisitos), diseño, plan de pruebas y guía con periodo de soporte redactados. Falta que todo esté en la organización de GitHub definitiva y aprobado en pull request. | Empresa: procedimientos/pdf_es/SDLP.pdf, PSM_01.pdf, indice.md. INFIMO: README.md, registros/matriz-trazabilidad.md, registros/aprobaciones.md, .github/ | Capturas P1 a P7 en el repositorio real (certificacion/evidencias/README.md). Firmar los PDF. Aprobar los registros de INFIMO en pull request. Etiquetar una versión. |
| SM-2 | Fail | Pass | PSM-02 §3 y matriz de responsabilidades por requisito (§3.1). Nombramientos de INFIMO con roles, independencia y competencia. | Empresa: procedimientos/pdf_es/PSM_02.pdf; nombramientos-competencia/nombramientos-INFIMO.md | Nombre de contacto y contrato de CIRCE; unificar quién firma (MA o JO); fecha de entrega de las instrucciones para notificar; aprobación en pull request. |
| SM-3 | Fail | Pass | PSM-05 §3.1 con criterios a), b), c). Lista de productos y partes actualizada con las partes de INFIMO y las herramientas de fabricación. | Empresa: gestion-proceso/lista-productos-y-partes.md | Opinión del asesor de seguridad y aprobación del CEO. |
| SM-4 | Fail | Pass | PSM-02 §4: competencia por rol, plan de formación y registro. Formación acreditada: taller CRA/IEC 62443 de ALTER, 8 h, 9 personas. Falta evaluar a cada persona frente a su rol con la evidencia de su experiencia. | Empresa: nombramientos-competencia/registro-formacion.md, nombramientos-INFIMO.md; certificacion/evidencias/certificates-of-external-training/ | Evaluación de competencia de EM, HF, JO y CIRCE con su evidencia (CV, proyectos, certificaciones); plan de MA (modelado de amenazas). |
| SM-5 | Fail | Pass | PSM-05 §3.2. Ficha de alcance de INFIMO (producto nuevo: aplican todas las prácticas) redactada sobre el modelo de amenazas. | INFIMO: registros/ficha-alcance.md | Decidir SM-10; aprobación del asesor de seguridad y del responsable de producto. |
| SM-6 | Fail | Pass | PSM-05 §4: mecanismo por tipo de entrega e inventario de ficheros. En INFIMO el firmware va firmado y el elemento seguro verifica la firma antes de escribir. Inventario y registro de entregas (incluida la entrega a CIRCE) redactados, sin hashes. | INFIMO: registros/integridad-entregas.md; docs/propuesta-circe (cap. 7.2) | Hashes de lo entregado a CIRCE; mecanismo de la aplicación, colector, servidor y herramientas. |
| SM-7 | Fail | Fail | PSM-03 completo (equipos, GitHub, compilación, fabricación, pruebas, IA). Registros sin datos reales. La compilación entregada a CIRCE es de desarrollo, sin etiqueta y sin constancia de máquina dedicada. | Empresa: entorno-desarrollo/*, configuracion-github.md | Inventario de equipos e IA con capturas; accesos de GitHub; copia y prueba de restauración; organización con 2FA, ruleset y audit log; máquina de compilación dedicada y compilación desde etiqueta; instrucción de grabación. |
| SM-8 | Fail | Fail | PSM-06 completo. INFIMO usa tres claves de EXXN (firmware, fabricante, CA de dispositivos). Se desconoce su custodia; registro de firmas vacío. Si hoy están en ficheros, es no conformidad. | Empresa: claves-firma/* | Confirmar o migrar las claves a HSM/token; autorizaciones; registro de las firmas hechas; copia de seguridad; revisión. |
| SM-9 | Fail | Pass | PSM-04 §3 (ficha de evaluación, SBOM legible por máquina, vigilancia trimestral). SBOM y evaluaciones de INFIMO por completar; componentes conocidos: Zynq-7010 y ATECC608C. | INFIMO: registros/componentes-sbom.md | SBOM completa (CycloneDX), ficha de cada componente y primera revisión frente a NVD. |
| SM-10 | N/E | N/A | PSM-04 §4 (contrato, evidencias, verificación). Pendiente confirmar si INFIMO tiene componentes desarrollados por terceros a medida. | INFIMO: registros/ficha-alcance.md | Si no hay: «No aplica» justificado en la ficha de alcance. Si hay: contrato y verificación de evidencias. |
| SM-11 | Fail | Pass | PSM-05 §5.1: umbrales CVSS 4.0, quién decide, nunca con vulnerabilidad explotable. INFIMO no está publicado; la evidencia es el seguimiento de los problemas abiertos (36 requisitos pendientes y 9 puntos abiertos de la especificación). | INFIMO: registros/matriz-trazabilidad.md; docs/especificacion-requisitos.md §4.1; Issues «seguridad» | Abrir una Issue por cada requisito pendiente y punto abierto, con CVSS y decisión. |
| SM-12 | N/E | N/E | PSM-05 §5 y plantilla 15. INFIMO no publicará versión antes del 18/01/2027: no hay lista de comprobación ejecutada. | Empresa: procedimientos/plantillas/15_comprobacion-antes-de-publicar.md | Explicar al auditor que se aplicará a la versión 1.0; si se hace una entrega formal a ALTER, rellenar la lista para ella. |
| SM-13 | Fail | Pass | PSM-05 §6. Acta 2026 completada con los 13 puntos y 10 acciones derivadas de este análisis. | Empresa: gestion-proceso/revision-anual/2026.md | Celebrar o cerrar la reunión antes del 18/01/2027, aprobar el acta y abrir las Issues de las acciones. |
| SR-1 | Fail | Pass | PSR-01 §2. Contexto de seguridad de INFIMO redactado a partir de la propuesta para CIRCE. | INFIMO: docs/contexto-y-modelo-amenazas.md §1 | Revisión y aprobación en pull request. |
| SR-2 | Fail | Pass | PSR-01 §3 (puntos a-m, STRIDE, CVSS, revisión anual). Modelo de INFIMO con 26 amenazas, mitigación, estado y requisito. | INFIMO: docs/contexto-y-modelo-amenazas.md §2-3 | Puntuar CVSS 4.0; revisión del equipo en pull request (plantilla modelo_amenazas). |
| SR-3 | Fail | Pass | PSR-01 §4. Requisitos de ciclo de vida (RQ-001 a RQ-009) y por momento: instalación, operación, mantenimiento y retirada. | INFIMO: docs/especificacion-requisitos.md §0.4 y §1 | Revisión SR-5. |
| SR-4 | Fail | Pass | PSR-01 §4. Alcance y límites, SL-C 2 en los siete FR, 75 requisitos de IEC 62443-4-2 y del pliego de REE con origen y verificación. | INFIMO: docs/especificacion-requisitos.md §0.2, §0.3, §2 | Revisión SR-5; confirmar con ALTER el alcance del componente. |
| SR-5 | Fail | Pass | PSR-01 §5: cuatro disciplinas, incluido el probador. Plantilla de pull request creada. | INFIMO: .github/PULL_REQUEST_TEMPLATE/requisitos.md; docs/especificacion-requisitos.md §4 | Pull request con HF, MA, CIRCE, defensor del cliente y JO; resolver los 9 puntos abiertos o abrir Issues. |
| SD-1 | Fail | Pass | PSD-01 §3. Diseño detallado en la propuesta para CIRCE y TRM; diagrama, componentes y fichas de interfaz en INFIMO-07. | INFIMO: docs/diseno-seguro.md §1-2; docs/propuesta-circe/ | Confirmar puertos físicos y bus del elemento seguro; revisión SD-3. |
| SD-2 | Fail | Pass | PSD-01 §4. Tabla de capas de INFIMO con mecanismos y amenazas. | INFIMO: docs/diseno-seguro.md §3 | Revisión SD-3. |
| SD-3 | Fail | Pass | PSD-01 §5. Plantilla de pull request de diseño creada; revisión no hecha. | INFIMO: .github/PULL_REQUEST_TEMPLATE/diseno.md | Pull request de revisión del diseño con cada ingeniero revisando la parte que no redactó; Issues de lo encontrado. |
| SD-4 | Fail | Pass | PSD-01 §2. Aplicación de cada práctica en INFIMO, con la excepción de depuración (UART y JTAG) justificada. | INFIMO: docs/diseno-seguro.md §4 | Revisión SD-3; Issue para cerrar la depuración antes de la v1.0. |
| SI-1 | N/E | Fail | PSI-01 §2: lista de revisión y análisis estático en cada pull request y por versión. No se ha podido comprobar en el repositorio de desarrollo de INFIMO si las pull requests de código llevan revisión y análisis automático. | INFIMO: .github/PULL_REQUEST_TEMPLATE/codigo.md; docs/reglas-codificacion.md | Activar Cppcheck/clang-tidy, Bandit y Verilator en CI con bloqueo; informe del análisis de todo el código de la versión; pull requests de código revisadas con la lista. |
| SI-2 | Pass | Pass | PSI-01 §3 y §4: normas por lenguaje (CERT C/C++, Python, HDL) y herramientas. Aplicación a INFIMO documentada. | Empresa: procedimientos/pdf_es/PSI.pdf. INFIMO: docs/reglas-codificacion.md | Confirmar lenguaje de la aplicación de gestión y HDL; guardar la configuración de las herramientas en el repositorio. |
| SVV-1 | N/E | N/E | PSVV-01 §2. Plan de INFIMO con reparto EXXN/CIRCE y trazabilidad caso-requisito. Pruebas de CIRCE en curso. | INFIMO: registros/plan-pruebas.md | Plan y casos de CIRCE con su RQ; primer informe; anotar los ID en la matriz. |
| SVV-2 | N/E | N/E | PSVV-01 §3: prueba de funcionamiento e intento de saltarse cada mitigación (T-01 a T-26). | INFIMO: registros/plan-pruebas.md; docs/contexto-y-modelo-amenazas.md | Casos de CIRCE por amenaza. |
| SVV-3 | N/E | Pass | PSVV-01 §4 y §4.1 (fuzzing, superficie, escaneo, composición de binarios, recursos). | INFIMO: registros/plan-pruebas.md §3-4 | Antes del 18/01 puede hacerse el análisis de composición de binarios (cve-bin-tool, readelf) por una persona de EXXN que no sea desarrolladora de INFIMO, con informe y fecha de consulta de NVD. |
| SVV-4 | N/E | N/E | PSVV-01 §5. Prueba de penetración por organización independiente. | INFIMO: registros/plan-pruebas.md §5 | Confirmar si la contrata CIRCE u otra organización; informe confidencial. |
| SVV-5 | Pass | Pass | PSVV-01 §6 con niveles y condición. CIRCE es organización externa e independiente. | Empresa: nombramientos-competencia/nombramientos-INFIMO.md | Referencia del contrato o pedido de CIRCE. |
| DM-1 | Fail | Pass | PDM-01 §2: fuentes, buzón atendido por dos personas, 5 días, instrucciones a)-e). Datos de INFIMO e Issue de seguridad creados. | INFIMO: docs/gestion-vulnerabilidades.md; .github/ISSUE_TEMPLATE/problema_seguridad.md | Crear el buzón y la clave pública; publicar las instrucciones en la web y en la guía. |
| DM-2 | N/E | Pass | PDM-01 §3 (aplicabilidad, verificabilidad, amenaza, explotación activa; 10 días). Plantilla de Issue con estos campos. | INFIMO: .github/ISSUE_TEMPLATE/problema_seguridad.md | Tramitar al menos un problema real (por ejemplo, un hallazgo de CIRCE o un requisito pendiente) completo. |
| DM-3 | N/E | Pass | PDM-01 §4 (impacto en tres contextos, CVSS 4.0, otros productos, causa raíz, relacionados). | INFIMO: .github/ISSUE_TEMPLATE/problema_seguridad.md | Igual que DM-2. |
| DM-4 | N/E | Pass | PDM-01 §5: riesgo residual según PSM-05 §5.1, opciones a)-d), revisión periódica. | INFIMO: .github/ISSUE_TEMPLATE/problema_seguridad.md | Igual que DM-2. |
| DM-5 | N/E | N/E | PDM-01 §6: qué es notificable, contenido, canales, terceros. INFIMO no tiene usuarios ni problemas notificables. | INFIMO: docs/gestion-vulnerabilidades.md §4; Empresa: plantilla 16 | Lista de correo de clientes y web de soporte. |
| DM-6 | Fail | Pass | PDM-01 §8 dentro de la revisión anual. | Empresa: gestion-proceso/revision-anual/2026.md | Aprobar el acta. |
| SUM-1 | N/E | N/E | PSUM-01 §2. No hay parches de INFIMO. | Empresa: procedimientos/pdf_es/PSUM.pdf; plantilla 16 | Ninguno antes del 18/01; se aplicará al primer parche. |
| SUM-2 | N/E | N/E | PSUM-01 §3 (contenido a-e del aviso). | Empresa: plantilla 16 | Ídem. |
| SUM-3 | Fail | Pass | PSUM-01 §4: tabla de compatibilidad. Iniciada para el sistema operativo del ordenador de gestión, del servidor y la biblioteca TLS. | INFIMO: docs/gestion-vulnerabilidades.md §6 | Completar con las plataformas reales. |
| SUM-4 | N/E | N/E | PSUM-01 §5: mecanismo de PSM-05 §4 y canal identificado. En INFIMO, paquete firmado verificado por el equipo. | INFIMO: registros/integridad-entregas.md; docs/guia-seguridad.md §7 | Web de soporte o canal de entrega. |
| SUM-5 | N/E | N/E | PSUM-01 §6: plazos por gravedad (30/60/90 días, siguiente versión) y 30 días si se explota. | Empresa: procedimientos/pdf_es/PSUM.pdf; INFIMO: docs/guia-seguridad.md §7 | Ninguno antes del 18/01. |
| SG-1 | Fail | Pass | PSG-01 §2.1. Guía de INFIMO v0.2 alineada con la solución: capacidades, amenazas sin cubrir y medidas del usuario. | INFIMO: docs/guia-seguridad.md §1 | Medidas compensatorias (EDR 3.11); revisión SG-7. |
| SG-2 | Fail | Pass | PSG-01 §2.2. Medidas esperadas del entorno. | INFIMO: docs/guia-seguridad.md §2 | Revisión SG-7. |
| SG-3 | Fail | Pass | PSG-01 §2.3 a)-h). Opciones de seguridad, herramientas, mantenimiento y notificación. | INFIMO: docs/guia-seguridad.md §3 | Confirmar datos marcados; buzón y web. |
| SG-4 | Fail | Pass | PSG-01 §2.4. Retirada: baja, borrado del CID, liberación, comprobación y desecho. | INFIMO: docs/guia-seguridad.md §4 | Confirmar el borrado completo en la v1.0. |
| SG-5 | Fail | Pass | PSG-01 §2.5. Responsabilidades y suposiciones. | INFIMO: docs/guia-seguridad.md §5 | Revisión SG-7. |
| SG-6 | Fail | Pass | PSG-01 §2.6. Roles viewer/operator/engineer con derechos IEC 62351-8, sesiones sin login, colector y consola. | INFIMO: docs/guia-seguridad.md §6 | Confirmar la cuenta inicial del servidor de autorización. |
| SG-7 | Fail | Pass | PSG-01 §4. Plantillas de pull request de documentación e Issue de error de documentación creadas. | INFIMO: .github/PULL_REQUEST_TEMPLATE/documentacion.md; .github/ISSUE_TEMPLATE/error_documentacion.md | Pull request de revisión de la guía con el responsable de pruebas. |

Recuento hoy: Fail 30, N/E 15, Pass 2. Previsión 18/01/2027: Fail 3, N/A 1, N/E 9, Pass 34.

## 4. Qué he hecho y por qué

Criterios generales:

- He quitado toda mención a «DEMO», «ensayo» y a las personas ficticias («Persona A» a «Persona E»).
- He usado las iniciales reales de los registros y los certificados: EM, JO, FJC, HF, MA, CP, AR, JT y VP.
- No he inventado datos. Lo que no consta en los repositorios queda como `[Rellenar]` o `[confirmar]`, para que lo complete quien lo sabe.
- Los datos técnicos de INFIMO salen de la propuesta para CIRCE v1.0. Es el documento de diseño real de la solución.

### 4.1. Repositorio de INFIMO (`demo-infimo`)

| Fichero | Qué | Por qué |
| --- | --- | --- |
| `README.md` | Reescrito: estructura de los registros de certificación, con su código, procedimiento y requisito | El anterior era de ensayo y describía carpetas de código de ejemplo |
| `docs/especificacion-requisitos.md` (INFIMO-05) | Añadidos: cabecera e historial; alcance y límites físicos y lógicos; SL-C 2 por FR; requisitos por momento del ciclo de vida; periodo de soporte; revisión SR-5 con las cuatro disciplinas; 9 puntos abiertos. RQ-204 pasa a «no aplicable» porque INFIMO no tiene interfaces inalámbricas | Sin ello no se cumplían SR-3, SR-4 ni SM-1 f. Los puntos abiertos son contradicciones entre la especificación y la solución real (cuentas locales y consola, arranque seguro, versión mínima, hora, firma del registro, envío de eventos) y referencias a apartados 4.1 y 4.2 que no existen |
| `docs/contexto-y-modelo-amenazas.md` (INFIMO-03) | Nuevo: contexto de seguridad, modelo con los puntos a) a m) de PSR-01 y registro de 26 amenazas STRIDE con mitigación, estado y requisito | SR-1 y SR-2 no tenían ningún registro. La puntuación CVSS 4.0 la debe fijar el equipo en la revisión |
| `docs/diseno-seguro.md` (INFIMO-07) | Nuevo, en lugar de `diseno.md`: componentes, 9 interfaces con su ficha a) a j), defensa en profundidad por capas y buenas prácticas, con la excepción de depuración justificada | PSD-01 exige estos contenidos; remite a la propuesta para CIRCE sin repetirla |
| `docs/guia-seguridad.md` (INFIMO-13) | Reescrita (v0.2) con la estructura de PSG-01 | La v0.1 decía cosas falsas para la solución actual: que el equipo tiene arranque seguro, que la consola está desactivada y que hay un administrador «con todos los permisos». Además no recogía las amenazas sin cubrir |
| `docs/gestion-vulnerabilidades.md` (INFIMO-14) | Nuevo: buzón, instrucciones para notificar, versiones con soporte, avisos, CRA art. 14 y tabla de compatibilidad | DM-1, DM-5 y SUM-3 necesitan los datos del producto |
| `docs/reglas-codificacion.md` | Reescrito: lenguajes de INFIMO, norma y herramienta de PSI-01 para cada uno, y cómo se obtiene la evidencia | Las 4 reglas de ejemplo no eran las de PSI-01 |
| `registros/ficha-alcance.md` (INFIMO-02) | Nuevo | SM-5: registro de salida de la fase 1 |
| `registros/matriz-trazabilidad.md` (INFIMO-06) | Rehecha con los 75 requisitos reales: diseño, implementación, prueba y estado según la propuesta para CIRCE | La anterior tenía 4 requisitos de ejemplo (REQ-001 a 004) |
| `registros/plan-pruebas.md` (INFIMO-09) | Reescrito: reparto EXXN/CIRCE, trazabilidad, pruebas SVV-1 a SVV-4, composición de binarios e independencia | Responde a tu duda y cubre PSVV-01 |
| `registros/componentes-sbom.md` (INFIMO-08) | Nuevo: SBOM, ficha de evaluación y vigilancia | SM-9 |
| `registros/integridad-entregas.md` (INFIMO-11) | Nuevo: inventario de ficheros con su mecanismo de integridad y registro de entregas, incluida la unidad entregada a CIRCE | SM-6 |
| `registros/aprobaciones.md` | Rehecho con los registros reales de INFIMO | SM-1 e |
| `.github/PULL_REQUEST_TEMPLATE/` (requisitos, modelo_amenazas, diseno, codigo, documentacion) e `ISSUE_TEMPLATE/` (problema_seguridad, error_documentacion) | Nuevos | Los procedimientos registran estas revisiones en una pull request «con su plantilla» (PSR-01 §3.2 y §5, PSD-01 §5, PSI-01 §2.3, PSG-01 §4, PDM-01). No existían |
| `.gitignore` | Excluye los auxiliares de LaTeX de la propuesta | El README de la propuesta dice que `build/` no se versiona |

### 4.2. Repositorio de la empresa (`demo-empresa`)

| Fichero | Qué | Por qué |
| --- | --- | --- |
| `README.md`, `configuracion-github.md` | Reescritos sin datos de ensayo; la configuración, con la captura que demuestra cada punto | Son la descripción del repositorio definitivo |
| `procedimientos/README.md`, `indice.md` | Versiones y fechas reales tomadas de los PDF (cinco están en la 1.1); estructura de carpetas real | El índice tenía versiones «de ejemplo» y nombres de fichero que no existían |
| `nombramientos-competencia/` | `nombramientos-INFIMO.md` reescrito: CIRCE con contrato e independencia, columna de entrega de las instrucciones para notificar, evaluación por rol. Nuevo `registro-formacion.md`, con los 9 certificados de ALTER | Tenía «Persona C» y «Persona D», y la conformidad no incluía las instrucciones para notificar (PSM-02 §3) |
| `entorno-desarrollo/` | Los 5 registros, sin filas inventadas. Incluyen las filas reales que se conocen (compilación y unidad de CIRCE) y cómo se obtiene la evidencia | Los portátiles y hashes de ejemplo no pueden presentarse |
| `claves-firma/` | Inventario con las tres claves reales de INFIMO (firmware, fabricante y CA de dispositivos), autorizaciones y registro de firmas | Solo figuraba una clave con fechas de 2027, cuando las claves ya se han usado |
| `gestion-proceso/lista-productos-y-partes.md` | Partes reales de INFIMO, herramientas de fabricación (entran por el criterio c) y herramientas excluidas con motivo | Tenía una «herramienta interna de ejemplo» |
| `gestion-proceso/revision-anual/2026.md` | Acta con los 13 puntos de la plantilla 20 y 10 acciones con plazo | Solo tenía 5 puntos, y una acción salía del inventario de ejemplo |
| `certificacion/` | Carpeta `evidenicas` corregida a `evidencias`; Excel completado; `evidencias/README.md` con el plan de 16 capturas; este informe | |

## 5. Qué falta por hacer, por orden de prioridad

Plazo: unas tres semanas laborables hasta el 18/01/2027, con las fiestas de Navidad por medio.

| Prioridad | Tarea | Quién | Antes de | Requisitos |
| --- | --- | --- | --- | --- |
| 1 | Pasar el contenido a los repositorios definitivos, **dentro de una organización de GitHub** de EXXN: repositorios privados, 2FA obligatorio, ruleset con aprobación y comprobaciones, audit log | EM | 29/12/2026 | SM-1, SM-7 |
| 1 | Confirmar dónde están las claves de firmware, fabricante y CA. Si no están en HSM o token, migrarlas y documentarlo | EM, MA | 08/01/2027 | SM-8 |
| 1 | Comprobar en el repositorio de desarrollo que las pull requests de código tienen revisor y análisis estático en CI con bloqueo; si no, activarlo ya y hacer al menos varias pull requests así | MA | 08/01/2027 | SI-1 |
| 1 | Pedir a CIRCE, por escrito, el plan y los casos con referencia al requisito o amenaza. Incluirlo en la revisión SR-5. Confirmar si hace la prueba de penetración | EM | 22/12/2026 | SR-5, SVV |
| 2 | Revisar y aprobar en pull request, cada uno con su plantilla: la ficha de alcance, el modelo de amenazas (con CVSS), la especificación, el diseño y la guía | HF, MA, JO, EM, CIRCE | 15/01/2027 | SM-5, SR, SD, SG |
| 2 | Abrir una Issue «seguridad» por cada requisito pendiente de la matriz y por cada punto abierto de la especificación, con CVSS y decisión. Tramitar al menos una completa (DM-2 a DM-4) | EM | 08/01/2027 | SM-11, DM |
| 2 | Completar los registros del entorno con capturas: equipos, IA, accesos, copia y restauración. Compilar el próximo paquete para CIRCE desde una etiqueta en la máquina dedicada y anotarlo | EM, MA | 15/01/2027 | SM-7 |
| 2 | Generar la SBOM en CycloneDX, rellenar las fichas de componentes y hacer la primera consulta a NVD. Que una persona no desarrolladora de INFIMO haga el análisis de composición de binarios | MA, HF, (CP/AR/JT/VP) | 15/01/2027 | SM-9, SVV-3 |
| 2 | Crear el buzón de seguridad (dos personas), la clave pública y la página web con las instrucciones; designar el suplente y abrir la cuenta en la plataforma de ENISA | EM | 15/01/2027 | DM-1, CRA |
| 3 | Completar los nombramientos: contacto y contrato de CIRCE, quién firma (MA o JO), entrega de instrucciones y evaluación de competencia de cada uno | EM | 08/01/2027 | SM-2, SM-4 |
| 3 | Aprobar la lista de productos (CEO, con la opinión de JO), celebrar o cerrar la revisión anual 2026 y abrir las Issues de sus acciones | EM, FJC | 15/01/2027 | SM-3, SM-13, DM-6 |
| 3 | Firmar electrónicamente los 14 PDF de procedimientos (AutoFirma) | FJC | 08/01/2027 | SM-1 |
| 3 | Sacar las capturas P1 a P16 de `certificacion/evidencias/README.md` | EM | 16/01/2027 | Todos |
| Después | Cerrar los huecos de IEC 62443-4-2 a SL-2 antes de entregar el equipo a ALTER (apartado 2, punto 5) | HF, MA | Antes de la evaluación 4-2 | 4-2 |
| Después | Revisar PSUM-01 y PDM-01 para recoger los puntos del CRA que faltan (apartado 6) | JO | 31/03/2027 | CRA |

## 6. Requisitos que añade el CRA

| Obligación del CRA | Dónde la cubre EXXN | Estado |
| --- | --- | --- |
| Notificar a ENISA y al CSIRT las vulnerabilidades explotadas y los incidentes graves (24 h, 72 h, informe final), aplicable desde el 11/09/2026 (art. 14) | PDM-01 §7; INFIMO-14 §5 | Procedimiento: sí. Faltan la cuenta en la plataforma única, el suplente designado y los Estados miembros |
| SBOM legible por máquina (anexo I, parte II, 1) | PSM-04 §3 | Procedimiento: sí. Falta la SBOM de INFIMO |
| Periodo de soporte de al menos 5 años, declarado (art. 13.8) | PSM-01 §9; INFIMO-05 §0.5 e INFIMO-13 §0 | Sí. Falta fijar la fecha al publicar la versión 1.0 |
| Ninguna vulnerabilidad explotable conocida al comercializar (anexo I, parte I, 2 a) | PSM-05 §5.1 | Sí |
| Política de divulgación coordinada y punto de contacto (anexo I, parte II, 5 y 6) | PDM-01 §2 | Procedimiento: sí. Falta publicarla en la web |
| Informar al mantenedor de un componente vulnerable (art. 13.6) | PDM-01 §2.2 e) | Sí |
| Actualizaciones de seguridad gratuitas y, cuando sea posible, separadas de las funcionales (anexo I, parte II, 8) | No recogido en PSUM-01 | **Hueco**: añadir a PSUM-01 |
| Cada actualización disponible al menos 10 años o hasta el fin de soporte (art. 13.9) | No recogido | **Hueco**: añadir a PSUM-01 |
| Actualizaciones automáticas por defecto, con opción de desactivarlas, cuando proceda (anexo I, parte I, 2 c) | No recogido | Justificar en INFIMO por qué no procede en una subestación (decide el propietario) |
| Evaluación de riesgos documentada en el expediente técnico (art. 13.2 y 13.3) | PSR-01 (modelo de amenazas) | Parcial: falta el expediente |
| Información al usuario (anexo II), expediente técnico (anexo VII), declaración UE de conformidad y marcado CE | Fuera de IEC 62443-4-1 | Pendiente: decidir la categoría del producto (por defecto, importante o crítico) y el módulo de evaluación con ALTER |
| Conservar la documentación técnica 10 años (art. 13.13) | SDLP §6 | Sí |

## 7. Qué sobra

En cada repositorio he creado una carpeta `doc-no-necesaria/` con un README que explica cada fichero. No he borrado nada.

- **INFIMO:**
  - `firmware/`, `fpga/`, `hardware/`, `bom/` y `herramientas/`: marcadores de ejemplo. El repositorio real tiene los ficheros verdaderos.
  - `registros/informe-pruebas-001.md`: resultados inventados.
  - `docs/diseno.md`: sustituido por INFIMO-07.
- **Empresa:** el documento «Evidencias DEMO SM-1 capturas v0.2» (docx y pdf). Su plan de capturas está ahora en `certificacion/evidencias/README.md`.

No sobra nada más:

- Las plantillas de `procedimientos/plantillas/` sirven para los próximos productos, aunque no son obligatorias.
- Las versiones en inglés de los procedimientos pueden hacer falta para auditores o clientes.
- El material de ALTER y las normas son referencia.

Hay una incoherencia menor: la plantilla 00 cita plantillas Excel (02, 04, 06, 08, 10, 11, 17, 18 y 21) que no existen. Para INFIMO las he sustituido por registros en Markdown con el mismo contenido. Conviene corregir la plantilla 00 en su próxima revisión.

## 8. Comentarios

1. **El diseño de INFIMO es bueno y está muy bien documentado.** La propuesta para CIRCE es la mejor evidencia de SD-1 y SD-2 que tenéis, porque declara con honestidad sus límites. Esa honestidad tiene que llegar a la especificación y a la guía; ahora lo hace.
2. **Los registros de las fases 1 y 2 se han redactado después del diseño.** El auditor lo verá en las fechas. Es mejor reconocerlo, como hace el acta 2026, que ocultarlo: los procedimientos se aprobaron en diciembre de 2026 e INFIMO estaba ya diseñado. Lo importante es que a partir de ahora cada cambio siga el proceso: revisión de requisitos, de diseño y de código en pull request, e Issues de seguridad.
3. **Incoherencias que he dejado marcadas para que decidáis:**
   - quién firma: los nombramientos dicen JO y `claves-firma/autorizados.md` dice MA;
   - la cuenta inicial del servidor de autorización;
   - el lenguaje de la aplicación de gestión;
   - si la lógica programable está en Verilog o VHDL;
   - los puertos físicos de INFIMO;
   - si hay desarrollos a medida de terceros (SM-10).
4. **La entrega a CIRCE debe quedar en los registros de SM-6, SM-7 y SM-8.** Eso incluye el hash del firmware, quién lo firmó y con qué clave, y desde qué commit se compiló. Es la única «entrega» real que tiene INFIMO y el auditor la pedirá como muestra.
5. **Los repositorios de ensayo están en una cuenta personal.** Las capturas definitivas deben salir de la organización de EXXN. Si no existe, es lo primero que hay que crear.
6. **Puntos a cerrar con ALTER antes del 18/01:**
   - cómo tratará los requisitos N/E (fase del producto) y qué nivel de madurez se evalúa;
   - si el componente de 4-2 es solo el equipo o la solución completa;
   - la categoría CRA de INFIMO y el módulo de evaluación.
