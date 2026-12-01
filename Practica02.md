# Práctica 02 — Ramas, Pull Request, Merge, git restore y git revert

## Portada
- **Asignatura:** Administración de Bases de Datos
- **Alumna:** Diana Yareli Perez Martinez
- **Entorno:** Ubuntu (WSL2) sobre Windows + GitHub
- **Repositorio de prácticas:** `https://github.com/diana15jun-lang/practica-git`
- **Repositorio de entrega:** `https://github.com/diana15jun-lang/practicas1_2`

## Introducción
En esta segunda práctica se profundiza en el flujo colaborativo y de mantenimiento del historial en **Git** y **GitHub**. Se trabaja con la creación de ramas para nuevas funcionalidades, envío de ramas al remoto, integración mediante **Pull Request** y **merge**, limpieza de ramas locales, descarte de cambios no confirmados con `git restore` y reversión segura de commits ya registrados con `git revert`.

## Desarrollo

### 1. Creación de rama y cambios en `README.md`
Se creó y activó la rama `agrega-seccion-metas` a partir de `master`, se editó `README.md` para agregar la sección de metas y se registró el commit.

```bash
git switch -c agrega-seccion-metas
git add README.md
git commit -m "Agrega seccion de metas al README"
git push -u origin agrega-seccion-metas
**Resultados obtenidos:** Se creó el commit `ac49057` y la rama quedó publicada en `origin/agrega-seccion-metas`.

### 2. Pull Request, fusión (`merge`) a `master` y limpieza de rama local
Desde GitHub se abrió y fusionó el **Pull Request #1** hacia `master` (generando el merge commit `a7089f7`). Posteriormente se actualizó `master` en local y se eliminó la rama local ya fusionada con `git switch master`, `git pull` y `git branch -d agrega-seccion-metas`.

### 3. Descartar cambios no confirmados con `git restore`
Para revertir modificaciones realizadas en el directorio de trabajo antes de hacer commit, se utilizó `git restore pendientes.md` y se verificó con `git status`.

**Resultados obtenidos:** El archivo `pendientes.md` recuperó su último estado confirmado dejando el árbol de trabajo limpio.

### 4. Revertir un commit con `git revert` y sincronizar con GitHub
Para deshacer un commit incorrecto (`f33d3d4`) sin reescribir el historial público de forma destructiva, se ejecutó `git revert HEAD --no-edit`, se revisó con `git log --oneline` y se subió con `git push`.

**Resultados obtenidos:** Se creó el commit `6b5320c` (`Revert "Agrega texto por error"`) y `master` quedó sincronizado con `origin/master`.

### Evidencias
- Evidencia de flujo y comandos en terminal:

![Evidencia 1](img/p3p2.png)

- Evidencia de historial y reversión:

![Evidencia 2](img/p4p2.png)

- Evidencia adicional:

![Evidencia 3](img/ulp1.png)

## Conclusiones
La Práctica 02 muestra la importancia de aislar los cambios en ramas antes de integrarlos a `master` mediante Pull Requests, así como de contar con mecanismos limpios para deshacer errores. Mientras `git restore` resulta ideal para descartar cambios locales aún no confirmados, `git revert` permite corregir commits anteriores conservando un historial claro y auditable en GitHub.
