#Configuración del servidor
Este tutorial se realizó para instalar y configurar Solr Cloud 4.4.0 en Ubuntu 12.04 y Zookeeper 3.4.5, es posible que existan diferencias en los pasos en versiones diferentes, sin embargo esperamos que esta guía sirva para iniciar a alguien sin un conocimiento previo en el uso de Solr.

##1. Solr Cloud.
La paqueteria de Solr consituye una plataforma de búsqueda y es parte del proyecto Apache Lucent<sup>TM</sup>, está escrito en Java y corre sobre un contenedor de servlets, como Jetty. Solr Cloud es el nombre que se le da al conjunto de herramientas de Solr para computo distribuido, ofrece tolerancia a fallas y cómputo distribuido. Zookeeper es un servicio centralizado encargado de mantaner la información de configuración, nombres, provee sincronización distribuida y servicios de grupo.

En el caso particular de MejoraTuEscuela.org, Solr ofrece la funcionalidad de búsquedas con corrección gramatical, ofreciendo cómo resultado las entradas más símilares a la consulta realizada.

Para configurar Solr Cloud partimos del hecho que Solr ya se encuentra [instalado y configurado con al menos un core funcionando](Guía-de-Instalación-General "Guía de Instalación General").

##2. Instalación de Zookeeper.
La instalación de Apache Zookeper es muy sencilla basta con descargar y descomprimir el paquete correspondiente:
<pre><code>wget http://apache.webxcreen.org/zookeeper/zookeeper-3.4.5/zookeeper-3.4.5.tar.gz
tar -xvf zookeeper-3.4.5.tar.gz</code></pre>

Creamos la carpeta de datos de Zookeeper y cambiamos el propietario, este paso es dependiente del usuario que habrá de ejecutar el proceso, en este caso utilizaremos al usuario test:
<pre><code>sudo mkdir /var/zookeeper
sudo chown -R mte:mte /var/zookeeper
</code></pre>

Asignamos un ID númerico al servidor en cuestión, por ejemplo "1", esto se hace por medio del archivo myid en la directorio de datos de Zookeeper:
<pre><code>echo 1 > /var/zookeeper/myid</code></pre>

##3. Configuración del Ensable de Zookeeper

Se le llama Ensamble de Zookeper a un conjunto de servidores Zookeeper sincronizados con la fninalidad de mantener redundancia y por ende tolerancia a fallas ante una posible caida de alguno de los servidores, para que el ensamble pueda funcionar correctamente se requiere que al menos N/2 + 1 servidores se encuentren de en linea, por esta naturaleza se sugiere utilizar un número impar de servidores. 

En este tutorial habremos de configurar nuestro ensamble con 3 servidores.

En el archivo:
<pre><code>vi zookeeper-3.4.5/conf/zoo.cfg</code></pre>

copiar la siguiente configuración, sustituyendo las IP por los valores que correspondan a los servidores que formarán el ensamble
<pre><code>tickTime=2000
dataDir=/var/zookeeper
clientPort=9983
initLimit=5
syncLimit=2
server.1=10.182.34.240:2888:3888
server.2=10.182.29.142:2888:3888
server.3=10.183.0.170:2888:3888<code></pre>

*tickTime*
	Es la unidad basica de tiempo utilizada por Zookeeper, dos veces el tickTime es el timeout, medida en milisegundos.

*dataDir*
	Ubicación para almacenar la base de datos de los snapshots, y a menos que se especifique otra cosa, el log de transacciones.

*clientPort*
	Puerto de escucha para las conecciones de los clientes.

*initLimit*
	Es el tiempo límite que tiene un servidor en el quorum para conectarse a un lider, medido en ticks.

*syncLimit*
	El tiempo máximo que puede estar un servidor fuera de sincronia.

*server.X=HOST:PORT1:PORT2*
	Esta entrada especifica la conexión con otros servidores dentro del ensable, dónde X es el ID del servidor, HOST su nombre o IP, y los puertos indican el puerto que habrá de utilizarse para conectarse con otros servidores dentro del enjembre.

##4. Inicialización de Zookeeper
Para ejecutar una instancia de Zookeeper ejecutamos el siguiente script:
<pre><code>zookeeper-3.4.5/bin/zkServer.sh start</code></pre>

###Inicialización automática
Para evitarnos la necesidad de tener e inicializar manualemnet el servicio de zookeper, podemos indicarle al sistema en que momentos iniciar o detener el servcio mediante un archivo de configuración localizado en el path /etc/init/.

