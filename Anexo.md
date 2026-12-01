# Anexo — Investigación de Términos y Herramientas

## Portada
- **Asignatura:** Administración de Bases de Datos
- **Alumna:** Diana Yareli Perez Martinez
- **Repositorio:** `[https://github.com/diana15jun-lang/practicas1_2](https://github.com/diana15jun-lang/practicas1_2)`

## Glosario de Herramientas y Conceptos

1. **Git:** Sistema de control de versiones distribuido que permite registrar el historial de cambios de un proyecto, trabajar con múltiples versiones en paralelo y colaborar sin sobrescribir el trabajo de otros desarrolladores.
2. **GitHub:** Plataforma en la nube para alojar repositorios Git que facilita la colaboración remota, revisión de código mediante Pull Requests, gestión de incidencias y documentación en Markdown.
3. **WSL2 (Windows Subsystem for Linux) y Ubuntu:** Capa de compatibilidad de Windows que permite ejecutar un entorno Linux completo (Ubuntu) de forma nativa junto a Windows, facilitando el uso de herramientas de consola como Git, Bash y `nano`.
4. **Personal Access Token (PAT):** Credencial de autenticación generada en GitHub que sustituye a la contraseña tradicional al conectarse por HTTPS desde la terminal, permitiendo limitar permisos y revocar el acceso en cualquier momento.
5. **Repositorio local y remoto (`origin`):** El repositorio local es la carpeta del proyecto gestionada por `.git` en la computadora; el repositorio remoto (`origin`) es su copia alojada en GitHub para sincronizar cambios mediante `push` y `pull`.
6. **Área de preparación (*Staging Area*):** Zona intermedia donde `git add` agrupa los cambios que formarán parte del siguiente `commit`.
7. **Rama (*Branch*) y `master`:** Línea independiente de desarrollo que permite trabajar en nuevas funciones o pruebas sin afectar la rama principal (`master`).
8. **Pull Request (PR) y `merge`:** Solicitud en GitHub para revisar e integrar los cambios de una rama secundaria dentro de otra rama (como `master`) mediante una operación de fusión (`merge`).
9. **`.gitignore`:** Archivo de texto plano donde se especifican patrones de archivos o carpetas que Git debe ignorar para no rastrearlos ni subirlos al repositorio.
10. **`git restore` y `git revert`:** `git restore` descarta modificaciones locales aún no confirmadas en el área de trabajo; `git revert` crea un nuevo commit que deshace los cambios de un commit previo sin alterar el historial existente.
11. **Markdown (`.md`):** Lenguaje de marcado ligero utilizado para redactar documentación técnica legible tanto en texto plano como renderizada en plataformas como GitHub.
