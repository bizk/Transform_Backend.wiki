# How to use git guide
Breve guia para el uso basico y eficiente de git.

***

A la hora de usar git tenemos dos alternativas,usar la ibterfaz grafica o usar la terminal/consola **ALtamente recomendado**

Para implementar cambios a produccion/master primero tienen que pasar por una rama, luego hacer pull request y recien ahi (una vez testeada la correcta funcionabilidad y resolucion de cualquier diferencia) mergera a master

### NUNCA IR DIRECTO A MASTER

* **Obener repositorio:** Para obtener los archivos del repositorio hay dos formas, o descargamos de la seccion "code" el zip y lo extraemos en la carpeta deseada, o, desde la consola nos paramos sobre la carpeta donde deseamos que se cree la carpeta del repositorio y ejecutamos el siguiente comando:

  `git clone https://github.com/bizk/Transform_Backend.git`

* **Priimera vez:** Si es la primera vez que vas a pushear tus cambios, desde la consola tenes que crear tu rama tenes que ejecutar los siguientes comandos

  1. `git branch [nombre que tendra la rama]` Este comando crea la rama desde donde estamos parados (por defecto es master)

  2. `git checkout [nombre de la rama creada]` Nos parara sobre nuestra rama para subir todos nuestros cambios alli.

* **Para subir cambios:** A la hora de subir los cambios se debe realizar el siguiente procedimiento

  1. `git checkout [nombre de la rama creada]` Nos parara sobre nuestra rama para subir todos nuestros cambios alli.

  2. `git satus` Nos mostrara en ROJO aquellos cambios que no guardaremos y en VERDE aquellos que si.

  ### Nota: solo guardar archivos de la carpeta src/ EL RESTO NO!!!!!

  3. `git add [archivo1] [archivo2]` Agregamos os archivos que vamos a agregar a nuestra rama (lo mejor es ir copiando uno por uno, NUNCA PERO NUNCA HACER "GIT ADD ."

  4. `git satus` Chequeamos que lo que queremos sera agregado.

  5. `git commit -m "[mensaje del commit]"` con esto es como si subieramos una versin de nuestros archivos pero no lo subimos todavia al reposotorio web

  6. `git push` Enviamos nuestros cambios a nuestra rama para que queden listos.

