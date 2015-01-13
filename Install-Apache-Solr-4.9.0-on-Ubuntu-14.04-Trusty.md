1. Prerequisitos: Instalación de Java 1.7
<pre><code>apt-get install openjdk-7-jre -y</code></pre>

1. Creación de un usuario de sistema
Un usuario de sistema es muy parecido a un usuario normal, con la diferencia de que por default no se crea un directorio HOME, tambien su UID es distinto al rango de UID asignados para usuarios normales, i.e. aquellos que tienen interacción con el sistema. Este tipo de usuarios se utiliza comunmente para correr procesos demonio.
<pre><code>useradd -rmd /usr/lib/solr solr
su - solr</pre></code>

3. Descargar Apache Solr 4.9.0
<pre><code>wget http://archive.apache.org/dist/lucene/solr/4.9.0/solr-4.9.0.tgz
tar -xvf solr-4.9.0.tgz</pre></code>

4. Descargar los datos en CSV y el Schema del core para Solr.
<pre><code>cd solr-4.9.0
cp -r example/ imco
mkdir -p ~/solr-4.9.0/imco/multicore/mejoratuescuela/conf/
mv ~/solr-4.9.0/imco/multicore/solr.xml ~/solr-4.9.0/imco/multicore/solr.xml.bk
wget -O ~/solr-4.9.0/imco/multicore/solr.xml https://raw.githubusercontent.com/imco/mte-v1.0/master/INSTALL/solr-4.9.0/solr.xml
wget -O ~/solr-4.9.0/imco/multicore/mejoratuescuela/conf/schema.xml https://raw.githubusercontent.com/imco/mte-v1.0/master/INSTALL/solr-4.9.0/schema.xml
wget -O ~/solr-4.9.0/imco/multicore/mejoratuescuela/conf/solrconfig.xml https://raw.githubusercontent.com/imco/mte-v1.0/master/INSTALL/solr-4.9.0/solrconfig.xml
wget -O ~/solr-4.9.0/imco/multicore/mejoratuescuela/escuelas_solr.latest.csv.tar.gz http://3903b795d5baf43f41af-5a4e2dc33f4d93e681c3d4c060607d64.r40.cf1.rackcdn.com/escuelas_solr.latest.csv.tar.gz
tar zxvf ~/solr-4.9.0/imco/multicore/mejoratuescuela/escuelas_solr.latest.csv.tar.gz -C ~/solr-4.9.0/imco/multicore/mejoratuescuela/
cd imco
java -Dsolr.solr.home=/usr/lib/solr/solr-4.9.0/imco/multicore -jar /usr/lib/solr/solr-4.9.0/example/start.jar &
java -Durl=http://localhost:8983/solr/mte/update -Dtype=text/csv -jar exampledocs/post.jar multicore/mejoratuescuela/escuelas_solr.latest.csv
exit
</code></pre>

5. Copiar crear el archivo /etc/init/solr.conf con el siguiente contenido:
```
wget -O /etc/init/solr.conf https://raw.githubusercontent.com/imco/mte-v1.0/master/INSTALL/solr-4.9.0/solr.conf

[PostgreSQL on Ubuntu 14.04](../Install-PostgreSQL-9.3-on-Ubuntu-14.04) | [Memcached on ubuntu 14.04](../Install-Memcached-on-Ubuntu-14.04)