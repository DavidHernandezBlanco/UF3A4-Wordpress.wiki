UF3A4-WordPress

Requerimientos necesarios para instalar un gestor de archivos:

Apache: Servicio de HTTP

PHP v7.4+

MySQL v5.6+ o MariaDB v10.1+

Mod_Rewrite o similar para URL amigables.


Identificación de las versiones utilizadas de los elementos involucrados:
XAMPP para Windows 10 (PHP 8.0.0):

![](https://github.com/DavidHernandezBlanco/UF3A4-Wordpress/blob/main/Xampp.PNG)


Wordpress para Windows 10 (WordPress 5.6).

![](https://github.com/DavidHernandezBlanco/UF3A4-Wordpress/blob/main/wordpresss.PNG)

Glosario:

Back end: Es la parte que ve el programador, con todo escrito en un lenguaje difícil de comprender para el usuario promedio. En el caso de WordPress seria el wp-admin de WordPress (http://localhost/wordpress/wp-admin/).

Front end: Es la parte que ve el cliente/usuario de la pagina, todo más estético y comprensible para este. En el caso de WordPress es la pagina en si que estamos creando (http://localhost/wordpress/).

Database: Es donde se almacena los datos en colección organizada de datos a los que se accede electrónicamente desde un sistema informático. En este caso estaría en phpMyAdmin (http://localhost/phpmyadmin/db_structure.php?server=1&db=wordpress).

htdocs: donde se almacena localmente los datos sobre WordPress. Se encuentra en la carpeta de XAMPP, en el disco que la hayamos instalado (C:\xampp\htdocs).

PHP: Es un lenguaje de scripting del lado del servidor que está incrustado en HTML. La mayor parte del núcleo del software de WordPress está escrito en PHP.

phpMyAdmin: Es una herramienta para administrar MySQL a través de un navegador web. En el caso de WordPress nos permite crear con comodidad una base de datos para nuetro WordPress (http://localhost/phpmyadmin/index.php).

Role: Es el control que tiene un usuario respecto a WordPress. Dependiendo del rol se tiene un usuario puede modificar más o no puede según el nivel que tenga.

Servidor Web: Apache, por ejemplo, es un programa que utiliza HTTP para servir los archivos que forman páginas Web a los usuarios, en respuesta a sus solicitudes, que son reenviados por los clientes HTTP de sus ordenadores.

Widget, WordPress Widgets: Es un elemento de una interfaz gráfica de usuario que muestra información o proporciona una forma específica para que un usuario interactúe con una aplicación. En WordPress, los widgets son bloques de contenido que puede agregar a las barras laterales, pies de página y otras áreas de su sitio para proporcionar una manera simple y fácil para que los usuarios de WordPress controlen el diseño y el contenido de su sitio sin tener que codificar.

**Instalar XAMPP:**

**1. Descargamos desde la página oficial y accedemos al instalador:**


![](https://github.com/DavidHernandezBlanco/UF3A4-Wordpress/blob/main/Captura1.PNG)


**2. Solo utilizaremos unas opciones de las establecidas por defecto:**


![](https://github.com/DavidHernandezBlanco/UF3A4-Wordpress/blob/main/Captura2.PNG)


**3. Seleccionamos la carpeta donde quieres que inicie la instalación:**


![](https://github.com/DavidHernandezBlanco/UF3A4-Wordpress/blob/main/Captura3.PNG)


**4. Nos sale una ventana para instalar otra aplicaciones, no seleccionamos la casilla y seguimos adelante:**


![](https://github.com/DavidHernandezBlanco/UF3A4-Wordpress/blob/main/Captura17.PNG)


**5. Empieza a instalar XAMPP:**


![](https://github.com/DavidHernandezBlanco/UF3A4-Wordpress/blob/main/Captura5.PNG)


**6. Si salta el firewall, permitimos el acceso para que no bloquee algunas características:**


![](https://github.com/DavidHernandezBlanco/UF3A4-Wordpress/blob/main/Captura6.PNG)


**7. Se completa la instalación y finalizamos:**


![](https://github.com/DavidHernandezBlanco/UF3A4-Wordpress/blob/main/Captura7.PNG)


**8. Se abrirá el panel de control automáticamente y seleccionamos los servicios: Apache y MySQL**


![](https://github.com/DavidHernandezBlanco/UF3A4-Wordpress/blob/main/Captura9.PNG)


**9. Ahora en nuestro navegador podemos escribir localhost y nos aparece esta ventana donde podemos configurar XAMPP:**
 

![](https://github.com/DavidHernandezBlanco/UF3A4-Wordpress/blob/main/Captura10.PNG)


**10. Para configurar XAMPP pulsamos en la parte derecha arriba de la ventana donde pone phpMyAdmin:**


![](https://github.com/DavidHernandezBlanco/UF3A4-Wordpress/blob/main/Captura11.PNG)


**11. Creamos una nueva base de datos llamada wordpress:**


![](https://github.com/DavidHernandezBlanco/UF3A4-Wordpress/blob/main/Captura12.PNG)


**12. Donde nos debe salir en la tabla de bases de datos:**


![](https://github.com/DavidHernandezBlanco/UF3A4-Wordpress/blob/main/Captura15.PNG)


**13.Después de haber crear la base de datos debemos seleccionar una serie de privilegios:**


![](https://github.com/DavidHernandezBlanco/UF3A4-Wordpress/blob/main/Captura16.PNG)


14. Establecemos los privilegios y ya podemos continuar con la instalación de WordPress:


![](https://github.com/DavidHernandezBlanco/UF3A4-Wordpress/blob/main/Captura18.PNG)


* Instalar WordPress:

1. Descargamos WordPress desde la página oficial y se instala una carpeta comprimida.


![](https://github.com/DavidHernandezBlanco/UF3A4-Wordpress/blob/main/WordPress1.PNG)


2. Antes de todo hay que iniciar XAMPP, copiar la carpeta descomprimida donde hemos instalado XAMPP anteriormente y pegarla en htdocs:


![](https://github.com/DavidHernandezBlanco/UF3A4-Wordpress/blob/main/WordPress2.PNG)


3. Una vez pegada la carpeta escribimos en nuestro navegador localhost/wordpress, que es el nombre del proyecto, nos saldrá esta ventana:


![](https://github.com/DavidHernandezBlanco/UF3A4-Wordpress/blob/main/WordPress3.PNG)


4. Seleccionamos "Vamos a ello!", seguidamente llegamos a la ventana donde introduciremos los datos de nuestro proyecto, en este caso no pondremos contraseña y el nombre de usuario será root:


![](https://github.com/DavidHernandezBlanco/UF3A4-Wordpress/blob/main/WordPress4.PNG)


5. Empezamos con la instalación:


![](https://github.com/DavidHernandezBlanco/UF3A4-Wordpress/blob/main/WordPress5.PNG)


6. En este punto debemos escribir la información previa donde introduciremos el nombre del sitio y el nombre de usuario que lo llamaremos "admin", también la contraseña y nuestro correo, una vez hecho esto, le damos a "Instalar Wordpress":


![](https://github.com/DavidHernandezBlanco/UF3A4-Wordpress/blob/main/WordPress6.PNG)


7. Ya hemos instalado WordPress, continuamos y seleccionamos "Acceder" para introducir nuestra contraseña y nombre de usuario:


![](https://github.com/DavidHernandezBlanco/UF3A4-Wordpress/blob/main/WordPress7.PNG)


8. Introducimos el nombre de usuario o correo electrónico que hemos puesto anteriormente junto a la contraseña:


![](https://github.com/DavidHernandezBlanco/UF3A4-Wordpress/blob/main/WordPress8.PNG)


9. Por último accedemos y nos redirige a nuestro escritorio de WordPress donde ya puedes comenzar a utilizar este servicio:


![](https://github.com/DavidHernandezBlanco/UF3A4-Wordpress/blob/main/WordPress9.PNG)

FIN!