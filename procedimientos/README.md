# Procedimientos y control documental

El fichero `indice.md` es el control documental: dice cuál es la versión vigente de cada documento de la serie, su fecha y quién lo aprobó (SDLP §6). El documento válido es el PDF aprobado; no se copia el texto de los procedimientos en otros ficheros.

| Carpeta | Contenido |
| --- | --- |
| `pdf_es/`, `pdf_en/` | PDF aprobados, en español y en inglés |
| `docx_es/`, `docx_en/` | Fuentes Word de cada procedimiento |
| `plantillas/` | Plantillas de los registros por producto (no son obligatorias; índice en `plantillas/00_indice-de-plantillas.md`) |

Al aprobarse una versión nueva, se sustituye el PDF, la versión anterior queda en el historial de Git y el índice se actualiza en la misma pull request. La aprobación del CEO se demuestra con la firma electrónica del PDF (por ejemplo, con AutoFirma) o con la aprobación de la pull request por el CEO.
