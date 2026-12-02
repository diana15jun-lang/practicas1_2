# Práctica 03 — Stash, Conflictos, Colaboración, Fork/PR y Etiquetas

## Portada
- **Asignatura:** Administración de Bases de Datos
- **Alumna:** Diana Yareli Perez Martinez
- **Entorno:** Ubuntu (WSL2) sobre Windows + GitHub
- **Repositorios trabajados:** `practica-git`, `practica-git-companera`, `Spoon-Knife`
- **Repositorio de entrega:** `https://github.com/diana15jun-lang/practicas1_2`

## Introducción
En esta práctica se aplican flujos intermedios y avanzados de **Git** y **GitHub**: resguardar cambios temporales sin hacer commit con `git stash`, provocar y resolver conflictos de fusión (*merge conflicts*), simular trabajo colaborativo entre dos copias locales (`git fetch`, `git pull --no-rebase` y resolución de rechazos en `git push`), realizar un *fork* con `upstream` y un *Pull Request* sobre `octocat/Spoon-Knife`, y publicar versiones con etiquetas (`git tag`).

## Desarrollo

### Parte A — Cambios temporales con `git stash`
Se guardaron cambios temporales sin confirmar en el directorio de trabajo, se consultaron y se recuperaron posteriormente.

```bash
git stash push -m "Trabajo temporal"
git stash list
git stash pop
git switch master
git merge version-a
git merge version-b
nano pendientes.md
git add pendientes.md
git commit -m "Resuelve conflicto de titulo en pendientes"
git push
cd ~
git clone [https://github.com/diana15jun-lang/practica-git.git](https://github.com/diana15jun-lang/practica-git.git) practica-git-companera
cd ~/practica-git
git fetch
git log --oneline master..origin/master
git pull
git push
git pull --no-rebase
nano pendientes.md
git add pendientes.md
git commit -m "Fusiona tarea de ambos"
git push
cd ~
git clone [https://github.com/diana15jun-lang/Spoon-Knife.git](https://github.com/diana15jun-lang/Spoon-Knife.git)
cd Spoon-Knife
git remote add upstream [https://github.com/octocat/Spoon-Knife.git](https://github.com/octocat/Spoon-Knife.git)
git remote -v
git switch -c mi-primera-contribucion
echo "Hola, soy Diana Yareli y estoy practicando Git" > saludo.txt
git add saludo.txt
git commit -m "Agrega saludo de practica"
git push -u origin mi-primera-contribucion
git switch main
git fetch upstream
git merge upstream/main
git push origin main

cd ~/practica-git
git tag v1.0
git tag -a v1.1 -m "Entrega final de practica"
git tag -l
git push origin v1.0 v1.1

![Evidencia Parte A - git stash](img/p03/1.png)

![Evidencia Parte B - conflicto resuelto](img/p03/4.png)

![Evidencia Parte C - colaboración y pull --no-rebase](img/p03/6.png)

![Evidencia Parte D - fork, upstream y PR](img/p03/8.png)

![Evidencia Parte E - etiquetas v1.0 y v1.1](img/p03/10.png)
