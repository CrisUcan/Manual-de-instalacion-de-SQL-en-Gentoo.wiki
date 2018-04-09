•	Creamos la carpeta yum.repos.d para poder descargar ahí mismo el repositorio:
Mkdir yum.repos.d
•	Descargar url en la carpeta /etc/yum.repos.d: curl -o /etc/yum.repos.d/mssql-server.repo https://packages.microsoft.com/config/rhel/7/mssql-server-2017.repo
•	Ver las carpetas que se descargaron con: cat mssql-server.repo
•	Y agarramos baseurl= https://packages.microsoft.com/rhel/7/mssql-server-2017
*Descargamos la carpeta: wget https://packages.microsoft.com/rhel/7/mssql-server-2017/mssql-server-14.0.3022.28-2.x86_64.rpm
rpm2targz: sirve para convertir rpm a targz
Descargamos: rpm2targz mssql-server-14.0.3022.28-2.x86_64.rpm (Saldrá unas letras rojas donde indicara que ya los convirtió)
Descomprimes con: tar –xvf mssql-server-14.0.3022.28-2.x86_64.tar.gz
Ponemos ls para ver las carpetas existentes luego cd opt y usr/ para ver la carpeta, 
opt-> mssql-> bin y lib  
usr-> lib -> systemd->system->mssql-server.service 
share->doc->mssql-server->license.. y man->man1->mssql-conf.1.gz y sqlserver.1.gz 

*Descargamos las carpetas: wget  https://packages.microsoft.com/rhel/7/mssql-server-2017/mssql-server-agent-14.0.3015.40-1.x86_64.rpm
*Descargamos las carpetas: wget  https://packages.microsoft.com/rhel/7/mssql-server-2017/mssql-server-fts-14.0.3022.28-2.x86_64.rpm 

*Descargamos las carpetas: wget  https://packages.microsoft.com/rhel/7/mssql-server-2017/mssql-server-ha-14.0.3022.28-2.x86_64.rpm 

*Descargamos las carpetas: wget  https://packages.microsoft.com/rhel/7/mssql-server-2017/mssql-server-is-14.0.3015.40-1.x86_64.rpm   
•	Para copiar los archivos en carpetas:   cp nombre del archivo en que lugar (carpeta) lo vas a enviar.

