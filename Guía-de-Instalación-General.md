## Requerimientos:

- Apache > 2.2 (con mod_rewrite)
- MySql > 5.1
- PHP > 5.3 (opción de Short Open Tags habilitada)
- Git
- Apache SOLR (opcional)
- Memcached (opcional)

## Instalación:

1. **Clonar el Framework MXNPHP.**

 En la línea de comandos de git clonar en la carpeta de su preferencia el framework MXNPHP

 `git clone https://github.com/el-sonny/mxnphp.git`

2. **Clonar el Proyecto Mejora tu Escuela.**

 Desde la línea de comandos de git clonar en la carpeta de su preferencia el Proyecto Mejoratuescuela.

 `git clone https://github.com/imco/mte-v1.0.git`

3. **Importar la base de datos.**

 Descargar el dump de la base de datos mysql desde:

 Después crear una nueva base de datos en su servidor e importar el dump con el método de su preferencia (linea de comandos, phpmyadmin, etc). Se debe también tener un usuario de preferencia con contraseña con todos los permisos para acceder a la base de datos.

4. **Crear un Host Virtual en Apache.**

 Mejoratuescuela debe ejecutarse desde el DocumentRoot, para lograr esto se debe crear un host virtual donde además se especificará el archivo de configuración, después se hará una configuración ejemplo para un servidor local:

 ```
<VirtualHost *:80>
     DocumentRoot "/var/www/htdocs/mejoratuescuela"
     ServerName  mejoratuescuela
     ServerAlias www.mejoratuescuela
     ServerAdmin admin@localhost
        SetEnv APPLICATION_ENV "sample_config"
        <Directory "/var/www/htdocs/mejoratuescuela">
                Allow from all
                AllowOverride All
                Order allow,deny
        </Directory>
        DirectoryIndex index.html index.php
</VirtualHost>
```

 Dependiendo de su Sistema Operativo se deberá consultar la documentación de Apache para configurar el virtual host.

5. **Crear el archivo de configuración.**

 En la carpeta del proyecto encontrará una carpeta "config", dentro de la carpeta verá un archivo "config.sample_config.php" copie el archivo y renómbrelo con el valor que asignó en la configuración virtual de la siguiente manera config.<variable>.php, se recomienda que la variable esté seguida de _config para evitar que el nombre de la clase haga conflicto con alguna de las clases en uso en el proyecto.
 Abra el archivo y cambie las variables de dirección http, y base de datos. Finalmente para el valor MXNPHP dir ingrese la ruta donde clonó el framework MXNPHP.
 Abra su navegador y navegue hacia la dirección http que ha asignado a su proyecto en el virtual host, debe ver la pagina principal como aparece en mejoratuescuela.org.