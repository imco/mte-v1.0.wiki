###Configuración del servidor
Nota: La siguiente configuración fue realizada para ubuntu 12.04. No nos hacemos responsables por problemas de seguridad y/o errores en alguno de los pasos. Lo que presentamos es una guía demo con la mejor intención y cariño.  

1. **Actualización del servidor e instalación de Java.**
<pre><code>sudo apt-get update
sudo apt-get upgrade
apt-get install unzip openjdk-7-jre
</code></pre>

2. **Este paso es importante si te conectas al servidor desde Mac.**
<pre><code>locale-gen en_US.UTF-8
echo 'LC_ALL="en_US.UTF-8"' >> /etc/default/locale
dpkg-reconfigure locales
</code></pre>

3. **Crear un usuario con permisos administrativos.**
<pre><code>adduser test
usermod -a -G sudo test
</code></pre>

4. **Un poco de seguridad.**  
<pre><code>vi /etc/ssh/sshd_config</code></pre>

  Cambiar el PermitRootLogin a “no”
<pre><code>PermitRootLogin no</code></pre>
  Agregar lo siguiente al final del archivo
<pre><code>AllowUsers test</code></pre>
  Reiniciar el servicio
<pre><code>service ssh restart</pre></code>

5. **Crear usuario para solr.**
<pre><code>adduser mte</pre></code>

6. **Instalar solr-jetty.**
<pre><code>su mte
cd
wget https://archive.apache.org/dist/lucene/solr/4.4.0/solr-4.4.0.zip
unzip solr-4.4.0.zip</pre></code>

7. **Configurar Solr.**
<pre><code>mkdir solr-demo
cd solr-demo
vi solr.xml</pre></code>
  Guardar lo siguiente en el archivo
```
<?xml version="1.0" encoding="UTF-8" ?>
<solr>
	<cores adminPath="/admin/cores">
		<core name="mte" instanceDir="mte" />
	</cores>
</solr>
```
  Esto le dice a Solr que hay un core que se llama mte en la carpeta mte. Ahora, creamos las carpetas necesarias para el core y el archivo schema.
```
mkdir mte
cd mte
mkdir conf
cd conf
vi schema.xml
```

  Guardamos lo siguiente en el archivo
```
<?xml version="1.0" encoding="UTF-8" ?>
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
```

  En linea de comando `vi solrconfig.xml`
```
<?xml version="1.0" encoding="UTF-8" ?>
<config>
  <luceneMatchVersion>LUCENE_43</luceneMatchVersion>
  <requestDispatcher handleSelect="false">
    <httpCaching never304="true" />
  </requestDispatcher>

  <requestHandler name="/select" class="solr.SearchHandler" >
    <lst name="defaults">
      <str name="df">text</str>
      <str name="wt">ruby</str>
      <str name="indent">true</str>
    </lst>
  </requestHandler>
  <requestHandler name="/update" class="solr.UpdateRequestHandler" />
  <requestHandler name="/admin" class="solr.admin.AdminHandlers" />
  <requestHandler name="/analysis/field" class="solr.FieldAnalysisRequestHandler" startup="lazy" />
</config>
```

9. **Últimos ajustes**
```
cd
cp solr-4.4.0/example/exampledocs/post.jar solr-demo/
```

10. **¿Cómo inicio Solr?**
```
cd /home/mte/solr-4.4.0/example/
java -Dsolr.solr.home=/home/mte/solr-demo/ -jar start.jar &
```
13. **¿Como acceso al panel de Solr**
```
http://(ip o nombre de dominio de tu servidor):8983/solr
```

11. **¿Cómo cargar los datos?**
```
cd /home/mte/solr-demo/
java -Dauto -Durl=http://localhost:8983/solr/mte/update -jar post.jar mte/archivo.csv 
```

12. **¿Cómo detengo solr?**
La forma rápida y sucia (quick and dirty)
```
killall java
```

**Nota: Documentación de Solr completa en http://lucene.apache.org/solr/**