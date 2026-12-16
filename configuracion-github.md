> **DEMO.** Datos de ejemplo y personas ficticias. No es evidencia real de EXXN Engineering, AI And Telecom, S.L.

# Configuración de GitHub (PSM-03 §5)

Lista de comprobación de cómo debe estar el repositorio de la empresa. Se revisa una vez al año en la revisión anual (PSM-05 §6) y se anota en el acta.

| Punto | Cómo se comprueba | Estado en el ensayo |
| --- | --- | --- |
| El repositorio pertenece a una organización de la empresa, no a una cuenta personal | Ajustes de la organización: propietario del repositorio | No cumple en el ensayo (cuenta personal) |
| Repositorio privado, con acceso restringido | Settings > General > Danger Zone: visibilidad «Private»; Settings > Collaborators and teams | No cumple en el ensayo (público) |
| Doble factor obligatorio para todos los miembros y colaboradores | Organización > Settings > Authentication security: «Require two-factor authentication» | Pendiente en el repositorio real |
| Cada persona tiene solo los permisos que necesita; se retiran al dejar el proyecto | Settings > Collaborators and teams, contrastado con `entorno-desarrollo/accesos-github.md` | Pendiente |
| La rama principal está protegida: cambios por pull request revisada por otra persona | Settings > Rules > Rulesets: «Proteger main», con «Require a pull request before merging» y al menos 1 aprobación | Activo en el ensayo |
| Sin contraseñas ni claves en el repositorio | Settings > Code security: «Secret scanning» y «Push protection» (en un repositorio privado de organización pueden requerir plan de pago) | Pendiente |
| Copia de seguridad fuera de GitHub | `entorno-desarrollo/copia-seguridad.md` | Ejemplo |
| Registro de auditoría de la organización | Organización > Settings > Audit log (solo propietarios) | No existe en cuenta personal |
