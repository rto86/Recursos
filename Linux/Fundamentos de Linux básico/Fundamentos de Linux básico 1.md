___

## Comandos Básicos 
Estos es lo más **Básico** que si o si debes saber para moverte por la consola de sistemas GNU-Linux.
con el comando **'man'** + 'comando' o 'comando' **--help** tendremos acceso al manual de uso d ese comando con todos sus subcomandos.
📁 **Navegación por el sistema de archivos**

````Shell
cd # cambia de directorio. Ej: cd 'carpeta'
cd .. # cambia al directorio padre. Ej: /home/user --> /home
cd ~ # cambia a nuestro directorio home. Ej: /etc/passwd --> /home/user
ls # lista el contenido de un directorio. Ej: ls 'carpeta'
pwd # muestra la ruta del directorio actual. Ej: pwd
./ # ejecuta un ejecutable. Ej: ./script.sh
````

📦 **Gestión de archivos y directorios**

````Shell
cp # copia archivos o directorios. Ej: cp 'origen' 'destino'
mv # mueve o renombra archivos o directorios. Ej: mv 'origen' 'destino'
rm # elimina archivos. Ej: rm 'archivo'
mkdir # crea un directorio. Ej: mkdir 'carpeta'
rmdir # elimina un directorio vacío. Ej: rmdir 'carpeta'
touch # crea un archivo vacío. Ej: touch 'archivo'
cat # muestra el contenido de un archivo. Ej: cat 'archivo'
echo # imprime texto. Ej: echo 'hola mundo'
more # ver archivos página a página. Ej: more archivo.txt
less # ver archivos página a página. Ej: less archivo.txt
head # ver las primeras líneas de un archivo. Ej: head archivo.txt
tail # ver las últimas líneas de un archivo. Ej: tail archivo.txt
xdg-open # abre la imagen con el visor del S.O.. Ej: xdg-open imagen.png
zip # comprime archivos. Ej: zip archivo.zip archivo.txt
unzip # descomprime archivos .zip. Ej: unzip archivo.zip
gunzip # descomprime archivos .gz. Ej: gunzip archivo.gz
````

🔐 **Permisos y propietarios**

````Shell
chmod # cambia permisos. Ej: chmod 'permisos' 'archivo'
chown # cambia propietario. Ej: chown 'usuario' 'archivo'
sudo # ejecuta un comando como administrador. Ej: sudo 'comando'
````

🧩 **Procesos y trabajos**

````Shell
ps # muestra procesos. Ej: ps
kill # termina un proceso. Ej: kill 'PID'
top # muestra procesos en tiempo real. Ej: top
& # ejecuta un comando en segundo plano. Ej: comando &
bg # reanuda un proceso detenido y lo pone en segundo plano. Ej: bg %1
fg # trae un proceso en segundo plano al primer plano. Ej: fg %1
```````

🖥️ **Información del sistema**

```Shell
uname # info del sistema. Ej: uname
df # uso de disco. Ej: df
du # tamaño de archivos/directorios. Ej: du 'ruta'
whoami # muestra el usuario actual. Ej: whoami
history # historial de comandos. Ej: history
clear # limpia la terminal. Ej: clear
shutdown # apaga tu máquina (igual que init 0). Ej: shutdown now
exit # cierra la sesión/terminal. Ej: exit
````

## 📦 **Gestores de paquetes**


```Shell
apt # gestiona paquetes (Debian/Ubuntu). Ej: apt 'accion'
yum # gestiona paquetes (RedHat/CentOS). Ej: yum 'accion'
````

