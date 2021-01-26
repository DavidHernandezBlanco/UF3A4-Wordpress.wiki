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


Back end de la aplicación, ruta de acceso:

http://localhost/phpmyadmin/db_sql.php?db=phpmyadmin


Front end de la aplicación, ruta de acceso:

http://localhost/phpmyadmin/


htdocs, ruta de acceso:

C:/XAMPP/htdocs.

Es una carpeta donde guardaremos todos los archivos y sitios que hagamos utilizando PHP. También tiene algunos archivos y subcarpetas que se han creado al instalar XAMPP.

Database de la aplicación, ruta de acceso:

http://localhost/phpmyadmin/server_databases.php


PHP de la aplicación, ruta de acceso:

C:/XAMPP/php.

Es un lenguaje de código abierto muy popular especialmente para el desarrollo web y que puede ser incrustado en HTMP.


phpMyAdmin, ruta de acceso:

Navegador--> localhost--> phpMyAdmin

Es una herramienta que se ofrece desde los paneles de control, con la que podemos manejar y administrar nuestras bases de datos MySQL.


Widget, Wordpress Widget:

Son una parte de WordPress que realiza una función específica: Agregar contenido y estructura adicional en el documento.


Role, WordPress:
- Leer entradas.
- Escribir y editar mensajes.
- Publicar entradas.
- Instalar plugins.
- Eliminar temas.
- Crear usuarios.
- Comentarios moderados.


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
