*******************
## Configuración
*******************

Para que tu proyecto funcione correctamente, por favor realiza o verifica los siguientes pasos:

1)  Cambia el nombre de la carpeta my_ci por un nombre logíco para tu proyecto.

2)  En el archivo .htaccess modifique la linea
    RewriteRule ^(.*)$ /my_ci/index.php/$1 [L]
    donde dice my_ci ponga el nombre del paso 1.

3)  Si es tu primera vez con CodeIgniter o My CI, y esta en un entorno Windows, recuerde que en ocasiones es necesario
    hacer la siguiente modificación para el correcto funcionamiento local:

    En la carpeta de tu servidor local (Wamp, Xampp, AppServ, entre otros) hubica la carpeta *apache/conf*, en el caso
    de <b>Xampp</b> esta en *C:\\xampp\\apache\\conf*, y edita el archivo httpd.conf de esta forma:

    1)  En la línea donde ponga LoadModule rewrite_module modules/mod_rewrite.so debes de asegurarte de que no está
        comentada, es decir, que no tenga delante el símbolo #.

    2)  En la línea donde ponga AllowOverride debes de asegurarte que quede así::

            <Directory />
              AllowOverride All
              Require all denied
            </Directory>

En este caso se ha cambiado “All” detrás de AllowOverride (antes era un None) y con esto ya ha funcionado.

¡Y puff! eso es todo.