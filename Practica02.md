# Practica 02 - Ramas, Pull Request, merge, git restore y git revert

## Objetivo
Trabajar con ramas en Git y GitHub mediante Pull Requests, fusionar cambios en `master`, limpiar ramas locales y aplicar `git restore` y `git revert` para deshacer cambios de forma segura.

## Actividades realizadas
- Creacion y cambio a la rama `agrega-seccion-metas` con `git switch -c agrega-seccion-metas`.
- Edicion de `README.md` para agregar la seccion de metas, registro del commit `ac49057` y subida de la rama con `git push -u origin agrega-seccion-metas`.
- Apertura y fusion (merge) del Pull Request #1 en GitHub hacia la rama `master` (`a7089f7`).
- Actualizacion de la rama `master` local con `git switch master` y `git pull`, y eliminacion de la rama local fusionada con `git branch -d agrega-seccion-metas`.
- Prueba de `git restore pendientes.md` para descartar un cambio no confirmado manteniendo el arbol limpio.
- Prueba de `git revert HEAD --no-edit` (commit `6b5320c`) para revertir el commit de prueba (`f33d3d4`) y envio a GitHub con `git push`.

## Evidencias
Las capturas de pantalla correspondientes a este proceso se encuentran en la carpeta `img/`.
