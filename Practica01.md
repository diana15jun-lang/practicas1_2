# Práctica 01 — Fundamentos de Git y GitHub

## Portada
- **Asignatura:** Administración de Bases de Datos
- **Alumna:** Diana Yareli Perez Martinez
- **Entorno:** Ubuntu (WSL2) sobre Windows + GitHub
- **Repositorio de prácticas:** `https://github.com/diana15jun-lang/practica-git`
- **Repositorio de entrega:** `https://github.com/diana15jun-lang/practicas1_2`

## Introducción
En esta primera práctica se abordan los fundamentos del control de versiones distribuido con **Git** desde una terminal **Ubuntu (WSL2)** y su integración con **GitHub** mediante autenticación HTTPS usando **Personal Access Token (PAT)**. El objetivo es comprender cómo inicializar un repositorio local, preparar y registrar cambios, consultar el historial, excluir archivos innecesarios con `.gitignore` y sincronizar el trabajo con un repositorio remoto.

## Desarrollo

### 1. Inicialización del repositorio local y configuración de rama
Se creó el directorio de trabajo `~/practicas1_2` y se inicializó el control de versiones con `git init`, estableciendo `master` como rama principal.

```bash
git init
git branch -M master
```

### 2. Conexión con GitHub y autenticación con PAT
Se vinculó el repositorio local con el remoto en GitHub y se configuró el acceso autenticado mediante Personal Access Token (PAT).

```bash
git remote add origin [https://github.com/diana15jun-lang/practica-git.git](https://github.com/diana15jun-lang/practica-git.git)
git remote -v
```

### 3. Creación de archivos, staging, commits e historial
Se crearon los archivos de trabajo (`pendientes.md` y `README.md`), se revisó su estado y se registraron en el historial de commits.

```bash
git status
git add .
git commit -m "Crea lista de pendientes"
git log --oneline
```

**Resultados obtenidos:** Se generaron los commits iniciales en el historial (`6810ed2`, `15c8dea`, `ee932f3`) reflejando el avance del proyecto.

### 4. Exclusión de archivos con `.gitignore` y envío remoto (`push`)
Se creó el archivo `.gitignore` para evitar el seguimiento de archivos no deseados o temporales, se confirmó mediante commit (`a516d88`) y se subieron los cambios a GitHub.

```bash
git add .gitignore
git commit -m "Agrega .gitignore"
git push -u origin master
```

### Evidencias
- Captura de historial y comandos en terminal:

![Historial y comandos](img/1.png)

- Captura de flujo y evidencias:

![Evidencia en terminal](img/3.png)

## Conclusiones
La Práctica 01 permitió consolidar el flujo básico de trabajo de Git en Ubuntu (WSL2) conectado a GitHub. Comprender la diferencia entre el directorio de trabajo, el área de preparación (*staging*) y el historial de commits, junto con el uso de `.gitignore` y la autenticación mediante PAT, sienta una base sólida para administrar versiones de código y documentación de forma ordenada y trazable.
