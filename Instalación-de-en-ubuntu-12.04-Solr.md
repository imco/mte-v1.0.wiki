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
wget http://apache.webxcreen.org/lucene/solr/4.4.0/solr-4.4.0.zip
unzip solr-4.4.0.zip</pre></code>

7. **Configurar Solr.**
<pre><code>mkdir solr-demo
cd solr-demo
vi solr.xml</pre></code>
  Guardar lo siguiente en el archivo
<pre><code><?xml version="1.0" encoding="UTF-8" ?>
<solr>
	<cores adminPath="/admin/cores">
		<core name="mte" instanceDir="mte" />
	</cores>
</solr></pre></code>
  Esto le dice a Solr que hay un core que se llama mte en la carpeta mte.  