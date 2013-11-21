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

 Desde la línea de comandos de git clonar en la carpeta de su preferencia el proyecto Mejoratuescuela.

 `git clone https://github.com/imco/mte-v1.0.git`

3. **Importar la base de datos.**

 Descargar el dump de la base de datos mySQL desde:
 [https://www.dropbox.com/s/3mpv78y9ukv8gsk/mejoratuescuela.sql](https://www.dropbox.com/s/3mpv78y9ukv8gsk/mejoratuescuela.sql)


 Después crear una nueva base de datos en su servidor e importar el dump con el método de su preferencia (linea de comandos, phpmyadmin, etc). Se debe también tener un usuario de preferencia con contraseña con todos los permisos para acceder a la base de datos.

4. **Crear un Host Virtual en Apache.**

 Mejoratuescuela debe ejecutarse desde el DocumentRoot, para lograr esto se debe crear un host virtual donde además se especificará el archivo de configuración, después se hará una configuración.

 Ejemplo para un servidor local:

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

 Re-emplaze las rutas (/var/www/htdocs/mejoratuescuela)con la ruta donde ha guardado su proyecto.
 El ServerName y ServerAlias igual deberán llevar los valores relevantes según la configuración de su servidor.  
 En la linea:
 `SetEnv APPLICATION_ENV "sample_config"`
 Reemplaze sample_config por el nombre que le quiera asignar a su archivo de configuración dentro del software. Recomendamos usar el sufijo _config para evitar conflictos de clases.

 Dependiendo de su Sistema Operativo se deberá consultar la documentación de Apache para configurar el virtual host.

5. **Crear el archivo de configuración.**

 En la carpeta del proyecto encontrará una carpeta "config", dentro de la carpeta verá un archivo "config.sample_config.php" copie el archivo y renómbrelo con el valor que asignó en la configuración virtual de la siguiente manera config.\<variable\>.php.
 Abra el archivo y cambie las variables de dirección http, y base de datos. Tambien cambie el nombre de la clase y el constructor al que asigno como nombre del archivo. Finalmente para el valor MXNPHP dir ingrese la ruta donde clonó el framework MXNPHP.
 Abra su navegador y navegue hacia la dirección http que ha asignado a su proyecto en el virtual host, debe ver la pagina principal como aparece en mejoratuescuela.org.

6. **Configurar direccion de servidor SOLR (opcional)**
 Si instalo un servidor de SOLR debe agregar a su archivo de configuración la siguiente linea dentro del constructor:

 `$this->solr_server = 'http://<url de su servidor>';`

7. **Instalar blog (opcional)**

 Consulte esta pagina para instalar el blog:
 https://github.com/imco/mte-v1.0/wiki/Guia-de-Instalaci%C3%B3n-Blog