Copiamos el código a continuación a un nuevo archivo
<pre><code>sudo vi /etc/init/zookeeper.conf</code></pre>

la línea 10 especifica el usuario que habrá de ejecutar el proceso, este deberá ser el mismo que el propietario de la carpeta /var/zookeeper
<pre><code>setuid mte</code></pre>

<pre><code># zookeeperservice - zookeeperservice job file
description "Zookeeper service configuration"
author "Emir Herrera <emir.herrera@imco.org.mx>"

# Stanzas
#
# Stanzas control when and how a process is started and stopped
# See a list of stanzas here: http://upstart.ubuntu.com/wiki/Stanzas#respawn

# Sets the user ID
setuid mte
# When to start the service
start on runlevel [2345]

# When to stop the service
stop on runlevel [016]

# Automatically restart process if crashed
respawn

# Essentially lets upstart know the process will detach itself to the background
expect fork

# Start the process
pre-start script
	cd /home/mte/zookeeper-3.4.5
	./bin/zkServer.sh start
end script

post-stop script
        /home/mte/zookeeper-3.4.5/bin/zkServer.sh stop
end script
</code></pre>

Ahora el Zookeeper se inicializará junto con el sistema, para detenerlo ejecutamos el siguiente comando en la consola:
<pre><code>sudo stop zookeeper</code></pre>

De forma similar para detener el servicio hacemos uso del comando:
<pre><code>sudo start zookeeper</code></pre>

###Prueba de conexión

Para validar que el servidor esté escuchando conexiones correctamente nos conectamos mediante Telnet:
<pre><code>telnet localhost 9983</code></pre>

Una salida similar a esta indica que el servidor esta recibiendo conexiones correctamente:
<pre><code>Trying 127.0.0.1...
Connected to localhost.
Escape character is '^]'.</code></pre>

##5. Configuración e inicialización automática del Solr Core MTE

