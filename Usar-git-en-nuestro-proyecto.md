## En este documento, mostraré paso a paso el proceso de clonación de mi proyecto de github hacia mi almacenamiento local una vez instalado git. Después trabajaremos en ese proyecto y subiremos los cambios a la nube.

## DATOS ACADÉMICOS
 
### Asignatura: Introducción a la programación

### Estudiante: Carlos Sánchez

### Curso: 1ro "C"

-------------------------------------------------


### Antes de empezar a trabajar, configuré mi usuario y contraseña en git.

![user and mail](https://github.com/carlosutpl/APEB1-TALLER1/blob/main/img_config_user.png)

### Clonar git usando git clone. (Para eso ejecuté git dentro de mi carpeta Netbeans projects)
![](https://github.com/carlosutpl/APEB1-TALLER1/blob/main/img_cloning_project.png)

### Crear un nuevo proyecto de java dentro de la carpeta clonada: 
![](https://github.com/carlosutpl/APEB1-TALLER1/blob/main/img_create_project.png)

Dentro de este proyecto, escribo la salida de consola System.out.println("Ejemplo básico de Java Versionado a través de Git Manejado desde GitHub");

### Luego de trabajar en el nuevo proyecto, hacer un git status, add, commit y push para guardar los datos tanto localmente como en la nube:
![](https://github.com/carlosutpl/APEB1-TALLER1/blob/main/img_git_status_add_commit.png)

Regreso a mi repositorio en github y compruebo que, en efecto, mi nuevo proyecto está agregado.
![](https://github.com/carlosutpl/APEB1-TALLER1/blob/main/img_git_added.png)

Luego, modifico otra vez mi proyecto, con la nueva línea de instrucciones en el método main: 
Ejemplo de Java
Manejado desde GitHub
Versionado a través de Git
Creado por NombreDeUsuario

Una vez hecho eso, ejecuto un git add, git commit y git push para actualizar mi proyecto y subir los cambios a la nube. Para comprobar que todo salió bien, regreso a mi repositorio y miro los cambios: 

![](https://github.com/carlosutpl/APEB1-TALLER1/blob/main/img_second_commit_success.png)
----------------------------------------------------------------------
### Ahora creamos un proyecto 2, con el nombre proyecto02
![](https://github.com/carlosutpl/APEB1-TALLER1/blob/main/project02preview.png)

### Hacemos git status, add, commit y push para subir nuestro segundo proyecto proyecto. 

![](https://github.com/carlosutpl/APEB1-TALLER1/blob/main/img_git_status_add_commit_project02.png)

### Por último, verificamos que nuestro repositorio se haya actualizado:
![](https://github.com/carlosutpl/APEB1-TALLER1/blob/main/img_git_added_project02.png)

----------------------------------------------
**Con esto, hemos clonado un repositorio a nuestra computadora, hemos trabajado y creado otro proyecto el cuál lo volvimos a subir a la nube y después lo volvimos a actualizar. De esta manera, podemos trabajar de manera remota con solo el enlace al repositorio.**



