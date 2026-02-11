📌 Control de Versiones - Git y GitHub


📂 Este repositorio contiene la información de los cuatro mapas mentales realizados en clase sobre Git y GitHub.


1️⃣ ¿Qué es Git y GitHub?


🟢 ¿Qué es Git?

Git es un sistema de control de versiones, sirve para guardar los cambios que hacemos en un proyecto

Es como tener un historial donde puedes:

-Guardar versiones del proyecto
-Volver a una versión anterior
-Ver qué cambió
-Trabajar en equipo sin dañar el trabajo de otros
-git funciona de manera local, es decir, en nuestro computador


🟢 ¿Qué es GitHub?

GitHub es una plataforma en internet donde podemos subir nuestros proyectos que usamos con Git

Sirve para:

-Guardar proyectos en la nube
-Compartirlos
-Trabajar en equipo
-Tener respaldo


📌 Diferencia:

Git = herramienta que vive en nuestro computador
GitHub = plataforma que vive en la nube


2️⃣ Comandos Básicos de Git


Estos son algunos comandos que vimos en clase vitual:

📍 git init

Crea un repositorio nuevo en una carpeta


📍 git status

Muestra el estado de los archivos (si están modificados o no)


📍 git add . (con ese puntito y todo)

Agrega los archivos al área de preparación (staging)


📍 git commit -m "mensaje"

Guarda los cambios oficialmente con un mensaje


📍 git log

Muestra el historial de commits


📍 git clone

Copia un repositorio remoto a nuestro computador.


📍 git push

Sube los cambios a GitHub.


📍 git pull

Trae los cambios del repositorio remoto a nuestro computador.


3️⃣ Flujo de Trabajo en Git


Git tiene un proceso básico para trabajar:

🟡 1. Working Directory

Es donde editamos los archivos.


🟡 2. Staging Area

Es donde preparamos los archivos antes de guardarlos. Se usa:

git add .

🟡 3. Repository

Es donde se guardan los cambios definitivamente. Se usa:

git commit


Estados de los archivos

Untracked → Git no lo está siguiendo

Modified → El archivo fue modificado

Staged → Está listo para guardarse

Committed → Ya está guardado en el historial


4️⃣ Repositorios Remotos en GitHub


Un repositorio remoto es el que está en internet osea github

Sirve para:

-Trabajar en equipo
-Tener respaldo
-Compartir proyectos
-Conectar repositorio local con GitHub

Se usa:

git remote add origin URL

Después:

git push -u origin main


SSH

SSH es una forma segura de conectar tu computador con GitHub sin tener que escribir la contraseña cada vez.
Funciona con una llave pública y una llave privada.


✅ Conclusión
Git es una herramienta que permite controlar versiones de un proyecto
GitHub es la plataforma donde podemos subir y compartir esos proyectos
Ambos super utiles y necesarios para nivel personal y profecional