PostgreSQL + Ubuntu 14.04
========
Mejora tu escuela (MTE) uses one server per service. This means that Apache, PostgreSQL, Memcached and Solr are "living" in different servers. Since Postgre's configuration require human interaction, we couldn't create a shell, so we made a copy/paste tutorial.

- Update the server, set locale config and install postgre

`apt-get update && apt-get upgrade -y && locale-gen es_MX.UTF-8 && apt-get install postgresql-9.3 libpq5 postgresql-contrib -y`

- We change some basi configuration.

```
service postgresql stop
pg_dropcluster --stop 9.3 main
pg_createcluster -d /data 9.3 main
service postgresql start
```

- Login as postgres user and create the database, the user (role).

```
su - postgres
createdb educacion_mte
createuser -P -e imc0mt3
```

- Import the data.

```
cd /tmp
scp root@X.X.X.X:~/mte2015.sql.tar.gz .
tar zxvf mte2015.sql.tar.gz
psql -d educacion_mte -f mte.sql
```

- Modify user permissions

```
psql -d educacion_mte
alter user imc0mt3 set search_path="$user",public,sitio_web;
grant usage on all sequences in schema sitio_web to imc0mt3;
\q
exit
```

- Now, you are back to root. We need to give connection authorization to our new user. We'll make a small change in **/etc/postgresql/9.3/main/pg_hba.conf**. add this lines after the first setting.

`host    educacion_mte   imc0mt3         X.0.0.0        X.0.0.0       md5`

Note that you have to change the ip address and subnetmask to whatever you need.

- Finally, you have to modify **/etc/postgresql/9.3/main/postgresql.conf**. Uncomment the line that says "listen address" and set your server's ip address or localhost.

`listen_addresses = 'X.X.X.X'`

-And we restart the service.

`service postgresql restart`

- To check if, at least, postgresql is running in the desired ip and port, install nmap and test.

`apt-get install nmap -y && nmap X.X.X.X`


[Home](Home) | [Apache Solr 4.9.0 on ubuntu 14.04](Install-Apache-Solr-4.9.0-on-Ubuntu-14.04-Trusty)