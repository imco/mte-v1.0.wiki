1. Instalar Postfix  
`sudo apt-get install postfix mailutils` 
Seleccionar **No configuration**  

2. Crear el archivo de configuración  
`sudo vim /etc/postfix/main.cf` 

  <pre><code>
\# Set gmail as relay
relayhost = [smtp.gmail.com]:587

\# Use TLS
smtp_use_tls = yes

\# Use SASL
smtp_sasl_auth_enable = yes

\# Path to password map file
smtp_sasl_password_maps = hash:/etc/postfix/sasl/passwd

\# List of CAs to trust when verifying server certificate
smtp_tls_CAfile = /etc/ssl/certs/ca-certificates.crt

\# Eliminates default security options incompatible with gmail
smtp_sasl_security_options = 
</pre></code>  

3. Crear el archivo de contraseña  
`sudo vim /etc/postfix/sasl/passwd`  
`[smtp.gmail.com]:587 user@gmail.com:My secure gmail password!` 
`sudo rm /etc/postfix/sasl/passwd` 

4. Soporte Postfix en PHP  
`sendmail_path = /usr/sbin/sendmail -t -i`  

5. Iniciar servicios
<pre><code>
sudo service apache2 reload
sudo service postfix start
sudo service postfix reload
</pre></code>  