###Limpieza previa de los datos
Para asegurarnos de que tenemos una instancia limpia, eliminamos cualquier dato que pueda contener el core que deseamos replicar:
<pre><code>rm /home/mte/solr-demo/mte/data/*</code></pre>

###Esquema de datos
Cuando se iniciliza Solr en modo Cloud, es necesario que el archivo de esquema incluya los campos:

...
<field name="_version_" type="long" indexed="true" stored="true"/>
<fieldType name="long" class="solr.TrieLongField" precisionStep="0" positionIncrementGap="0"/>
...

Hay que verificar que existan en el archivo:
<pre><code>vi /home/mte/solr-demo/mte/conf/schema.xml</code></pre>
De lo contrario cargar el nuevo esquema:

<pre><code><?xml version="1.0" encoding="UTF-8" ?>
<schema name="mte" version="1.5">
  <fields>
    <field name="cct" type="string" indexed="true" stored="true" required="true"/>
    <field name="nombre" type="text_es" indexed="true" stored="true" required="true"/>
    <field name="direccion" type="text_es" indexed="true" stored="true" required="true"/>
    <field name="codigo_postal" type="string" indexed="true" stored="true" required="true"/>
    <dynamicField name="*_coordinate"  type="double" indexed="true"  stored="true"/>
    <field name="nivel" type="int" indexed="true" stored="true" />
    <field name="nom_nivel" type="string" indexed="false" stored="true"/>

    <field name="promedio_general" type="float" indexed="false" stored="true" />
    <field name="promedio_matematicas" type="float" indexed="false" stored="true" />
    <field name="promedio_espaniol" type="float" indexed="false" stored="true" />

    <field name="control" type="int" indexed="true" stored="true" />

    <field name="rank_entidad" type="int" indexed="true" stored="true" />
    <field name="rank_nacional" type="int" indexed="true" stored="true" />

    <field name="entidad" type="int" indexed="true" stored="true" />
    <field name="nom_entidad" type="string" indexed="false" stored="true" required="true"/>

    
    <field name="municipio" type="int" indexed="true" stored="true" />
    <field name="nom_municipio" type="string" indexed="false" stored="true" required="true"/>

    
    <field name="localidad" type="int" indexed="true" stored="true" />
    <field name="nom_localidad" type="string" indexed="false" stored="true" required="true"/>

    <field name="poco_confiables" type="int" indexed="true" stored="true" />
    <field name="total_evaluados" type="int" indexed="true" stored="true" />
    <field name="grados" type="int" indexed="true" stored="true" />
    <field name="turno" type="int" indexed="true" stored="true" />
    <field name="_version_" type="long" indexed="true" stored="true"/> 
    <field name="text" type="text_general" multiValued="true" indexed="true" stored="false" />
    <copyField source="nombre" dest="text" />
    <copyField source="direccion" dest="text" />
  </fields>
  <uniqueKey>cct</uniqueKey>
  <types>
    <fieldType name="string" class="solr.StrField" /> 
    <fieldType name="location" class="solr.LatLonType" subFieldSuffix="_coordinate"/>
    <fieldType name="int" class="solr.TrieIntField" precisionStep="0" positionIncrementGap="0"/>
    <fieldType name="float" class="solr.TrieFloatField" precisionStep="0" positionIncrementGap="0"/>
    <fieldType name="long" class="solr.TrieLongField" precisionStep="0" positionIncrementGap="0"/>

    <fieldType name="double" class="solr.TrieDoubleField" precisionStep="0" positionIncrementGap="0"/>
    <fieldType name="text_es" class="solr.TextField">
      <analyzer>
        <tokenizer class="solr.StandardTokenizerFactory"/>
        <filter class="solr.ASCIIFoldingFilterFactory"/>
        <filter class="solr.LowerCaseFilterFactory"/>
      </analyzer>
    </fieldType>
    <fieldType name="text_general" class="solr.TextField" positionIncrementGap="100">
      <analyzer>
        <tokenizer class="solr.StandardTokenizerFactory"/>
        <filter class="solr.ASCIIFoldingFilterFactory"/>
        <filter class="solr.LowerCaseFilterFactory"/>
      </analyzer>
    </fieldType>
  </types>
</schema>
</code></pre>


###Inicialización manual
Con el parámetro *zkHost* le indicamos los hosts y puertos de Zookeeper, recordemos que es el Zookeeper quien se encarga de sincronizar la configuración y datos entre servidores
<pre><code>java -Dbootstrap_confdir=solr/mte/conf -Dcollection.configName=mte -DzkHost=10.182.34.240:9983,10.182.29.142:9983,10.183.0.170:9983 -jar start.jar > /dev/null & echo $! > /home/mte/solr.PID</code></pre>


###Inicialización automática
Para poder inicializar el Solr Core de MTE cómo un servicio más del sistema copiamos el código a continuación en un nuevo archivo

<pre><code>sudo vi /etc/init/solr-mte.conf</code></pre>

<pre><code># solr-mte - solr-mte job file
description "Solr MTE Collection service configurationº"
author "Emir Herrera <emir.herrera@gmail.com>"

# Stanzas
#
# Stanzas control when and how a process is started and stopped
# See a list of stanzas here: http://upstart.ubuntu.com/wiki/Stanzas#respawn

# Sets the user ID
setuid mte
# When to start the service
start on runlevel [2345]

# When to stop the service
stop on runlevel [016]

# Automatically restart process if crashed
respawn

# Essentially lets upstart know the process will detach itself to the background
expect fork

# Start the process
pre-start script
if [ ! -f /home/mte/solr.PID ]; then
	cd /home/mte/solr-4.4.0/example/

	java -Dbootstrap_confdir=/home/mte/solr-demo/mte/conf -Dsolr.solr.home=/home/mte/solr-demo/ -Dcollection.configName=mte -DzkHost=10.182.34.240:9983,10.182.29.142:9983,10.183.0.170:9983 -jar start.jar > /dev/null & echo $! > /home/mte/solr.PID
#	_pid="`jobs -l | awk '{print $2}'`"

#	echo $_pid > /home/mte/solr.PID
else
	echo "SOLR is running with PID `cat solr.PID`"
fi

end script

post-stop script
	kill `cat /home/mte/solr.PID`
	rm -f /home/mte/solr.PID
end script
</code></pre>

Ahora el Core se inicializará junto con el sistema, para detenerlo ejecutamos el siguiente comando en la consola:
<pre><code>sudo stop solr-mte</code></pre>

De forma similar para detener el servicio hacemos uso del comando:
<pre><code>sod start solr-mte</code></pre>

###Prueba de conexión
Puedes verificar el correcto funcionamiento del core mediante un browser en:

<pre><code>http://localhost:8983/solr/#/mte</code></pre>

###Carga de datos
La metodología es igual que para un solo Core:

<pre><code>java -Dauto -Durl=http://localhost:8983/solr/mte/update -jar /home/mte/solr-4.4.0/mte/exampledocs/post.jar data-file.csv</code></pre>



##Referencias
[Solr Wiki (Ingles)](https://wiki.apache.org/solr/SolrCloud)
[Documentation Apache Solr](https://zookeeper.apache.org/doc/r3.3.4/zookeeperStarted.html)
