# Configuración de GitHub (PSM-03 §3.2)

Lista de comprobación de la organización de GitHub de EXXN y de sus repositorios (el de la empresa y el de cada producto). Se revisa una vez al año en la revisión anual (PSM-05 §6) y se anota en el acta. Cada punto se demuestra con la captura indicada, tomada con la sesión de un propietario de la organización, en la que se vean la dirección de la página, la fecha y el usuario.

| Punto | Cómo se comprueba y qué captura se guarda | Estado a 18/12/2026 |
| --- | --- | --- |
| Los repositorios pertenecen a una organización de la empresa, no a una cuenta personal | Página principal del repositorio: el propietario es la organización | Pendiente de comprobar en los repositorios definitivos |
| Repositorios privados, con acceso restringido | Settings > General > Danger Zone: «Private»; Settings > Collaborators and teams | Pendiente |
| Doble factor obligatorio para todos los miembros y colaboradores | Organización > Settings > Authentication security: «Require two-factor authentication» | Pendiente |
| Cada persona tiene solo los permisos que necesita; se retiran al dejar el proyecto | Organización > People y Settings > Collaborators and teams, contrastado con `entorno-desarrollo/accesos-github.md` | Pendiente |
| La rama principal está protegida: cambios por pull request revisada por otra persona, sin forzados ni borrado | Settings > Rules > Rulesets: ruleset de la rama por defecto activo, con «Require a pull request before merging» desplegado y al menos 1 aprobación, «Block force pushes» y «Restrict deletions». Captura adicional: una pull request sin aprobación con la integración bloqueada | Pendiente en los repositorios definitivos |
| El análisis estático bloquea la integración si falla (PSI-01 §4) | Ruleset con «Require status checks to pass» y la comprobación del análisis | Pendiente |
| Sin contraseñas ni claves en el repositorio | Settings > Code security: «Secret scanning» y «Push protection» (en repositorios privados de organización pueden requerir plan de pago; si no se activan, se justifica y se revisa con otra herramienta) | Pendiente |
| Issues de seguridad privadas | El repositorio del producto es privado; opcional: Security > Advisories para notificaciones externas | Pendiente |
| Copia de seguridad fuera de GitHub | `entorno-desarrollo/copia-seguridad.md` | Pendiente |
| Registro de auditoría de la organización | Organización > Settings > Audit log, filtrado por el repositorio, con integraciones de pull requests, etiquetas y cambios de reglas. Exportación JSON o CSV como anexo | Pendiente: solo existe en una organización |
