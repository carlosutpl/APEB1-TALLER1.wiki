## DATOS ACADÉMICOS
 
### Asignatura: Introducción a la programación

### Estudiante: Carlos Sánchez

### Curso: 1ro "C"

-------------------------------------------------

## 1. INSTALACIÓN DEL LENGUAJE DE PROGRAMACIÓN DE ALTO NIVEL: JAVA 

-Descargamos el JDK **(JAVA DEVELOPMENT KIT)** del [Repositorio Oracle](https://www.oracle.com/java/technologies/downloads/#jdk21-windows) 

**(Seleccionar la opciòn del instalador)**
![Instalador ](https://github.com/carlosutpl/APEB1-TALLER1/blob/main/img_installer.png)

-----------------------------------------------------
## 2. INSTALAR EL JDK 

Una vez descargado nuestro instalador, procedemos a seguir todos los pasos dentro de este. Una vez terminado el proceso, nos deberìa salir un recuadro asì: 

![Instalaciòn hecha ](https://github.com/carlosutpl/APEB1-TALLER1/blob/main/img_done_installer.png)

-----------------------------------------------------
## 3. Configurar PATH de java.

Para esto, tendremos que ir a nuestra carpeta bin dònde instalamos java en los pasos anteriores.

Por defecto, suele estar en: **Disco local C / Archivos de programa / Java / jdk-21**. 

Una vez dentro de esta carpeta, seleccionamos la carpeta **bin**:

![bin](https://github.com/carlosutpl/APEB1-TALLER1/blob/main/img_bin.png)

Una vez dentro, copiamos la ruta de la carpeta. **(Ctrl + V)**

![Ruta bin](https://github.com/carlosutpl/APEB1-TALLER1/blob/main/img_java_bin.png)

Luego, abrimos la configuraciòn del sistema. (Buscar configuraciòn en el buscador y abrir el programa). 

Seleccionamos **Sistema/Acerca de/Configuraciòn avanzada del sistema**

![SISTEMA :D ](https://github.com/carlosutpl/APEB1-TALLER1/blob/main/img_system.png)


Dentro de la configuraciòn del sistema, abrimos las variables de entorno, luego en las variables del sistema seleccionamos la carpeta "PATH"

Seleccionamos nuevo, copiamos la ruta de la carpeta bin que tenemos seleccionada y aceptamos


![Copiar path](https://github.com/carlosutpl/APEB1-TALLER1/blob/main/java_copy.png)

-----------------------------------------------------
## 4. Crear home dentro de las variables del sistema

Por ùltimo, regresamos a la carpeta bin dònde copiamos la ruta y regresamos una carpeta atràs. **(La carpeta jdk-21)**

Copiamos la ruta de esta carpeta

Luego, nos vamos a crear nueva variable del sistema. La nombramos como: **JAVA_HOME** y en valor de la variable copiamos la ruta, le damos en aceptar

![Java home](https://github.com/carlosutpl/APEB1-TALLER1/blob/main/img_java_home.png)

-----------------------------------------------------
## 5. Comprobar que JAVA se encuentre correctamente instalado.

Una vez terminado todo lo anterior, apretamos **Windows + R**. Escribimos **cmd** y se nos abrirà la consola.

Dentro, escribimos el siguiente comando: **java --version.**

Si java y el JDK se instalaron correctamente, nos mostrarà la versiòn actual:

![java cmd](https://github.com/carlosutpl/APEB1-TALLER1/blob/main/img_java_installer.png)
-----------------------------------------------------
## 6. Descargar e instalar Netbeans para windows.

Nos dirigimos a la [pàgina oficial de netbeans](https://netbeans.apache.org/download/nb19/index.html) y descargamos la versiòn màs reciente con el instalador para la versiòn de Windows 10.


![](https://github.com/carlosutpl/APEB1-TALLER1/blob/main/img_net_benas.png)


Luego, ejecutamos el archivo instalador y seguimos los pasos de la instalaciòn. En la parte de ubicaciòn podemos dejar todo por defecto

![paths](https://github.com/carlosutpl/APEB1-TALLER1/blob/main/img_paths.png)

Una vez instalado netbeans, lo abrimos y seleccionamos en **crear nuevo proyecto**:

![new project](https://github.com/carlosutpl/APEB1-TALLER1/blob/main/img_new_netbeans.png)

Seleccionamos la opciòn de **Java with Ant** y despuès en **Java application: **

![Config netbeans](https://github.com/carlosutpl/APEB1-TALLER1/blob/main/img_netbenas_config.png)

-----------------------------------------------------
**7. Crear un hola mundo.**

Finalmente, una vez nuestro proyecto se haya creado, se nos abrirá nuestra clase, dentro de nuestro **método main**, introducimos la siguiente línea de còdigo: **System.out.println("Hola mundo");**

![holamundo](https://github.com/carlosutpl/APEB1-TALLER1/blob/main/img_run_holamndo.png)

Damos click derecho en nuestra àrea de trabajo y seleccionamos >> **Run file**

Nuestro programa se ejecutarà, mostrando nuestro hola mundo:

![success](https://github.com/carlosutpl/APEB1-TALLER1/blob/main/img_success.png)




