# Entrega del Trabajo Práctico Integrador

## Datos del participante
* **Nombre y apellido:** Anabel Chanampa
* **Curso:** Introducción a Git y GitHub para la Gestión de Proyectos Digitales
* **Fecha de entrega:** 10/12/2026

## Enlace al repositorio
https://github.com/achanampa-tudaw/tp-integrador-git-chanampa-anabel

## Enlace a la issue
https://github.com/achanampa-tudaw/tp-integrador-git-chanampa-anabel/issues/1

## Enlace a la pull request
https://github.com/achanampa-tudaw/tp-integrador-git-chanampa-anabel/pull/2

## Comandos utilizados
1. **Configuración inicial y terminal:**
   * `pwd`, `ls`, `cd`, `mkdir`, `clear`
   * `git config --global user.name "Anabel Chanampa"`
   * `git config --global user.email "tudaw.achanampa@alumnos.undec.edu.ar"`
   * `git config --global --list`
2. **Inicialización, staging, reset y registro de historial:**
   * `git init`
   * `git status`
   * `git add .` / `git add README.md`
   * `git reset ENTREGA.md` (utilizado para retirar un archivo del área de staging antes de confirmar el commit, comprendiendo la diferencia entre Working Directory, Staging Area y Repository)
   * `git commit -m "Mensaje descriptivo"`
   * `git log` / `git log --oneline`
3. **Ramas e integración:**
   * `git branch`
   * `git switch -c mejora-readme` (creación y cambio a la rama de trabajo; también se conoce `git checkout` como alternativa equivalente para cambiar de rama)
   * `git switch main`
   * `git merge` (integración realizada mediante Pull Request #2 en GitHub y sincronizada localmente)
4. **Repositorios remotos, sincronización y clonación:**
   * `git remote add origin https://github.com/achanampa-tudaw/tp-integrador-git-chanampa-anabel.git`
   * `git remote -v`
   * `git push -u origin main` / `git push -u origin mejora-readme`
   * `git pull origin main` (utilizado para descargar y fusionar en el repositorio local los cambios integrados en GitHub tras el merge de la Pull Request)
   * `git clone https://github.com/achanampa-tudaw/tp-integrador-git-chanampa-anabel.git copia-tp`

## Descripción del proceso
Se creó la carpeta local `tp-integrador-git-chanampa-anabel`, se inicializó el repositorio con `git init` y se estructuraron los archivos `README.md`, `ENTREGA.md` y las carpetas `docs/`, `src/` y `recursos/`. Luego de registrar los primeros commits en `main` y publicar el repositorio en GitHub, se creó la Issue #1 para mejorar la documentación. A continuación, se creó la rama `mejora-readme` con `git switch -c`, se amplió el `README.md` y se subió la rama remota para abrir la Pull Request #2, la cual fue fusionada hacia `main` y descargada localmente mediante `git pull origin main`. Finalmente, se verificó la clonación del proyecto en una carpeta paralela con `git clone`.

## Problemas encontrados
Al realizar el primer `git push` apareció el error `fatal: credential helper 'manager' told us to quit` porque la URL remota contenía el nombre de usuario delante de `@github.com` y la ventana de autenticación se había cerrado. Se resolvió limpiando la dirección con `git remote set-url origin https://github.com/achanampa-tudaw/tp-integrador-git-chanampa-anabel.git` y completando la autenticación en el navegador mediante *Sign in with your browser*.

## Reflexión final
A lo largo del trabajo práctico comprendí cómo Git permite llevar un historial ordenado y seguro de cada modificación mediante el flujo entre directorio de trabajo, área de preparación (staging) y repositorio local. Además, el uso de ramas independientes junto con Issues y Pull Requests en GitHub demostró ser una práctica fundamental para organizar mejoras sin afectar la rama principal `main` y mantener la documentación sincronizada.