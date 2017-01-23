Todos los siguientes comandos los ejecutaremos en una terminal o consola con usuario root.
1. Actualizando el sistema.
	
apt-get update && apt-get upgrade
2. Creando el usuario propio para ejecutar Odoo Server
	
adduser --system --home=/opt/odoo --group odoo

3. Instalando y configurando Postgresql
	
apt-get install postgresql postgresql-server-dev-9.5

En nuestra consola o terminal iniciamos sesión en Postgresql:
	
su - postgres

Creamos el usuario odoo en PostgreSql y le asignamos un password, este usuario y clave debemos tenerlo presente ya que lo usaremos para la configuración de OdooERP con Postgresql.
	
createuser --createdb --username postgres --no-createrole --no-superuser --pwprompt odoo

Ingresamos la clave solicitada:

Enter password for new role: ********
Enter it again: ********

Finalizamos la sesión de postgres en nuestra consola o terminal
	
exit
4. Descargamos Odoo 10:

Nos vamos a la ruta:
	
cd /opt/odoo/

Descargado Odoo 10:
	
wget https://github.com/odoo/odoo/archive/10.0.zip
unzip 10.0.zip 

Renombramo la carpeta odoo-10.0 a server:
	
mv odoo-10.0 server

Damos permiso al usuario creado en el paso 2: odoo, para que sea usuario propietario de la carpeta server:
	
chown -R odoo: server
5.  Instalación de librerías de python  para instalar las dependencias de Odoo Server:

apt install python-pip python-ldap libxml2-dev libxslt-dev node-less libsasl2-dev libldap2-dev

apt-get install libxml2-dev libxslt1-dev python-dev
apt-get install zlib1g-dev
apt-get install python-twisted-web python2.7-dev
wget https://bootstrap.pypa.io/get-pip.py
python get-pip.py install
apt-get build-dep python-lxml
sudo pip install lxml --upgrade

En algunas ocasiones es bueno actualizamos pip:
	
pip install --upgrade pip

pip install setuptools
pip install -U setuptools

Instalando las dependencias de Odoo Server con pip:
	
pip install -r server/requirements.txt

6. Probando la instalación del Servidor Odoo:

Iniciamos sesión con el usuario odoo creado en el paso 2 en nuestra consola o terminal:
	
su - odoo -s /bin/bash

iniciamos el servidor Odoo para ver si hasta aquí todo hemos hecho bien.
	
/opt/odoo/server/odoo-bin

veremos algo así:
	
2016-10-03 03:54:59,128 16858 INFO ? odoo: Odoo version 10.0rc1c
2016-10-03 03:54:59,129 16858 INFO ? odoo: addons paths: ['/opt/odoo/.local/share/Odoo/addons/10.0', u'/opt/odoo/server/odoo/addons', u'/opt/odoo/server/addons']
2016-10-03 03:54:59,129 16858 INFO ? odoo: database: default@default:default
2016-10-03 03:54:59,137 16858 INFO ? odoo.service.server: HTTP service (werkzeug) running on 0.0.0.0:8069

Lo anterior indica que todo ha ido bien.
Presionamos Ctrl + C para detener el inicio de Odoo Server.
Luego presionamos exit para salir de inicio de sesión del usuario odoo.
	
exit

7. Creando un directorio para almacenar el archivo de logs
	
mkdir /var/log/odoo/
chown odoo:root /var/log/odoo

8. Configurando Odoo Server

Creando el archivo de configuración de Odoo Server y le damos los permisos respectivos:
	
mkdir /etc/odoo
cp /opt/odoo/server/debian/odoo.conf /etc/odoo/odoo.conf
chown odoo: /etc/odoo/odoo.conf
chmod 640 /etc/odoo/odoo.conf

Editamos el archivo odoo.conf :
	
nano /etc/odoo/odoo.conf

Modificamos y/o agregamos lo siguiente a:
	
db_user = odoo
db_password = CLAVE DEL USUARIO  ODOO DEL DB CREADO EN EL PASO 3
addons_path = /opt/odoo/server/addons
logfile = /var/log/odoo/odoo-server.log

Presionamos Ctrl + O para guardar y enter , luego Ctrl + X para salir.

9. Script de inicio automático de Odoo-Server en Ubuntu 16

Creando el script de inicio y dando los permisos respectivos:
	
cp /opt/odoo/server/debian/init /etc/init.d/odoo
chmod 755 /etc/init.d/odoo
chown root: /etc/init.d/odoo

Editamos el archivo:
	
nano /etc/init.d/odoo

Modificamos los siguientes valores a:
	
DAEMON=/opt/odoo/server/odoo-bin

Guardamos Ctrl + O y enter, para salir Ctrl + X.

Haciendo que Odoo Server se inicie automáticamente cuando reiniciemos nuestro servidor:
	
update-rc.d odoo defaults

Iniciamos el servicio de Odoo:
	
/etc/init.d/odoo start