Welcome to the UF2217 wiki!

Alejandra   Diferencias entre Git y Github
Carlos  ¿Que hace el comando Git status?
Ivette  Diferencia entre Untrack y Not staged
Untrack significa que un archivo está siendo rastreado por git
Not staged es cuando no ha sido preparado

Leo Diferencia entre Stage zone y Git Repo
Germán  Diferencia entre Add y Commit
Patricia    Diferencia entre Pull y Push
Miriam  Diferencia entre Push y Push Request
Suzy    Comandos Git más utilizados

Mónica  ¿Cómo empezar a trabajar con GIT?
Git es una herramienta muy poderosa para el control de versiones y colaboración en proyectos de desarrollo. Aquí te dejo una guía básica para comenzar a trabajar con Git: ### 1. **Instalación**
 - **En Windows**: Descarga e instala Git desde [git-scm.com](https://git- scm.com/). Puedes usar el instalador para configurar opciones como el editor predeterminado y la integración con la terminal. - **En macOS**: Puedes instalar Git usando Homebrew con `brew install git`, o bien descargar el instalador desde [git-scm.com](https://git-scm.com/). 
 - **En Linux**: Usa el gestor de paquetes de tu distribución. Por ejemplo, en Ubuntu puedes usar `sudo apt-get install git`. ### 2. **Configuración Inicial** Después de instalar Git, es importante configurarlo con tu nombre y correo electrónico, ya que estas configuraciones se usarán en tus commits. Abre una terminal y ejecuta los siguientes comandos: ```bash git config --global user.name "Tu Nombre" git config --global user.email "tuemail@example.com" ``` ### 3. ** Crear un Repositorio Nuevo** Para iniciar un nuevo proyecto con Git: 1. Navega al directorio donde quieres crear el repositorio o crea uno nuevo: ```bash mkdir mi-proyecto cd mi-proyecto ``` 
 
 
Marko   Crear un directorio de trabajo GIT. Descargar un repositorio On-Line en mi carpeta local

Carlos  ¿Que hace el comando Git status?
El comando git status se utiliza para mostrar el estado del directorio de trabajo y del área de preparación en un repositorio Git: 
- Muestra los cambios preparados: Archivos que están listos para ser confirmados (committed).
- Muestra los cambios no preparados: Archivos que han sido modificados pero aún no están preparados para la confirmación.
- Muestra los archivos sin seguimiento: Archivos que no están siendo rastreados por Git1.

Este comando es útil para ver qué cambios se han hecho en tu proyecto antes de confirmar esos cambios. 


Alejandra   Diferencias entre Git y Github
Git es un sistema de control de versiones que permite gestionar y seguir cambios en el código de manera local.

GitHub es una plataforma online que utiliza Git para alojar repositorios y facilitar la colaboración entre desarrolladores, permitiendo trabajar en equipo de forma remota.

Git = herramienta para gestionar versiones localmente.
GitHub = servicio en la nube para compartir y colaborar en proyectos usando Git.

Leo Diferencia entre Stage zone y Git Repo

- Staging Area es una zona intermedia donde se guardan temporalmente los cambios antes de confirmarlos (commit) al repositorio.

Función: Permite preparar los cambios que quieres incluir en tu próxima confirmación. Puedes añadir archivos al staging area usando el comando git add.
Estado: Los archivos en esta área están en un estado “staged” (preparado) y listos para ser confirmados.
Uso: Es útil para revisar y organizar los cambios antes de confirmar (hacer un commit) definitivo.


- Repositorio de Git es el lugar donde se almacenan todas las versiones del proyecto. Contiene el historial completo de todos los cambios realizados.

Función: Guarda de manera permanente los cambios confirmados. Cada commit crea una nueva versión del proyecto en el repositorio.
Estado: Los archivos en el repositorio están en un estado confirmado (“committed”).
Uso: Permite colaborar con otros desarrolladores, entonses puedes hacer la copia local, compartir y sincronizar el repositorio con otros usuarios.

Conclusión:El Staging Area es una zona temporal para preparar cambios, mientras que el Repositorio de Git es el almacenamiento permanente de todas las versiones del proyecto.


En Git, los términos pull y push hacen referencia a la sincronización de cambios entre tu repositorio local y un repositorio remoto (como GitHub, GitLab, etc.).
1. git pull:
•   Definición: Este comando se utiliza para traer cambios desde el repositorio remoto hacia tu repositorio local y automáticamente fusionarlos en la rama activa.
•   Qué hace: Combina dos operaciones:
o   Primero, realiza un fetch, que descarga los últimos cambios del repositorio remoto.
o   Luego, hace un merge para fusionar esos cambios con tu copia local.
•   Cuándo usarlo: Usas git pull cuando quieres actualizar tu repositorio local con los últimos cambios del repositorio remoto. Es útil antes de empezar a trabajar para asegurarte de que estás trabajando con la última versión del código.
•   Esto descargaría y fusionaría los cambios de la rama main del repositorio remoto.
2. git push:
•   Definición: Este comando se utiliza para subir los cambios de tu repositorio local al repositorio remoto.
•   Qué hace: Envía tus commits locales (cambios confirmados) al repositorio remoto, actualizando su contenido.
•   Cuándo usarlo: Usas git push cuando ya has hecho cambios en tu repositorio local, los has confirmado con un commit, y quieres compartir esos cambios en el repositorio remoto para que otros puedan acceder a ellos.
•   Esto subiría tus commits de la rama main de tu repositorio local al repositorio remoto.
Diferencias clave:
•   Dirección de los cambios:
o   git pull: Traes los cambios desde el remoto hacia tu local.
o   git push: Envías los cambios desde tu local hacia el remoto.
•   Momento de uso:
o   git pull es más común antes de empezar a trabajar para asegurarte de que tienes la versión más reciente del código.
o   git push lo usas al finalizar tu trabajo, después de confirmar tus cambios, para compartir tu progreso con otros.


SUZY 

1. git init
Descripción: Inicializa un nuevo repositorio de Git en el directorio actual.
Uso:
bash
Copiar código
git init
2. git clone
Descripción: Clona un repositorio remoto en tu máquina local.
Uso:
bash
Copiar código
git clone <url-del-repositorio>
3. git status
Descripción: Muestra el estado actual del directorio de trabajo, es decir, los archivos modificados, añadidos o eliminados.
Uso:
bash
Copiar código
git status
4. git add
Descripción: Añade archivos al "staging area" (área de preparación) para incluirlos en el próximo commit.
Uso:
bash
Copiar código
git add <archivo>         # Añade un archivo específico
git add .                 # Añade todos los archivos modificados
5. git commit
Descripción: Guarda los cambios del "staging area" en el historial del repositorio.
Uso:
bash
Copiar código
git commit -m "Mensaje del commit"    # Commit con mensaje
git commit -a -m "Mensaje del commit" # Añade y comitea todos los archivos modificados y rastreados
6. git push
Descripción: Sube los commits locales a un repositorio remoto.
Uso:
bash
Copiar código
git push origin <rama>  # Sube los cambios a la rama específica en el repositorio remoto
7. git pull
Descripción: Descarga y fusiona los cambios del repositorio remoto con la rama actual local.
Uso:
bash
Copiar código
git pull origin <rama>  # Descarga y fusiona los cambios de la rama en remoto
8. git branch
Descripción: Lista las ramas disponibles o crea una nueva.
Uso:
bash
Copiar código
git branch              # Lista todas las ramas locales
git branch <nombre>      # Crea una nueva rama
git branch -d <nombre>   # Elimina una rama
9. git checkout
Descripción: Cambia de rama o restaura archivos.
Uso:
bash
Copiar código
git checkout <nombre>         # Cambia a una rama específica
git checkout -b <nombre>      # Crea y cambia a una nueva rama
git checkout -- <archivo>     # Restaura un archivo modificado
10. git merge
Descripción: Fusiona los cambios de una rama en la rama actual.
Uso:
bash
Copiar código
git merge <rama>   # Fusiona la rama especificada en la rama actual
11. git fetch
Descripción: Descarga los cambios del repositorio remoto pero no los fusiona con la rama local.
Uso:
bash
Copiar código
git fetch origin   # Descarga los cambios remotos, pero no los aplica
12. git remote
Descripción: Administra los repositorios remotos.
Uso:
bash
Copiar código
git remote -v                  # Lista los repositorios remotos
git remote add <nombre> <url>  # Añade un repositorio remoto
git remote remove <nombre>     # Elimina un repositorio remoto
13. git log
Descripción: Muestra el historial de commits.
Uso:
bash
Copiar código
git log                # Muestra el historial completo
git log --oneline       # Muestra el historial en una sola línea por commit
git log -p              # Muestra los cambios detallados por commit
14. git diff
Descripción: Muestra las diferencias entre los archivos modificados y los últimos commits o entre dos ramas.
Uso:
bash
Copiar código
git diff                 # Muestra las diferencias entre archivos modificados y el último commit
git diff <rama1> <rama2> # Muestra las diferencias entre dos ramas
15. git stash
Descripción: Guarda temporalmente los cambios no comiteados para limpiar el directorio de trabajo.
Uso:
bash
Copiar código
git stash               # Guarda los cambios no comiteados
git stash apply         # Restaura los cambios guardados con stash
git stash drop          # Elimina los cambios guardados en el stash
16. git rebase
Descripción: Reaplica commits de una rama sobre otra, reescribiendo el historial.
Uso:
bash
Copiar código
git rebase <rama>        # Aplica los cambios de la rama especificada sobre la rama actual
17. git reset
Descripción: Deshace cambios en los commits, el staging area o el directorio de trabajo.
Uso:
bash
Copiar código
git reset --soft <commit>    # Deshace los commits, pero mantiene los cambios en staging
git reset --hard <commit>    # Deshace los commits y los cambios en el directorio de trabajo
