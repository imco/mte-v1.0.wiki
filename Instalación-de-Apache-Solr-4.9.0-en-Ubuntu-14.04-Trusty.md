1. Prerequisitos: Instalación de Java 1.7
<pre><code>apt-get install openjdk-7-jre</code></pre>

1. Creación de un usuario de sistema
Un usuario de sistema es muy parecido a un usuario normal, con la diferencia de que por default no se crea un directorio HOME, tambien su UID es distinto al rango de UID asignados para usuarios normales, i.e. aquellos que tienen interacción con el sistema. Este tipo de usuarios se utiliza comunmente para correr procesos demonio.
<pre><code>useradd -rmd /usr/lib/solr solr
su - solr</pre></code>

3. Descargar Apache Solr 4.9.0
<pre><code>wget http://mirror.metrocast.net/apache/lucene/solr/4.9.0/solr-4.9.0.tgz
tar -xvf solr-4.9.0.tgz</pre></code>

4. Descargar los datos en CSV y el Schema del core para Solr.
<pre><code>cd solr-4.9.0
cp -r example/ imco
[FALTA CODIGO--- wget; tar -xf]
java -Dsolr.solr.home=/usr/lib/solr/solr-4.9.0/multicore/multicore -jar /usr/lib/solr/solr-4.9.0/multicore/start.jar &
java -Durl=http://localhost:8983/solr/mte/update -Dtype=text/csv -jar exampledocs/post.jar multicore/mejoratuescuela/escuelas-solr.csv
</code></pre>

5. Copiar crear el archivo /etc/init/solr.conf con el siguiente contenido:
<pre><code>
vi /etc/init/solr.conf
</code></pre>

<pre><code>
# solr-mte - solr-mte job file
description "Solr MTE Collection service configurationº"
author "Emir Herrera "

# Stanzas
#
# Stanzas control when and how a process is started and stopped
# See a list of stanzas here: http://upstart.ubuntu.com/wiki/Stanzas#respawn

# Sets the user ID
setuid solr

# When to start the service
start on runlevel [2345]

# When to stop the service
stop on runlevel [016]

# Automatically restart process if crashed
respawn

# Essentially lets upstart know the process will detach itself to the background
expect fork

# Start the process

script
        cd /usr/lib/solr/solr-4.9.0/imco/
        exec java -Dsolr.solr.home=/usr/lib/solr/solr-4.9.0/imco/multicore -jar /usr/lib/solr/solr-4.9.0/imco/start.jar &
end script
</pre></code>

# Zookeeper
1. Descargar Zookeeper
<pre><code>
useradd -rmd /var/zookeeper zookeeper
su - zookeeper
wget http://www.trieuvan.com/apache/zookeeper/stable/zookeeper-3.4.6.tar.gz
tar -xvf zookeeper-3.4.6.tar.gz
mkdir data
echo 1 > data/myid
</code></pre>

2. Escribir el archivo de configuración para Zookeeper
<pre><code>vi /var/zookeeper/zookeeper-3.4.6/conf/zoo.cfg</code></pre>

<pre><code>
tickTime=2000
dataDir=/var/zookeeper/data
clientPort=9983
initLimit=5
syncLimit=2
server.1=10.208.134.25:2888:3888
server.2=10.208.129.52:2888:3888
</code></pre>

3. Configuración del servicio Zookeeper, escribir en el archivo `vi /etc/init/zookeeper.conf`:
<pre><code>
# zookeeperservice - zookeeperservice job file
description "Zookeeper service configuration"
author "Emir Herrera "

# Stanzas
#
# Stanzas control when and how a process is started and stopped
# See a list of stanzas here: http://upstart.ubuntu.com/wiki/Stanzas#respawn

# Sets the user ID
setuid zookeeper
# When to start the service
start on runlevel [2345]

# When to stop the service
stop on runlevel [016]

# Automatically restart process if crashed
respawn

# Essentially lets upstart know the process will detach itself to the background
expect fork

# Start the process
exec /var/zookeeper/zookeeper-3.4.6/bin/zkServer.sh start

post-stop script
        /var/zookeeper/zookeeper-3.4.6/bin/zkServer.sh stop
end script
</code></pre>

